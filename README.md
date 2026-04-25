<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smart Waste Management System</title>
    <script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <script src="https://cdn.socket.io/4.7.2/socket.io.min.js"></script>
    <style>
        /* [Same CSS from previous response - keeping it identical for brevity] */
        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); min-height: 100vh; color: #333; }
        .container { max-width: 1400px; margin: 0 auto; padding: 20px; }
        .header { text-align: center; color: white; margin-bottom: 30px; }
        .header h1 { font-size: 2.5rem; margin-bottom: 10px; text-shadow: 2px 2px 4px rgba(0,0,0,0.3); }
        .header p { font-size: 1.2rem; opacity: 0.9; }
        .dashboard-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 25px; margin-bottom: 30px; }
        .card { background: white; border-radius: 15px; padding: 25px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); transition: transform 0.3s ease, box-shadow 0.3s ease; }
        .card:hover { transform: translateY(-5px); box-shadow: 0 20px 40px rgba(0,0,0,0.3); }
        .card h3 { color: #4a5568; margin-bottom: 15px; font-size: 1.3rem; display: flex; align-items: center; gap: 10px; }
        .status-badge { display: inline-block; padding: 8px 16px; border-radius: 25px; font-weight: bold; font-size: 0.9rem; margin-bottom: 20px; }
        .status-full { background: #fed7d7; color: #c53030; }
        .status-medium { background: #fef5e7; color: #ed8936; }
        .status-empty { background: #c6f6d5; color: #38a169; }
        .bin-level { height: 200px; background: linear-gradient(to top, #e2e8f0 0%, #e2e8f0 70%, #48bb78 70%); border-radius: 10px; position: relative; margin-bottom: 15px; overflow: hidden; transition: all 0.5s ease; }
        .bin-level::after { content: ''; position: absolute; bottom: 0; left: 0; right: 0; background: linear-gradient(to top, #48bb78 0%, #48bb78 30%, transparent 30%); height: 30%; border-radius: 10px; }
        .bin-level.full::after { height: 90%; background: linear-gradient(to top, #f56565 0%, #f56565 90%, transparent 90%); }
        .bin-level.medium::after { height: 60%; background: linear-gradient(to top, #ed8936 0%, #ed8936 60%, transparent 60%); }
        .level-info { text-align: center; font-size: 2rem; font-weight: bold; color: #2d3748; position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); z-index: 2; }
        .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 15px; margin-top: 20px; }
        .stat-item { text-align: center; padding: 15px; background: #f7fafc; border-radius: 10px; border-left: 4px solid; }
        .stat-item.total { border-color: #667eea; }
        .stat-item.collected { border-color: #48bb78; }
        .stat-item.overflow { border-color: #f56565; }
        .stat-number { font-size: 1.8rem; font-weight: bold; color: #2d3748; }
        .stat-label { color: #718096; font-size: 0.9rem; }
        .map-container { background: white; border-radius: 15px; padding: 25px; box-shadow: 0 10px 30px rgba(0,0,0,0.2); height: 500px; margin-bottom: 30px; position: relative; }
        .map-placeholder { height: 100%; background: linear-gradient(45deg, #f0f0f0 25%, transparent 25%), linear-gradient(-45deg, #f0f0f0 25%, transparent 25%), linear-gradient(45deg, transparent 75%, #f0f0f0 75%), linear-gradient(-45deg, transparent 75%, #f0f0f0 75%); background-size: 20px 20px; background-position: 0 0, 0 10px, 10px -10px, -10px 0px; border-radius: 10px; position: relative; }
        .bin-marker { position: absolute; width: 12px; height: 12px; border-radius: 50%; background: #f56565; border: 3px solid white; box-shadow: 0 2px 10px rgba(0,0,0,0.3); animation: pulse 2s infinite; }
        .bin-marker.medium { background: #ed8936; }
        .bin-marker.empty { background: #48bb78; }
        @keyframes pulse { 0% { transform: scale(1); opacity: 1; } 50% { transform: scale(1.2); opacity: 0.7; } 100% { transform: scale(1); opacity: 1; } }
        .controls { display: flex; gap: 15px; flex-wrap: wrap; justify-content: center; }
        .btn { padding: 12px 24px; border: none; border-radius: 25px; font-weight: bold; cursor: pointer; transition: all 0.3s ease; font-size: 1rem; }
        .btn-primary { background: #667eea; color: white; }
        .btn-success { background: #48bb78; color: white; }
        .btn-danger { background: #f56565; color: white; }
        .btn:hover { transform: translateY(-2px); box-shadow: 0 5px 15px rgba(0,0,0,0.2); }
        .alert { padding: 15px; border-radius: 10px; margin-bottom: 20px; font-weight: bold; }
        .alert-danger { background: #fed7d7; color: #c53030; border-left: 4px solid #f56565; }
        .live-indicator { color: #48bb78; animation: blink 1.5s infinite; }
        @keyframes blink { 0%, 50% { opacity: 1; } 51%, 100% { opacity: 0.3; } }
        @media (max-width: 768px) { .dashboard-grid { grid-template-columns: 1fr; } .header h1 { font-size: 2rem; } }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useCallback } = React;

        const socket = io('http://localhost:5000');

        function App() {
            const [bins, setBins] = useState([]);
            const [stats, setStats] = useState({});
            const [selectedBin, setSelectedBin] = useState(null);
            const [showAlert, setShowAlert] = useState(false);
            const [liveStatus, setLiveStatus] = useState('Connected');

            // Fetch initial data
            const fetchData = useCallback(async () => {
                try {
                    const binsRes = await fetch('http://localhost:5000/api/bins');
                    const binsData = await binsRes.json();
                    setBins(binsData);

                    const statsRes = await fetch('http://localhost:5000/api/stats');
                    const statsData = await statsRes.json();
                    setStats(statsData);

                    if (statsData.overflowAlerts > 0) {
                        setShowAlert(true);
                    }
                } catch (error) {
                    console.error('Error fetching data:', error);
                }
            }, []);

            // Socket event listeners
            useEffect(() => {
                socket.on('binUpdate', (data) => {
                    setBins(prev => prev.map(bin => 
                        bin.binId === data.binId ? { ...bin, fillLevel: data.fillLevel } : bin
                    ));
                });

                socket.on('truckDispatched', (data) => {
                    alert(data.message);
                });

                socket.on('connect', () => setLiveStatus('🟢 Live'));
                socket.on('disconnect', () => setLiveStatus('🔴 Disconnected'));

                return () => {
                    socket.off('binUpdate');
                    socket.off('truckDispatched');
                    socket.off('connect');
                    socket.off('disconnect');
                };
            }, []);

            useEffect(() => {
                fetchData();
                const interval = setInterval(fetchData, 30000); // Refresh every 30s
                return () => clearInterval(interval);
            }, [fetchData]);

            const dispatchTruck = async () => {
                await fetch('http://localhost:5000/api/trucks/dispatch', { method: 'POST' });
            };

            const selectBin = (bin) => {
                setSelectedBin(bin);
            };

            return (
                <div className="container">
                    <div className="header">
                        <h1><i className="fas fa-recycle"></i> Smart Waste Management</h1>
                        <p>Real-time IoT monitoring system <span className="live-indicator">{liveStatus}</span></p>
                    </div>

                    {showAlert && (
                        <div className="alert alert-danger">
                            <i className="fas fa-exclamation-triangle"></i> 
                            {stats.overflowAlerts} bins at critical capacity! Immediate action required.
                        </div>
                    )}

                    <div className="dashboard-grid">
                        <div className="card">
                            <h3><i className="fas fa-trash-alt"></i> Featured Bin</h3>
                            {selectedBin ? (
                                <>
                                    <div className={`bin-level ${selectedBin.status}`}>
                                       
