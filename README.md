<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CDVP Dashboard Profissional</title>
    <style>
        :root {
            --primary: #003366; --secondary: #00509d; --accent: #2ecc71;
            --field-green: #2d5a27; --white: #ffffff;
        }
        body { font-family: 'Segoe UI', sans-serif; margin: 0; background: #f0f2f5; }
        
        /* Header e Logo */
        header { background: var(--primary); color: white; padding: 20px; text-align: center; position: relative; }
        .logo-placeholder { 
            width: 80px; height: 80px; background: white; border-radius: 50%; 
            display: flex; align-items: center; justify-content: center; 
            margin: 0 auto 10px; border: 3px solid var(--accent);
            font-weight: bold; color: var(--primary);
        }

        nav { background: #ddd; display: flex; justify-content: center; gap: 20px; padding: 10px; }
        nav button { padding: 10px 20px; cursor: pointer; border: none; font-weight: bold; border-radius: 5px; }
        .active-btn { background: var(--primary); color: white; }

        .container { max-width: 1100px; margin: 20px auto; padding: 0 15px; }
        .page { display: none; }
        .page.active { display: block; }

        /* Estilo do Campo Tático */
        .soccer-field {
            background: var(--field-green);
            width: 100%; max-width: 600px; height: 800px;
            margin: 0 auto; border: 5px solid white; border-radius: 10px;
            position: relative; overflow: hidden;
            background-image: linear-gradient(rgba(255,255,255,0.1) 1px, transparent 1px);
            background-size: 100% 50px;
        }
        .position-slot {
            position: absolute; width: 120px; text-align: center;
            color: white; font-size: 12px; font-weight: bold;
        }
        .player-card { background: rgba(0,0,0,0.6); padding: 5px; border-radius: 5px; border-bottom: 2px solid var(--accent); }

        /* Tabela de Base de Dados */
        table { width: 100%; border-collapse: collapse; background: white; margin-top: 20px; }
        th, td { padding: 12px; border: 1px solid #ddd; text-align: left; }
        th { background: var(--primary); color: white; }
        .visto { cursor: pointer; width: 20px; height: 20px; }

        @media (max-width: 600px) { .soccer-field { height: 600px; } }
    </style>
</head>
<body>

<header>
    <div class="logo-placeholder">LOGO</div>
    <h1>CDVP 2026/2027</h1>
    <p>Gestão Tática de Plantel</p>
</header>

<nav>
    <button id="btn-campo" class="active-btn" onclick="showPage('campo')">Campo Tático</button>
    <button id="btn-db" onclick="showPage('db')">Base de Dados</button>
</nav>

<div class="container">
    
    <div id="campo" class="page active">
        <div class="soccer-field">
            <div class="position-slot" style="top: 5%; left: 40%;">
                <div class="player-card">PL<br><span id="slot-pl">Rodrigo Pinto</span></div>
            </div>
            <div class="position-slot" style="top: 30%; left: 10%;">
                <div class="player-card">EE<br><span id="slot-ee">Mika</span></div>
            </div>
            <div class="position-slot" style="top: 45%; left: 40%;">
                <div class="player-card">MC<br><span id="slot-mc">Martim Simões</span></div>
            </div>
            <div class="position-slot" style="bottom: 5%; left: 40%;">
                <div class="player-card">GR<br><span id="slot-gr">Tiago Almeida</span></div>
            </div>
        </div>
    </div>

    <div id="db" class="page">
        <h2>Recrutamento e Plantel</h2>
        <table>
            <thead>
                <tr>
                    <th>No Plantel?</th>
                    <th>Jogador</th>
                    <th>Posição</th>
                    <th>Info Extra</th>
                </tr>
            </thead>
            <tbody id="player-table-body">
                <tr>
                    <td><input type="checkbox" checked class="visto" onchange="updateSlot('gr', 'Tiago Almeida')"></td>
                    <td>Tiago Almeida</td>
                    <td>Guarda-Redes</td>
                    <td>Plantel Atual</td>
                </tr>
                <tr>
                    <td><input type="checkbox" class="visto"></td>
                    <td>Candidato X</td>
                    <td>Guarda-Redes</td>
                    <td>Base de Dados Externo</td>
                </tr>
                <tr>
                    <td><input type="checkbox" checked class="visto" onchange="updateSlot('pl', 'Rodrigo Pinto')"></td>
                    <td>Rodrigo Pinto</td>
                    <td>Ponta de Lança</td>
                    <td>Plantel Atual</td>
                </tr>
                </tbody>
        </table>
    </div>
</div>

<script>
    function showPage(pageId) {
        document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
        document.getElementById(pageId).classList.add('active');
        document.querySelectorAll('nav button').forEach(b => b.classList.remove('active-btn'));
        document.getElementById('btn-' + pageId).classList.add('active-btn');
    }

    function updateSlot(slotId, name) {
        // Esta função simularia a atualização do campo
        alert("Jogador " + name + " enviado para o Quadro Tático!");
    }
</script>

</body>
</html>
