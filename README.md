<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Geospatial Data Analysis</title>

  <!-- Leaflet CSS -->
  <link
    rel="stylesheet"
    href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"
  />

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family: Arial, sans-serif;
    }

    body{
      background:#f4f6f9;
      padding:20px;
    }

    h1{
      text-align:center;
      margin-bottom:20px;
      color:#333;
    }

    .container{
      display:flex;
      gap:20px;
      flex-wrap:wrap;
    }

    .card{
      background:white;
      padding:20px;
      border-radius:10px;
      box-shadow:0 2px 10px rgba(0,0,0,0.1);
      flex:1;
      min-width:300px;
    }

    #map{
      height:500px;
      width:100%;
      border-radius:10px;
    }

    table{
      width:100%;
      border-collapse:collapse;
      margin-top:10px;
    }

    table th,
    table td{
      border:1px solid #ddd;
      padding:10px;
      text-align:center;
    }

    table th{
      background:#007bff;
      color:white;
    }

    .high-demand{
      background:#d4edda;
    }

    .low-presence{
      background:#fff3cd;
    }

    .recommendation{
      margin-top:15px;
      padding:15px;
      background:#e8f0fe;
      border-left:5px solid #007bff;
      border-radius:5px;
    }
  </style>
</head>
<body>

  <h1>Geospatial Data Analysis Dashboard</h1>

  <div class="container">

    <!-- Map Section -->
    <div class="card">
      <h2>Sales & Demand Map</h2>
      <div id="map"></div>
    </div>

    <!-- Data Section -->
    <div class="card">
      <h2>Regional Business Analysis</h2>

      <table>
        <thead>
          <tr>
            <th>Region</th>
            <th>Sales</th>
            <th>Demand</th>
            <th>Stores</th>
            <th>Status</th>
          </tr>
        </thead>

        <tbody id="tableBody"></tbody>
      </table>

      <div class="recommendation" id="recommendation">
        Loading recommendations...
      </div>

    </div>

  </div>

  <!-- Leaflet JS -->
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

  <script>

    // Sample Geospatial Dataset
    const regions = [
      {
        name: "Hyderabad",
        lat: 17.3850,
        lng: 78.4867,
        sales: 900,
        demand: 95,
        stores: 8
      },
      {
        name: "Bangalore",
        lat: 12.9716,
        lng: 77.5946,
        sales: 750,
        demand: 90,
        stores: 6
      },
      {
        name: "Chennai",
        lat: 13.0827,
        lng: 80.2707,
        sales: 500,
        demand: 85,
        stores: 2
      },
      {
        name: "Vijayawada",
        lat: 16.5062,
        lng: 80.6480,
        sales: 350,
        demand: 80,
        stores: 1
      },
      {
        name: "Visakhapatnam",
        lat: 17.6868,
        lng: 83.2185,
        sales: 300,
        demand: 88,
        stores: 1
      }
    ];

    // Initialize Map
    const map = L.map('map').setView([15.9129, 79.7400], 5);

    // Map Tiles
    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '© OpenStreetMap contributors'
    }).addTo(map);

    const tableBody = document.getElementById("tableBody");

    let bestExpansion = "";

    regions.forEach(region => {

      // Determine Status
      let status = "";
      let rowClass = "";

      if(region.demand >= 85 && region.stores <= 2){
        status = "High Demand - Low Presence";
        rowClass = "low-presence";

        if(bestExpansion === ""){
          bestExpansion = region.name;
        }
      }
      else if(region.sales > 700){
        status = "Strong Market";
        rowClass = "high-demand";
      }
      else{
        status = "Moderate";
      }

      // Add Table Row
      const row = `
        <tr class="${rowClass}">
          <td>${region.name}</td>
          <td>${region.sales}</td>
          <td>${region.demand}%</td>
          <td>${region.stores}</td>
          <td>${status}</td>
        </tr>
      `;

      tableBody.innerHTML += row;

      // Marker Color
      let markerColor = "blue";

      if(status === "High Demand - Low Presence"){
        markerColor = "red";
      }

      // Add Marker
      const marker = L.circleMarker([region.lat, region.lng], {
        radius: 10,
        color: markerColor,
        fillColor: markerColor,
        fillOpacity: 0.8
      }).addTo(map);

      marker.bindPopup(`
        <b>${region.name}</b><br>
        Sales: ${region.sales}<br>
        Demand: ${region.demand}%<br>
        Stores: ${region.stores}
      `);

    });

    // Recommendation
    document.getElementById("recommendation").innerHTML = `
      <h3>Business Expansion Recommendation</h3>
      <p>
        Based on geospatial analysis, 
        <strong>${bestExpansion}</strong> is the best region for business expansion 
        due to high customer demand and low store presence.
      </p>
    `;

  </script>

</body>
</html># Geospatial-data-analysis-