# us-freeway-map<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>US Freeway Search Map</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" crossorigin=""/>
  <style>
    body { margin:0; font-family: Arial, sans-serif; }
    #map { height: calc(100vh - 80px); width: 100%; }
    header { padding: 10px; background: #1e88e5; color: white; display:flex; gap:10px; align-items:center; }
    .search { display:flex; gap:8px; align-items:center; width:100%; max-width:900px; margin:auto; }
    input[type="search"]{ flex:1; padding:8px; font-size:16px; border-radius:4px; border: none; }
    button { padding:8px 12px; font-size:16px; border-radius:4px; border:none; background: #0d47a1; color:white; cursor:pointer; }
    .examples{ font-size:12px; opacity:0.9; margin-left:8px }
    #status{ padding:6px 12px; font-size:13px; }
  </style>
</head>
<body>
  <header>
    <div style="font-weight:700">US Freeway Search Map</div>
    <div class="search">
      <input id="q" type="search" placeholder="Search US freeway (examples: I-5, I5, US-101, 101, CA-87)">
      <button id="go">Show</button>
      <div class="examples">Try: <em>I-5</em>, <em>US 101</em>, <em>I-95</em></div>
    </div>
    <div id="status"></div>
  </header>
  <div id="map"></div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" crossorigin=""></script>
  <script src="https://cdn.jsdelivr.net/npm/osmtogeojson@3.0.0/osmtogeojson.js"></script>
  <script>
    const map = L.map('map').setView([39.8283, -98.5795], 4); // USA center
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '© OpenStreetMap contributors'
    }).addTo(map);

    let currentLayer = null;
    const status = document.getElementById('status');
    function setStatus(t){ status.textContent = t; }

    function sanitizeQuery(q){
      return q.trim().replace(/\s+/g, ' ');
    }

    async function searchFreeway(q){
      q = sanitizeQuery(q);
      if(!q){ setStatus('Type a freeway (eg. I-5)'); return; }
      setStatus('Searching Overpass (US only)...');
      const safe = q.replace(/["\\\/]/g, '\\$&');
      // USA area id = 3600148838
      const overpassQL = `[out:json][timeout:25];
      area(3600148838)->.searchArea;
      (
        way["highway"~"motorway|trunk|motorway_link|trunk_link"]["ref"~"${safe}",i](area.searchArea);
        way["highway"~"motorway|trunk|motorway_link|trunk_link"]["name"~"${safe}",i](area.searchArea);
      );
      out body;
      >;
      out skel qt;`;

      try{
        const resp = await fetch('https://overpass-api.de/api/interpreter', {
          method: 'POST',
          body: overpassQL
        });
        if(!resp.ok) throw new Error('Overpass API error: ' + resp.status);
        const data = await resp.json();
        if(!data || !data.elements || data.elements.length === 0){
          setStatus('No matching freeway found in the US.');
          if(currentLayer){ map.removeLayer(currentLayer); currentLayer = null; }
          return;
        }
        setStatus('Converting results...');
        const geo = osmtogeojson(data);
        const roads = { type: 'FeatureCollection', features: geo.features.filter(f => f.geometry && (f.geometry.type === 'LineString' || f.geometry.type === 'MultiLineString')) };
        if(roads.features.length === 0){
          setStatus('No road geometries found.');
          return;
        }
        if(currentLayer) map.removeLayer(currentLayer);
        currentLayer = L.geoJSON(roads, {
          style: function(feature){
            return { color: '#ff0000', weight: 5, opacity: 0.8 };
          },
          onEachFeature: function(feature, layer){
            const props = feature.properties || {};
            const ref = props.tags && props.tags.ref ? props.tags.ref : (props.ref || '');
            const name = props.tags && props.tags.name ? props.tags.name : '';
            let html = '<strong>' + (ref || name || 'Freeway') + '</strong><br/>';
            if(props.tags){
              if(props.tags['lanes']) html += 'Lanes: ' + props.tags['lanes'] + '<br/>';
              if(props.tags['maxspeed']) html += 'Speed: ' + props.tags['maxspeed'] + '<br/>';
            }
            layer.bindPopup(html);
          }
        }).addTo(map);
        map.fitBounds(currentLayer.getBounds(), { padding: [20,20] });
        setStatus('Showing ' + roads.features.length + ' segment(s) in US. Click for details.');
      } catch(err){
        console.error(err);
        setStatus('Error: ' + err.message);
      }
    }

    document.getElementById('go').addEventListener('click', ()=>{
      const q = document.getElementById('q').value;
      searchFreeway(q);
    });
    document.getElementById('q').addEventListener('keydown', (e)=>{
      if(e.key === 'Enter') { e.preventDefault(); document.getElementById('go').click(); }
    });

    setStatus('Ready. Try "I-5" or "I-95".');
  </script>
</body>
</html>