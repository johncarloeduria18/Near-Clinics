# Near-Clinics
Near contracted clinics
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Nearest Contracted Clinics</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" integrity="sha256-sA+e2Q6kG0hVbQXgk6v3wq6s2Zb1Y5g3Gk1fY0zv+RM=" crossorigin=""/>
  <style>
    body{font-family:system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial; margin:0; display:flex; height:100vh}
    #map{flex:1; min-width:320px}
    #sidebar{width:380px; max-width:50%; padding:16px; box-shadow:2px 0 6px rgba(0,0,0,.08); overflow:auto}
    h1{margin:0 0 12px 0; font-size:18px}
    input,button,select{font-size:14px;padding:8px;margin:6px 0;width:100%;box-sizing:border-box}
    .clinic{padding:8px;border-bottom:1px solid #eee}
    .clinic .title{font-weight:600}
    .clinic small{color:#666}
    #clinic-list{margin-top:12px}
    footer{font-size:12px;color:#666;margin-top:12px}
    .controls{display:flex; gap:8px}
    .controls button{flex:1}
  </style>
</head>
<body>
  <div id="sidebar">
    <h1>Nearest Contracted Clinics</h1>
    <p>Enter the patient's U.S. address and click <b>Find nearest</b>. This demo uses free OpenStreetMap (Nominatim) geocoding and Leaflet map. For production, pre-geocode clinics and use a paid geocoding service.</p>

    <label>Patient address (USA)</label>
    <input id="patient-address" placeholder="123 Main St, Anytown, NY" />
    <div class="controls">
      <button id="find-btn">Find nearest</button>
      <button id="clear-cache">Clear cache</button>
    </div>

    <label>How many results?</label>
    <select id="num-results"><option>3</option><option selected>5</option><option>10</option></select>

    <div style="margin-top:12px">
      <button id="pre-geocode">Pre-geocode clinics (recommended)</button>
      <small>Pre-geocoding contacts Nominatim once and caches coordinates in localStorage. Replace the 'email' param in the code with your contact email before heavy use.</small>
    </div>

    <div id="clinic-list"></div>

    <footer>
      Built with Leaflet + OpenStreetMap Nominatim. Replace the sample clinics with your provided list. See deployment instructions in comments.
    </footer>
  </div>

  <div id="map"></div>

  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js" integrity="sha256-o9N1j7k7Yp8Gk9n0U4t0m3rZQ5n9v5w5c5Y5g5D5b3M=" crossorigin=""></script>
  <script>
    // =====================
    // CONFIG: replace email with yours before geocoding frequently
    const NOMINATIM_EMAIL = 'your-email@example.com'; // <-- change this
    // =====================

    // Sample clinics - replace these with the addresses + names you will provide.
    // Each clinic should have: id, name, address
    const CLINICS = [
      {id:1, name:'Sunrise Surgical Center', address:'100 Hospital Dr, Springfield, IL 62704'},
      {id:2, name:'Bay Area Medical Clinic', address:'200 Ocean Ave, San Francisco, CA 94112'},
      {id:3, name:'Lakeside Outpatient', address:'50 Lake St, Madison, WI 53703'}
    ];

    // Map init
    const map = L.map('map').setView([39.5, -98.35], 4); // centered over USA
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      maxZoom: 19,
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(map);

    let markers = L.layerGroup().addTo(map);

    // Utility: Haversine distance in kilometers between two lat/lon
    function haversineKm(lat1, lon1, lat2, lon2){
      function toRad(x){return x*Math.PI/180}
      const R = 6371; // km
      const dLat = toRad(lat2-lat1);
      const dLon = toRad(lon2-lon1);
      const a = Math.sin(dLat/2)*Math.sin(dLat/2) + Math.cos(toRad(lat1))*Math.cos(toRad(lat2))*Math.sin(dLon/2)*Math.sin(dLon/2);
      const c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
      return R*c;
    }

    // Geocode an address with Nominatim (Free) - light demo only
    async function geocodeAddress(address){
      const url = 'https://nominatim.openstreetmap.org/search?format=json&q=' + encodeURIComponent(address) + '&addressdetails=1&limit=1&countrycodes=us' + (NOMINATIM_EMAIL? '&email='+encodeURIComponent(NOMINATIM_EMAIL): '');
      const res = await fetch(url, {headers:{'Accept':'application/json'}});
      if(!res.ok) throw new Error('Geocode failed');
      const data = await res.json();
      if(data && data.length) return {lat: parseFloat(data[0].lat), lon: parseFloat(data[0].lon), display_name:data[0].display_name};
      return null;
    }

    // Pre-geocode clinics and cache in localStorage
    async function preGeocodeClinics(){
      const stored = JSON.parse(localStorage.getItem('clinics_geo') || 'null');
      const result = [];
      for(const c of CLINICS){
        const found = stored && stored.find(s=>s.id===c.id);
        if(found){ result.push(found); continue; }
        try{
          const g = await geocodeAddress(c.address);
          if(g){ result.push({...c, lat:g.lat, lon:g.lon, display_name:g.display_name}); }
          else{ result.push({...c, lat:null, lon:null}); }
          // polite pause to avoid hammering free service
          await new Promise(r=>setTimeout(r, 1100));
        }catch(e){ console.error('geocode clinic failed', c, e); result.push({...c, lat:null, lon:null}); }
      }
      localStorage.setItem('clinics_geo', JSON.stringify(result));
      alert('Pre-geocoding complete. Coordinates cached in your browser (localStorage).');
      return result;
    }

    function loadCachedClinics(){
      const stored = JSON.parse(localStorage.getItem('clinics_geo') || 'null');
      if(stored) return stored;
      // fallback: clinics without coordinates
      return CLINICS.map(c=> ({...c, lat:null, lon:null}));
    }

    function clearCache(){ localStorage.removeItem('clinics_geo'); alert('Cache cleared.'); }

    function showNearest(patientLat, patientLon, n=5){
      const clinics = loadCachedClinics().filter(c=>c.lat && c.lon).map(c=>({...c, distKm: haversineKm(patientLat,patientLon,c.lat,c.lon)}));
      clinics.sort((a,b)=>a.distKm-b.distKm);
      const top = clinics.slice(0,n);

      // update map
      markers.clearLayers();
      const patientMarker = L.marker([patientLat, patientLon], {title:'Patient'}).bindPopup('Patient').addTo(markers);
      const bounds = L.latLngBounds([[patientLat, patientLon]]);

      const list = document.getElementById('clinic-list'); list.innerHTML='';
      top.forEach((c,idx)=>{
        const div = document.createElement('div'); div.className='clinic';
        div.innerHTML = `<div class="title">${idx+1}. ${escapeHtml(c.name)}</div><div>${escapeHtml(c.address)}</div><small>${(c.distKm).toFixed(2)} km — ${escapeHtml(c.display_name||'')}</small>`;
        div.onclick = ()=>{
          map.setView([c.lat,c.lon], 13);
        }
        list.appendChild(div);
        const m = L.marker([c.lat,c.lon], {title:c.name}).bindPopup(`<b>${escapeHtml(c.name)}</b><br/>${escapeHtml(c.address)}<br/><small>${c.distKm.toFixed(2)} km</small>`).addTo(markers);
        bounds.extend([c.lat,c.lon]);
      });
      map.fitBounds(bounds.pad(0.3));
    }

    // simple escaping
    function escapeHtml(s){ return (s||'').replace(/[&<>"']/g, function(m){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":"&#39;"}[m]; }); }

    // UI wiring
    document.getElementById('find-btn').addEventListener('click', async ()=>{
      const addr = document.getElementById('patient-address').value.trim();
      if(!addr){ alert('Enter an address.'); return; }
      try{
        const g = await geocodeAddress(addr);
        if(!g){ alert('Address not found. Try a more precise address including city and state.'); return; }
        showNearest(g.lat, g.lon, parseInt(document.getElementById('num-results').value,10));
      }catch(e){ console.error(e); alert('Geocoding failed. Check console.'); }
    });

    document.getElementById('pre-geocode').addEventListener('click', async ()=>{ document.getElementById('pre-geocode').disabled = true; await preGeocodeClinics(); document.getElementById('pre-geocode').disabled = false; });
    document.getElementById('clear-cache').addEventListener('click', ()=>{ clearCache(); });

    // Auto-load cached clinics as markers (if coordinates available)
    (function renderCachedOnLoad(){
      const c = loadCachedClinics().filter(x=>x.lat && x.lon);
      if(!c.length) return;
      c.forEach(it=> L.marker([it.lat,it.lon]).bindPopup(`<b>${escapeHtml(it.name)}</b><br/>${escapeHtml(it.address)}`).addTo(markers));
      map.fitBounds(L.latLngBounds(c.map(x=>[x.lat,x.lon])).pad(0.4));
    })();

  </script>
</body>
</html>
