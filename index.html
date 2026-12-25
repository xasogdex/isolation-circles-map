<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Domestic Isolation Circles Map</title>
  <link rel="stylesheet" href="https://unpkg.com" />
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: system-ui, -apple-system, sans-serif; background: #0f172a; color: #f8fafc; }
    #map { height: 100vh; width: 100vw; }
    .panel {
      position: absolute; top: 16px; left: 16px; z-index: 1000;
      width: 340px; max-width: calc(100vw - 32px);
      background: rgba(15, 23, 42, 0.92); backdrop-filter: blur(8px);
      border: 1px solid #334155; border-radius: 12px; padding: 16px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.45);
    }
    h1 { font-size: 1.05rem; margin-bottom: 10px; color: #38bdf8; }
    select {
      width: 100%; padding: 8px 10px; border-radius: 8px;
      background: #1e293b; color: #f8fafc; border: 1px solid #475569;
      font-size: 0.95rem; margin-bottom: 12px; cursor: pointer;
    }
    .stat { font-size: 0.85rem; margin-bottom: 6px; line-height: 1.4; color: #cbd5e1; }
    .stat strong { color: #f8fafc; }
    .badge {
      display: inline-block; background: #0284c7; color: #fff;
      font-weight: 700; padding: 2px 8px; border-radius: 999px; font-size: 0.82rem;
    }
    .note { margin-top: 8px; font-size: 0.8rem; color: #94a3b8; border-top: 1px solid #334155; padding-top: 8px; }
  </style>
</head>
<body>
  <div class="panel">
    <h1>Domestic Isolation Circles</h1>
    <select id="countrySelect" aria-label="Select country"></select>
    <div id="details"></div>
  </div>
  <div id="map"></div>

  <script src="https://unpkg.com"></script>
  <script src="data.js"></script>
  <script>
    const map = L.map("map", { worldCopyJump: true }).setView([15, 0], 2);
    L.tileLayer("https://{s}about:sanitized{z}/{x}/{y}{r}.png", {
      attribution: "&copy; OpenStreetMap contributors &copy; CARTO",
      maxZoom: 18
    }).addTo(map);

    let activeLayer = L.layerGroup().addTo(map);
    const select = document.getElementById("countrySelect");
    const details = document.getElementById("details");

    function destPoint([lat, lon], bearingDeg, distMiles) {
      const R = 3958.7613;
      const d = distMiles / R;
      const brng = (bearingDeg * Math.PI) / 180;
      const lat1 = (lat * Math.PI) / 180;
      const lon1 = (lon * Math.PI) / 180;

      const lat2 = Math.asin(
        Math.sin(lat1) * Math.cos(d) + Math.cos(lat1) * Math.sin(d) * Math.cos(brng)
      );
      let lon2 = lon1 + Math.atan2(
        Math.sin(brng) * Math.sin(d) * Math.cos(lat1),
        Math.cos(d) - Math.sin(lat1) * Math.sin(lat2)
      );
      lon2 = ((((lon2 * 180) / Math.PI) + 540) % 360) - 180;
      return [(lat2 * 180) / Math.PI, lon2];
    }

    function buildGeodesicSegments(center, radiusMiles, steps = 360) {
      const segments = [[]];
      let prev = null;
      for (let i = 0; i <= steps; i++) {
        const pt = destPoint(center, (i * 360) / steps, radiusMiles);
        if (prev && Math.abs(pt[1] - prev[1]) > 180) segments.push([]);
        segments[segments.length - 1].push(pt);
        prev = pt;
      }
      return segments;
    }

    function renderCountry(item) {
      activeLayer.clearLayers();

      const segments = buildGeodesicSegments(item.originCoords, item.radiusMiles);
      segments.forEach(seg => {
        L.polyline(seg, { color: "#38bdf8", weight: 2.5, dashArray: "6, 4" }).addTo(activeLayer);
      });

      L.circleMarker(item.originCoords, {
        radius: 7, color: "#f43f5e", fillColor: "#f43f5e", fillOpacity: 0.9
      }).bindPopup(`<b>Farthest Point:</b><br>${item.originName}`).addTo(activeLayer);

      L.circleMarker(item.hubCoords, {
        radius: 7, color: "#22c55e", fillColor: "#22c55e", fillOpacity: 0.9
      }).bindPopup(`<b>Nearest Domestic Hub:</b><br>${item.hubName}`).addTo(activeLayer);

      const linePts = [];
      const steps = 80;
      for (let i = 0; i <= steps; i++) {
        const f = i / steps;
        const [lat1, lon1] = item.originCoords.map(v => (v * Math.PI) / 180);
        const [lat2, lon2] = item.hubCoords.map(v => (v * Math.PI) / 180);
        const d = 2 * Math.asin(Math.sqrt(
          Math.sin((lat2 - lat1) / 2) ** 2 +
          Math.cos(lat1) * Math.cos(lat2) * Math.sin((lon2 - lon1) / 2) ** 2
        ));
        if (d === 0) break;
        const A = Math.sin((1 - f) * d) / Math.sin(d);
        const B = Math.sin(f * d) / Math.sin(d);
        const x = A * Math.cos(lat1) * Math.cos(lon1) + B * Math.cos(lat2) * Math.cos(lon2);
        const y = A * Math.cos(lat1) * Math.sin(lon1) + B * Math.cos(lat2) * Math.sin(lon2);
        const z = A * Math.sin(lat1) + B * Math.sin(lat2);
        const lat = (Math.atan2(z, Math.sqrt(x * x + y * y)) * 180) / Math.PI;
        const lon = (Math.atan2(y, x) * 180) / Math.PI;
        if (linePts.length && Math.abs(lon - linePts[linePts.length - 1][1]) > 180) {
          L.polyline([...linePts], { color: "#facc15", weight: 2 }).addTo(activeLayer);
          linePts.length = 0;
        }
        linePts.push([lat, lon]);
      }
      if (linePts.length) L.polyline(linePts, { color: "#facc15", weight: 2 }).addTo(activeLayer);

      const bounds = L.latLngBounds([item.originCoords, item.hubCoords]);
      map.fitBounds(bounds.pad(0.35), { maxZoom: 6 });

      details.innerHTML = `
        <div class="stat"><span class="badge">${item.radiusMiles.toLocaleString()} miles</span></div>
        <div class="stat"><strong>Farthest Point:</strong> ${item.originName}</div>
        <div class="stat"><strong>Nearest Hub:</strong> ${item.hubName}</div>
        <div class="note">${item.notes}</div>
      `;
    }

    ISOLATION_DATA.forEach((item, idx) => {
      const opt = document.createElement("option");
      opt.value = idx;
      opt.textContent = `${item.country} (${item.radiusMiles.toLocaleString()} mi)`;
      select.appendChild(opt);
    });

    select.addEventListener("change", e => renderCountry(ISOLATION_DATA[e.target.value]));
    renderCountry(ISOLATION_DATA[0]);
  </script>
</body>
</html>
