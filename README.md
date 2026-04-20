<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gemelo Digital - Pro-Sim Sedán V3 - Consola de Ingeniería</title>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;700&family=Roboto+Mono:wght@400;500&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-deep: #101214;
            --panel-bg: #1a1d21;
            --accent-cyan: #00d1ff;
            --accent-amber: #ff9f43;
            --text-base: #f0f3f5;
            --text-muted: #6c757d;
            --danger: #ff4757;
            --border-color: #2d3238;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--bg-deep);
            color: var(--text-base);
            display: flex;
            flex-direction: column;
            align-items: center;
            margin: 0;
            overflow-x: hidden;
            text-transform: uppercase; /* Estética de consola industrial */
        }

        .header { 
            text-align: left; 
            width: 800px;
            margin: 20px 0;
            border-left: 4px solid var(--accent-cyan);
            padding-left: 15px;
        }

        .header h1 { 
            font-size: 1.4rem; 
            margin: 0; 
            letter-spacing: 2px;
        }

        .header p { 
            font-size: 0.7rem; 
            color: var(--text-muted); 
            margin: 5px 0 0 0;
            font-family: 'Roboto Mono', monospace;
        }

        .main-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
            padding-bottom: 40px;
        }

        canvas { 
            background: #000; 
            border: 1px solid var(--border-color);
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
        }

        /* Panel de Control */
        .dashboard {
            background: var(--panel-bg);
            padding: 25px;
            width: 800px;
            box-sizing: border-box;
            border: 1px solid var(--border-color);
            display: grid;
            grid-template-columns: 1.2fr 1fr;
            gap: 30px;
        }

        .slider-group { 
            margin-bottom: 18px; 
        }

        .slider-group label { 
            display: flex; 
            justify-content: space-between; 
            font-size: 0.75rem; 
            font-family: 'Roboto Mono', monospace;
            margin-bottom: 8px;
            color: var(--text-muted);
        }

        .slider-group label span {
            color: var(--accent-cyan);
            font-weight: 500;
        }

        /* Deslizadores Técnicos */
        input[type=range] {
            -webkit-appearance: none;
            width: 100%;
            background: transparent;
        }

        input[type=range]:focus { outline: none; }

        input[type=range]::-webkit-slider-runnable-track {
            width: 100%;
            height: 2px;
            background: var(--border-color);
        }

        input[type=range]::-webkit-slider-thumb {
            height: 14px;
            width: 14px;
            background: var(--accent-cyan);
            cursor: pointer;
            -webkit-appearance: none;
            margin-top: -6px;
            border-radius: 0;
            box-shadow: 0 0 8px var(--accent-cyan);
        }

        /* Botones de Presets */
        .presets {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }

        button {
            padding: 10px;
            border: 1px solid var(--border-color);
            background: #252a2f;
            color: var(--text-base);
            font-family: 'Roboto Mono', monospace;
            font-size: 0.7rem;
            cursor: pointer;
            transition: 0.2s;
        }

        button:hover {
            background: var(--border-color);
            border-color: var(--accent-cyan);
        }

        .btn-add {
            background: rgba(0, 209, 255, 0.1);
            color: var(--accent-cyan);
            border: 1px solid var(--accent-cyan);
            grid-column: span 2;
            margin-top: 15px;
            font-weight: bold;
        }

        #zeta-info {
            font-family: 'Roboto Mono', monospace;
            font-size: 0.85rem;
            margin-top: 25px;
            padding: 12px;
            border: 1px solid rgba(0, 209, 255, 0.2);
            color: var(--accent-cyan);
            background: rgba(0, 0, 0, 0.2);
        }

        /* Alerta de Fallo Estructural */
        .broken-alert {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(16, 18, 20, 0.95);
            display: none;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            z-index: 100;
            border: 2px solid var(--accent-amber);
            animation: pulse-border 1s infinite;
        }

        @keyframes pulse-border {
            0% { border-color: var(--accent-amber); }
            50% { border-color: transparent; }
            100% { border-color: var(--accent-amber); }
        }

        .broken-alert h1 {
            color: var(--accent-amber);
            font-family: 'Roboto Mono', monospace;
            font-size: 1.5rem;
            margin: 0;
        }

        .broken-alert p { font-size: 0.8rem; letter-spacing: 2px; margin: 10px 0; }
    </style>
