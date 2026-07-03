# Triptrek-
Development of a travel-related software app that can be  installed on mobile phones that could capture trip-related information


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Travel Data App | SIH 2025 - PS 25082</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1300px;
            margin: 0 auto;
        }

        /* Header */
        .header {
            text-align: center;
            color: white;
            margin-bottom: 30px;
        }

        .header h1 {
            font-size: 2rem;
            margin-bottom: 5px;
        }

        .ps-badge {
            background: rgba(255,255,255,0.2);
            display: inline-block;
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 14px;
            margin-top: 10px;
        }

        /* Two Column Layout */
        .dashboard {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 25px;
        }

        /* Cards */
        .card {
            background: white;
            border-radius: 15px;
            padding: 25px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        .card h2 {
            color: #1e3c72;
            margin-bottom: 20px;
            border-bottom: 3px solid #2a5298;
            padding-bottom: 10px;
        }

        /* Form Styles */
        .form-group {
            margin-bottom: 18px;
        }

        label {
            display: block;
            margin-bottom: 6px;
            font-weight: 600;
            color: #333;
            font-size: 14px;
        }

        input, select {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 14px;
            transition: border-color 0.3s;
        }

        input:focus, select:focus {
            outline: none;
            border-color: #2a5298;
        }

        .btn {
            background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);
            color: white;
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            width: 100%;
            transition: transform 0.2s;
        }

        .btn:hover {
            transform: translateY(-2px);
        }

        /* Trip List */
        .trip-item {
            background: #f8f9fa;
            border-left: 4px solid #2a5298;
            padding: 12px;
            margin-bottom: 12px;
            border-radius: 8px;
        }

        .trip-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            margin-bottom: 8px;
        }

        .route {
            font-weight: bold;
            color: #1e3c72;
        }

        .mode {
            display: inline-block;
            background: #2a5298;
            color: white;
            padding: 3px 10px;
            border-radius: 15px;
            font-size: 11px;
        }

        .details {
            font-size: 13px;
            color: #666;
            margin: 5px 0;
        }

        .timestamp {
            font-size: 10px;
            color: #999;
        }

        .delete-btn {
            background: #dc3545;
            color: white;
            border: none;
            padding: 4px 12px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 11px;
            margin-top: 8px;
        }

        /* Stats Grid */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-top: 20px;
            padding-top: 20px;
            border-top: 2px solid #e0e0e0;
        }

        .stat-box {
            text-align: center;
            background: #f0f4f8;
            padding: 12px;
            border-radius: 10px;
        }

        .stat-number {
            font-size: 1.8rem;
            font-weight: bold;
            color: #2a5298;
        }

        .stat-label {
            font-size: 11px;
            color: #666;
        }

        /* Chart Container */
        .chart-container {
            margin-top: 20px;
        }

        canvas {
            max-height: 250px;
        }

        .export-btn {
            background: #28a745;
            margin-top: 15px;
        }

        @media (max-width: 768px) {
            .dashboard {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🚗 TripTrek - Travel Data Collection App</h1>
            <p>Capturing trip patterns for better transport planning</p>
            <div class="ps-badge">🎯 SIH 2025 | Problem Statement ID: 25082 | Theme: Travel & Tourism</div>
        </div>

        <div class="dashboard">
            <!-- Left: Trip Entry Form -->
            <div class="card">
                <h2>📝 Record Your Trip</h2>
                <form id="tripForm">
                    <div class="form-group">
                        <label>📍 Origin *</label>
                        <input type="text" id="origin" required placeholder="e.g., Andheri Station, Sector 18, MG Road">
                    </div>

                    <div class="form-group">
                        <label>🎯 Destination *</label>
                        <input type="text" id="destination" required placeholder="e.g., Nariman Point, Infosys Campus">
                    </div>

                    <div class="form-group">
                        <label>🚌 Mode of Transport *</label>
                        <select id="mode" required>
                            <option value="">Select mode</option>
                            <option value="Bus">🚍 Bus</option>
                            <option value="Train">🚆 Train / Metro</option>
                            <option value="Car">🚗 Car</option>
                            <option value="Bike">🏍️ Bike / Scooter</option>
                            <option value="Auto">🛺 Auto Rickshaw</option>
                            <option value="Walking">🚶 Walking</option>
                            <option value="Taxi">🚕 Taxi (Ola/Uber)</option>
                            <option value="Other">🔄 Other</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label>⏰ Trip Date & Time *</label>
                        <input type="datetime-local" id="tripTime" required>
                    </div>

                    <div class="form-group">
                        <label>👥 Traveling With</label>
                        <select id="accompaniedBy">
                            <option value="Alone">Alone</option>
                            <option value="Family">Family</option>
                            <option value="Friends">Friends</option>
                            <option value="Colleagues">Colleagues</option>
                            <option value="Other">Other</option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label>📏 Distance (approx km)</label>
                        <input type="number" id="distance" step="0.5" placeholder="Optional">
                    </div>

                    <button type="submit" class="btn">✈️ Save Trip Data</button>
                </form>

                <div class="stats-grid">
                    <div class="stat-box">
                        <div class="stat-number" id="totalTrips">0</div>
                        <div class="stat-label">Total Trips</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-number" id="avgDistance">0</div>
                        <div class="stat-label">Avg Distance (km)</div>
                    </div>
                    <div class="stat-box">
                        <div class="stat-number" id="mostUsedMode">-</div>
                        <div class="stat-label">Most Used Mode</div>
                    </div>
                </div>
            </div>

            <!-- Right: Trips List + Analytics -->
            <div class="card">
                <h2>📊 Trip Analytics Dashboard</h2>
                
                <!-- Chart -->
                <div class="chart-container">
                    <canvas id="modeChart"></canvas>
                </div>

                <button id="exportBtn" class="btn export-btn">📥 Export All Data (CSV)</button>

                <h2 style="margin-top: 20px; font-size: 1.2rem;">📋 Recent Trips</h2>
                <div id="tripsList" style="max-height: 300px; overflow-y: auto;">
                    <p style="color: #999; text-align: center;">No trips recorded. Add your first trip!</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Load trips from localStorage
        let trips = JSON.parse(localStorage.getItem('travelTrips')) || [];
        let modeChart = null;

        // Helper: Save to localStorage
        function saveTrips() {
            localStorage.setItem('travelTrips', JSON.stringify(trips));
        }

        // Helper: Update statistics
        function updateStats() {
            const total = trips.length;
            document.getElementById('totalTrips').textContent = total;

            if (total === 0) {
                document.getElementById('avgDistance').textContent = '0';
                document.getElementById('mostUsedMode').textContent = '-';
                return;
            }

            // Average distance
            const distances = trips.filter(t => t.distance && t.distance > 0).map(t => parseFloat(t.distance));
            const avgDist = distances.length > 0 ? (distances.reduce((a,b) => a+b, 0) / distances.length).toFixed(1) : 'N/A';
            document.getElementById('avgDistance').textContent = avgDist === 'N/A' ? 'N/A' : avgDist;

            // Most used mode
            const modeCount = {};
            trips.forEach(t => { modeCount[t.mode] = (modeCount[t.mode] || 0) + 1; });
            let mostMode = '-', maxCount = 0;
            for (let [mode, count] of Object.entries(modeCount)) {
                if (count > maxCount) { maxCount = count; mostMode = mode; }
            }
            document.getElementById('mostUsedMode').textContent = mostMode;
        }

        // Helper: Update chart
        function updateChart() {
            const modeCount = {};
            trips.forEach(t => { modeCount[t.mode] = (modeCount[t.mode] || 0) + 1; });
            
            const labels = Object.keys(modeCount);
            const data = Object.values(modeCount);

            const ctx = document.getElementById('modeChart').getContext('2d');
            
            if (modeChart) { modeChart.destroy(); }
            
            modeChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: labels,
                    datasets: [{
                        label: 'Number of Trips',
                        data: data,
                        backgroundColor: '#2a5298',
                        borderRadius: 8
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: true,
                    plugins: { legend: { position: 'top' } }
                }
            });
        }

        // Helper: Display trips list
        function displayTrips() {
            const container = document.getElementById('tripsList');
            
            if (trips.length === 0) {
                container.innerHTML = '<p style="color: #999; text-align: center;">No trips recorded. Add your first trip!</p>';
                updateStats();
                if (modeChart) updateChart();
                return;
            }

            // Show recent first
            const sorted = [...trips].reverse();

            container.innerHTML = sorted.map((trip, idx) => {
                const originalIndex = trips.findIndex(t => t.id === trip.id);
                return `
                    <div class="trip-item">
                        <div class="trip-header">
                            <span class="route">${escapeHtml(trip.origin)} → ${escapeHtml(trip.destination)}</span>
                            <span class="mode">${escapeHtml(trip.mode)}</span>
                        </div>
                        <div class="details">
                            👥 ${trip.accompaniedBy} | 📅 ${formatDate(trip.tripTime)}
                            ${trip.distance ? ` | 📏 ${trip.distance} km` : ''}
                        </div>
                        <div class="timestamp">Reported: ${formatDate(trip.timestamp)}</div>
                        <button class="delete-btn" onclick="deleteTrip(${originalIndex})">🗑️ Delete</button>
                    </div>
                `;
            }).join('');
            
            updateStats();
            updateChart();
        }

        // Delete trip
        function deleteTrip(index) {
            if (confirm('Delete this trip record?')) {
                trips.splice(index, 1);
                saveTrips();
                displayTrips();
            }
        }

        // Export CSV
        function exportCSV() {
            if (trips.length === 0) {
                alert('No data to export');
                return;
            }
            
            let csv = "Origin,Destination,Mode,Trip Date & Time,Accompanied By,Distance (km),Reported Date\n";
            trips.forEach(t => {
                csv += `"${t.origin}","${t.destination}","${t.mode}","${t.tripTime}","${t.accompaniedBy}","${t.distance || ''}","${t.timestamp}"\n`;
            });
            
            const blob = new Blob([csv], { type: 'text/csv' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `travel_data_${new Date().toISOString().split('T')[0]}.csv`;
            a.click();
            URL.revokeObjectURL(url);
        }

        // Helper functions
        function escapeHtml(str) { return str.replace(/[&<>]/g, function(m) { return m === '&' ? '&amp;' : m === '<' ? '&lt;' : '&gt;'; }); }
        
        function formatDate(dateStr) {
            if (!dateStr) return 'N/A';
            let d = new Date(dateStr);
            return d.toLocaleString('en-IN', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' });
        }

        // Form submission
        document.getElementById('tripForm').addEventListener('submit', function(e) {
            e.preventDefault();
            
            const origin = document.getElementById('origin').value.trim();
            const destination = document.getElementById('destination').value.trim();
            const mode = document.getElementById('mode').value;
            const tripTime = document.getElementById('tripTime').value;
            const accompaniedBy = document.getElementById('accompaniedBy').value;
            const distance = document.getElementById('distance').value;
            
            if (!origin || !destination || !mode || !tripTime) {
                alert('Please fill all required fields (*)');
                return;
            }
            
            const newTrip = {
                id: Date.now(),
                origin: origin,
                destination: destination,
                mode: mode,
                tripTime: tripTime,
                accompaniedBy: accompaniedBy,
                distance: distance || '',
                timestamp: new Date().toISOString()
            };
            
            trips.unshift(newTrip);
            saveTrips();
            document.getElementById('tripForm').reset();
            displayTrips();
            alert('✅ Trip recorded successfully!');
        });
        
        // Export button
        document.getElementById('exportBtn').addEventListener('click', exportCSV);
        
        // Initial display
        displayTrips();
    </script>
</body>
</html>

