<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CDVP 26-27 | Quadro Tático Pro</title>
    <style>
        :root {
            --primary: #003366;
            --secondary: #00509d;
            --accent: #2ecc71;
            --bg: #eef2f7;
            --text: #2c3e50;
        }

        body { 
            font-family: 'Segoe UI', Roboto, sans-serif; 
            background-color: var(--bg); 
            margin: 0; 
            padding: 0; 
            color: var(--text); 
        }

        header { 
            background: var(--primary);
            color: white;
            padding: 40px 20px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }

        h1 { margin: 0; font-size: 2.5em; letter-spacing: 1px; }
        .subtitle { opacity: 0.8; font-size: 1.1em; margin-top: 10px; }

        .container {
            max-width: 1200px;
            margin: -30px auto 50px;
            padding: 0 20px;
        }

        /* Campo de Futebol Visual */
        .tactical-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .sector-card {
            background: white;
            border-radius: 12px;
            overflow: hidden;
            box-shadow: 0 8px 20px rgba(0,0,0,0.05);
            transition: transform 0.3s ease;
        }

        .sector-card:hover { transform: translateY(-5px); }

        .sector-header {
            background: var(--secondary);
            color: white;
            padding: 15px;
            font-weight: bold;
            text-transform: uppercase;
            font-size: 0.9em;
            display: flex;
            justify-content: space-between;
        }

        .player-list { list-style: none; padding: 0; margin: 0; }

        .player-item {
            display: flex;
            align-items: center;
            padding: 12px 20px;
            border-bottom: 1px solid #f0f0f0;
        }

        .player-item:last-child { border-bottom: none; }

        .player-photo {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: #ddd;
            margin-right: 15px;
            object-fit: cover;
            border: 2px solid var(--bg);
        }

        .player-info { display: flex; flex-direction: column; }
        .player-name { font-weight: 600; font-size: 1.05em; }
        .player-status { font-size: 0.8em; color: var(--accent); display: flex; align-items: center; }
        .player-status::before { 
            content: ''; 
            width: 8px; height: 8px; 
            background: var(--accent); 
            border-radius: 50%; 
            margin-right: 6px; 
        }

        @media (max-width: 768px) {
            h1 { font-size: 1.8em; }
            .tactical-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>

<header>
    <h1>CDVP 2026/2027</h1>
    <div class="subtitle">Quadro Tático Oficial do Plantel</div>
</header>

<div class="container">
    <div class="tactical-grid">
        
        <div class="sector-card">
            <div class="sector-header"><span>Ataque</span> <span>PL</span></div>
            <div class="player-list">
                <div class="player-item">
                    <img src="https://ui-avatars.com/api/?name=Rodrigo+Pinto&background=0D8ABC&color=fff" class="player-photo">
                    <div class="player-info">
                        <span class="player-name">Rodrigo Pinto</span>
                        <span class="player-status">Disponível</span>
                    </div>
                </div>
                <div class="player-item">
                    <img src="https://ui-avatars.com/api/?name=David+Capelo&background=0D8ABC&color=fff" class="player-photo">
                    <div class="player-info">
                        <span class="player-name">David Capelo</span>
                        <span class="player-status">Disponível</span>
                    </div>
                </div>
            </div>
        </div>

        <div class="sector-card">
            <div class="sector-header"><span>Meio-Campo</span> <span>MC / EE / ED</span></div>
            <div class="player-list">
                <div class="player-item">
                    <img src="https://ui-avatars.com/api/?name=Mika&background=0D8ABC&color=fff" class="player-photo">
                    <div class="player-info"><span class="player-name">Mika</span><span class="player-status">Disponível</span></div>
                </div>
                <div class="player-item">
                    <img src="https://ui-avatars.com/api/?name=Martim+Simões&background=0D8ABC&color=fff" class="player-photo">
                    <div class="player-info"><span class="player-name">Martim Simões</span><span class="player-status">Disponível</span></div>
                </div>
                <div class="player-item">
                    <img src="https://ui-avatars.com/api/?name=Tirinhas&background=0D8ABC&color=fff" class="player-photo">
                    <div class="player-info"><span class="player-name">Tirinhas</span><span class="player-status">Disponível</span></div>
                </div>
            </div>
        </div>

        <div class="sector-card">
            <div class="sector-header"><span>Defesa</span> <span>DC / LAT</span></div>
            <div class="player-list">
                <div class="player-item">
                    <div class="player-photo" style="display:flex; align-items:center; justify-content:center; background:#eee;">?</div>
                    <div class="player-info">
                        <span class="player-name">Defesa Central 1</span>
                        <span class="player-status" style="color:#999">A definir</span>
                    </div>
                </div>
            </div>
        </div>

        <div class="sector-card">
            <div class="sector-header"><span>Baliza</span> <span>GR</span></div>
            <div class="player-list">
                <div class="player-item">
                    <img src="https://ui-avatars.com/api/?name=Tiago+Almeida&background=000&color=fff" class="player-photo">
                    <div class="player-info"><span class="player-name">Tiago Almeida</span><span class="player-status">Titular</span></div>
                </div>
                <div class="player-item">
                    <img src="https://ui-avatars.com/api/?name=Rui+Araujo&background=000&color=fff" class="player-photo">
                    <div class="player-info"><span class="player-name">Rui Araújo</span><span class="player-status">Suplente</span></div>
                </div>
            </div>
        </div>

    </div>
</div>

</body>
</html>