</head>
<body>

    <div class="header">
        <h1>PRO-SIM V3 // GEMELO DIGITAL</h1>
        <p>CONSOLA DE ANÁLISIS DINÁMICO DE SUSPENSIÓN_V3.0.4</p>
    </div>

    <div class="main-container">
        <div style="position: relative;">
            <canvas id="simCanvas" width="800" height="350"></canvas>
            <div id="brokenOverlay" class="broken-alert">
                <h1>ERROR_CRÍTICO: COLAPSO_ESTRUCTURAL</h1>
                <p>UMBRAL_DE_OSCILACIÓN_EXCEDIDO</p>
                <button onclick="location.reload()" style="margin-top:20px; padding: 15px 40px; background: var(--accent-amber); color: #000; border: none;">REINICIAR_SISTEMA</button>
            </div>
        </div>

        <div style="text-align: left; width: 800px;">
            <label style="font-family: 'Roboto Mono', monospace; font-size: 0.65rem; color: var(--text-muted);">TELEMETRÍA_EN_VIVO [OSCILACIÓN_EJE_Y]</label>
            <canvas id="telemetry-graph" width="800" height="250"></canvas>
        </div>

        <div class="dashboard">
            <div class="controls-section">
                <div class="slider-group">
                    <label>VELOCIDAD: <span id="v_val">60</span> KM/H</label>
                    <input type="range" id="v_slider" min="10" max="140" step="5" value="60">
                </div>
                <div class="slider-group">
                    <label>MASA (m): <span id="m_val">2.5</span> KG</label>
                    <input type="range" id="m_slider" min="1" max="15" step="0.5" value="2.5">
                </div>
                <div class="slider-group">
                    <label>CONSTANTE K (k): <span id="k_val">80</span> N/M</label>
                    <input type="range" id="k_slider" min="20" max="300" step="5" value="80">
                </div>
                <div class="slider-group">
                    <label>AMORTIGUACIÓN (b): <span id="b_val">6.0</span> NS/M</label>
                    <input type="range" id="b_slider" min="0" max="50" step="0.5" value="6">
                </div>
            </div>

            <div class="presets-section">
                <label style="font-family: 'Roboto Mono', monospace; font-size: 0.7rem; color: var(--text-muted); display: block; margin-bottom: 10px;">MODELOS_TEÓRICOS</label>
                <div class="presets">
                    <button onclick="setPreset('none')">NULO (ζ=0)</button>
                    <button onclick="setPreset('under')">SUB (ζ<1)</button>
                    <button onclick="setPreset('critical')">CRÍT (ζ=1)</button>
                    <button onclick="setPreset('over')">SOBRE (ζ>1)</button>
                </div>
                <button class="btn-add" onclick="addPothole()">⚡ INYECTAR_ESTRÉS_POR_BACHE</button>
                <div id="zeta-info">
                    RATIO_AMORTIGUAMIENTO (ζ): 0.34
                </div>
            </div>
        </div>
    </div>

    <script>
        const canvas = document.getElementById('simCanvas');
        const ctx = canvas.getContext('2d');
        const gCanvas = document.getElementById('telemetry-graph');
        const gCtx = gCanvas.getContext('2d');

        const sliders = {
            m: document.getElementById('m_slider'),
            k: document.getElementById('k_slider'),
            b: document.getElementById('b_slider'),
            v: document.getElementById('v_slider')
        };

        let state = {
            y: 0, vel: 0, roadOffset: 0,
            broken: false,
            history: new Array(200).fill(0),
            obstacles: [{x: 800, type: 'bache'}]
        };

        // --- FUNCIONES DE DIBUJO ---

        function drawBackground() {
            // CIELO ATARDECER CIENTÍFICO
            let skyGrad = ctx.createLinearGradient(0, 0, 0, 300);
            skyGrad.addColorStop(0, '#1a253a');   // Azul profundo
            skyGrad.addColorStop(0.5, '#6c4675'); // Violeta
            skyGrad.addColorStop(0.8, '#ff9e7d'); // Naranja
            skyGrad.addColorStop(1, '#ffdac1');   // Horizonte claro
            ctx.fillStyle = skyGrad;
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // SOL PONIENTE
            ctx.fillStyle = '#ff6b6b';
            ctx.beginPath();
            ctx.ellipse(650, 280, 40, 35, 0, 0, Math.PI * 2);
            ctx.fill();
            ctx.shadowBlur = 50;
            ctx.shadowColor = '#ff9e7d';
            ctx.fill();
            ctx.shadowBlur = 0;

            // MONTAÑAS CON PERSPECTIVA
            function drawMountain(height, color, speed) {
                ctx.fillStyle = color;
                for(let i=0; i<3; i++) {
                    let mX = (i*600 - (state.roadOffset * speed) % 600);
                    ctx.beginPath();
                    ctx.moveTo(mX - 250, 300);
                    ctx.lineTo(mX + 50, 300 - height);
                    ctx.lineTo(mX + 350, 300);
                    ctx.fill();
                }
            }
            drawMountain(100, '#3a2a3a', 0.02);
            drawMountain(140, '#261b26', 0.04);

            // CARRETERA
            ctx.fillStyle = '#111';
            ctx.fillRect(0, 300, canvas.width, 50);
            ctx.strokeStyle = '#4a4a50';
            ctx.lineWidth = 1;
            ctx.setLineDash([40, 60]);
            ctx.lineDashOffset = state.roadOffset;
            ctx.beginPath(); ctx.moveTo(0, 325); ctx.lineTo(canvas.width, 325); ctx.stroke();
            ctx.setLineDash([]);
        }

        function drawSedan(x, y, isBroken) {
            ctx.save();
            ctx.translate(x, y);

            // Chasis Metálico
            let bodyGrad = ctx.createLinearGradient(0, -30, 0, 10);
            bodyGrad.addColorStop(0, isBroken ? '#333' : '#444c56');
            bodyGrad.addColorStop(1, isBroken ? '#111' : '#23292f');
            ctx.fillStyle = bodyGrad;
            ctx.beginPath();
            ctx.roundRect(-110, -30, 220, 40, [4, 4, 0, 0]);
            ctx.fill();

            // Estructura Superior
            ctx.fillStyle = '#0f1215';
            ctx.beginPath();
            ctx.moveTo(-75, -30); ctx.lineTo(-55, -62); ctx.lineTo(45, -62); ctx.lineTo(80, -30);
            ctx.closePath();
            ctx.fill();

            // Ventanas
            ctx.fillStyle = 'rgba(0, 209, 255, 0.15)';
            ctx.beginPath();
            ctx.moveTo(-48, -35); ctx.lineTo(-35, -57); ctx.lineTo(-2, -57); ctx.lineTo(-2, -35);
            ctx.fill();
            ctx.beginPath();
            ctx.moveTo(3, -35); ctx.lineTo(3, -57); ctx.lineTo(40, -57); ctx.lineTo(68, -35);
            ctx.fill();

            // Faros LED Cian
            ctx.fillStyle = isBroken ? '#222' : '#00d1ff';
            ctx.shadowBlur = isBroken ? 0 : 10;
            ctx.shadowColor = '#00d1ff';
            ctx.fillRect(100, -22, 10, 5); 
            ctx.shadowBlur = 0;

            ctx.restore();
        }

        function drawSpring(ctx, startX, startY, endY) {
            const coils = 12;
            const width = 8;
            const step = (endY - startY) / coils;
            ctx.strokeStyle = "#2d3238";
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.moveTo(startX, startY);
            for(let i = 1; i <= coils; i++) {
                const x = startX + (i % 2 === 0 ? width : -width);
                const y = startY + (step * i);
                ctx.lineTo(x, y);
            }
            ctx.stroke();
        }

        function drawGraph() {
            gCtx.fillStyle = "#000";
            gCtx.fillRect(0, 0, gCanvas.width, gCanvas.height);
            
            // Rejilla de alta precisión
            gCtx.strokeStyle = "#12151a";
            gCtx.lineWidth = 1;
            for(let i=0; i<gCanvas.width; i+=20) { gCtx.beginPath(); gCtx.moveTo(i,0); gCtx.lineTo(i,250); gCtx.stroke(); }
            for(let i=0; i<gCanvas.height; i+=40) { gCtx.beginPath(); gCtx.moveTo(0,i); gCtx.lineTo(800,i); gCtx.stroke(); }

            // Línea de Oscilación
            gCtx.strokeStyle = "#00ff9d";
            gCtx.lineWidth = 1.5;
            gCtx.shadowBlur = 8;
            gCtx.shadowColor = "#00ff9d";
            gCtx.beginPath();
            const step = gCanvas.width / (state.history.length - 1);
            state.history.forEach((val, i) => {
                const x = i * step;
                const y = (gCanvas.height/2) - (val * 1.8);
                if(i===0) gCtx.moveTo(x,y); else gCtx.lineTo(x,y);
            });
            gCtx.stroke();
            gCtx.shadowBlur = 0;

            // Eje de Equilibrio
            gCtx.strokeStyle = "rgba(0, 209, 255, 0.2)";
            gCtx.beginPath(); gCtx.moveTo(0, gCanvas.height/2); gCtx.lineTo(gCanvas.width, gCanvas.height/2); gCtx.stroke();
        }

        // --- LÓGICA DE SISTEMA ---

        function setPreset(type) {
            if(state.broken) return;
            const m = parseFloat(sliders.m.value);
            const k = parseFloat(sliders.k.value);
            const criticalB = 2 * Math.sqrt(m * k);
            switch(type) {
                case 'none': sliders.b.value = 0; break;
                case 'under': sliders.b.value = (criticalB * 0.3).toFixed(1); break;
                case 'critical': sliders.b.value = criticalB.toFixed(1); break;
                case 'over': sliders.b.value = (criticalB * 1.5).toFixed(1); break;
            }
        }

        function addPothole() {
            state.obstacles.push({x: canvas.width + 100, type: 'bache'});
        }

        function updatePhysics() {
            if (state.broken) return;
            const m = parseFloat(sliders.m.value);
            const k = parseFloat(sliders.k.value);
            const b = parseFloat(sliders.b.value);
            const v = parseFloat(sliders.v.value);
            
            document.getElementById('m_val').innerText = m.toFixed(1);
            document.getElementById('k_val').innerText = k;
            document.getElementById('b_val').innerText = b.toFixed(1);
            document.getElementById('v_val').innerText = v;

            const zeta = b / (2 * Math.sqrt(m * k));
            document.getElementById('zeta-info').innerText = `RATIO_AMORTIGUAMIENTO (ζ): ${zeta.toFixed(4)}`;

            let F_ext = 0;
            const carX = 250;
            const speedFact = v / 10;

            state.obstacles.forEach(obs => {
                obs.x -= speedFact;
                if(obs.x < -100) obs.x = canvas.width + Math.random() * 1000;
                if(Math.abs(carX - obs.x) < 40) F_ext = -550;
            });

            const dt = 0.15;
            const acc = (F_ext - b * state.vel - k * state.y) / m;
            state.vel += acc * dt;
            state.y += state.vel * dt;
            state.roadOffset += speedFact;

            if (Math.abs(state.y) > 75) {
                state.broken = true;
                document.getElementById('brokenOverlay').style.display = 'flex';
            }

            state.history.push(state.y);
            state.history.shift();
        }

        function drawSimulation() {
            const carX = 250;
            const groundY = 300;
            const chassisY = groundY - 60 - state.y;

            state.obstacles.forEach(obs => {
                ctx.fillStyle = "#050505";
                ctx.beginPath(); ctx.ellipse(obs.x, groundY, 45, 12, 0, 0, Math.PI); ctx.fill();
            });

            if(!state.broken) {
                drawSpring(ctx, carX - 60, chassisY + 20, groundY - 20);
                drawSpring(ctx, carX + 60, chassisY + 20, groundY - 20);
            }

            drawSedan(carX, chassisY, state.broken);

            ctx.fillStyle = "#0a0a0a";
            [carX - 65, carX + 65].forEach(wx => {
                ctx.beginPath(); ctx.arc(wx, groundY - 20, 22, 0, Math.PI*2); ctx.fill();
                ctx.strokeStyle = "#1a1a1a"; ctx.lineWidth = 2;
                ctx.beginPath();
                let rot = (state.roadOffset * 0.15) % (Math.PI*2);
                ctx.moveTo(wx, groundY - 20);
                ctx.lineTo(wx + Math.cos(rot)*18, groundY - 20 + Math.sin(rot)*18);
                ctx.stroke();
            });
        }

        function loop() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            drawBackground();
            updatePhysics();
            drawSimulation();
            drawGraph();
            requestAnimationFrame(loop);
        }

        loop();
    </script>
</body>
</html>
