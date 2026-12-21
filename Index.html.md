#   
<!DOCTYPE html>  
<html lang="es">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Operación: Rescate en el Punto Ciego (Demo)</title>  
  <style>  
    :root {  
      --bg: #0f131a;  
      --panel: #18202c;  
      --panel-2: #222d3d;  
      --border: #e6edf3;  
      --accent: #4ade80;  
      --warn: #f59e0b;  
      --danger: #ef4444;  
      --text: #f3f6fa;  
      --muted: #9fb0c3;  
    }  
  
    * { box-sizing: border-box; }  
  
    body {  
      margin: 0;  
      min-height: 100vh;  
      background: radial-gradient(circle at top, #1b2432, var(--bg) 70%);  
      color: var(--text);  
      font-family: "Courier New", ui-monospace, SFMono-Regular, Menlo, monospace;  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      padding: 16px;  
    }  
  
    .game-shell {  
      width: 100%;  
      max-width: 780px;  
      background: var(--panel);  
      border: 4px solid var(--border);  
      box-shadow: 0 0 0 4px #0b0e14, 0 18px 40px rgba(0,0,0,0.65);  
      padding: 16px;  
      position: relative;  
    }  
  
    .hud {  
      display: grid;  
      grid-template-columns: repeat(4, 1fr);  
      gap: 8px;  
      margin-bottom: 12px;  
      font-size: 12px;  
    }  
  
    .hud-box {  
      background: var(--panel-2);  
      border: 2px solid var(--border);  
      padding: 8px 10px;  
      display: flex;  
      flex-direction: column;  
      gap: 4px;  
    }  
  
    .hud-label { color: var(--muted); font-size: 10px; text-transform: uppercase; }  
    .hud-val { font-weight: bold; font-size: 14px; }  
  
    .btn {  
      background: var(--panel-2);  
      color: var(--text);  
      border: 2px solid var(--border);  
      padding: 10px 14px;  
      font-family: inherit;  
      font-size: 13px;  
      cursor: pointer;  
      transition: transform 0.08s ease, background 0.15s ease;  
      text-align: left;  
    }  
    .btn:hover { background: #2d3c52; transform: translateY(-1px); }  
    .btn:active { transform: translateY(1px); }  
    .btn-primary { border-color: var(--accent); color: var(--accent); }  
    .btn-warn { border-color: var(--warn); color: var(--warn); }  
    .btn-small { padding: 6px 10px; font-size: 11px; text-align: center; }  
  
    .stage {  
      background: #101620;  
      border: 3px solid var(--border);  
      padding: 12px;  
      margin-bottom: 12px;  
      position: relative;  
      overflow: hidden;  
    }  
  
    .stage.shake {  
      animation: shake 0.35s ease;  
    }  
  
    @keyframes shake {  
      0%, 100% { transform: translateX(0); }  
      25% { transform: translateX(-6px); }  
      50% { transform: translateX(6px); }  
      75% { transform: translateX(-4px); }  
    }  
  
    .scene-row {  
      display: grid;  
      grid-template-columns: 1fr 1fr;  
      gap: 12px;  
      align-items: center;  
    }  
  
    @media (max-width: 640px) {  
      .hud { grid-template-columns: repeat(2, 1fr); }  
      .scene-row { grid-template-columns: 1fr; }  
    }  
  
    canvas.pixel-canvas {  
      width: 100%;  
      height: auto;  
      aspect-ratio: 4 / 3;  
      image-rendering: pixelated;  
      image-rendering: crisp-edges;  
      border: 2px solid #475569;  
      background: #0b0f16;  
      display: block;  
    }  
  
    .inventory-box {  
      background: var(--panel-2);  
      border: 2px solid var(--border);  
      padding: 10px;  
      min-height: 170px;  
    }  
  
    .inventory-title {  
      font-size: 12px;  
      color: var(--accent);  
      margin-bottom: 8px;  
      border-bottom: 1px dashed #64748b;  
      padding-bottom: 4px;  
    }  
  
    .chips {  
      display: flex;  
      flex-wrap: wrap;  
      gap: 6px;  
    }  
  
    .chip {  
      font-size: 11px;  
      padding: 4px 8px;  
      border: 1px solid #94a3b8;  
      background: #131a24;  
    }  
  
    .dialog-box {  
      background: #f8fafc;  
      color: #0f172a;  
      border: 4px solid #0f172a;  
      outline: 3px solid var(--border);  
      padding: 14px;  
      margin-bottom: 12px;  
      min-height: 112px;  
    }  
  
    .speaker {  
      font-weight: 900;  
      font-size: 12px;  
      text-transform: uppercase;  
      margin-bottom: 6px;  
      color: #1e293b;  
    }  
  
    .dialog-text {  
      font-size: 14px;  
      line-height: 1.45;  
      margin: 0;  
    }  
  
    .choices {  
      display: grid;  
      gap: 8px;  
    }  
  
    .footer-bar {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      flex-wrap: wrap;  
      gap: 8px;  
      margin-top: 10px;  
      font-size: 11px;  
      color: var(--muted);  
    }  
  
    .lock-screen {  
      display: flex;  
      flex-direction: column;  
      gap: 10px;  
      padding: 12px 0;  
    }  
  
    input[type="text"] {  
      background: #0b0f16;  
      color: var(--accent);  
      border: 2px solid var(--accent);  
      padding: 10px 12px;  
      font-family: inherit;  
      font-size: 15px;  
      letter-spacing: 3px;  
      text-transform: uppercase;  
      width: 100%;  
      max-width: 300px;  
    }  
  
    .badge {  
      display: inline-block;  
      padding: 2px 6px;  
      font-size: 11px;  
      border: 1px solid var(--accent);  
      color: var(--accent);  
      margin-top: 6px;  
    }  
  
    .track-note {  
      font-size: 11px;  
      color: #cbd5e1;  
      margin-top: 6px;  
    }  
  </style>  
</head>  
<body>  
  <div class="game-shell">  
    <div class="hud">  
      <div class="hud-box">  
        <span class="hud-label">Alerta del Caso</span>  
        <span class="hud-val" id="hudAlert">10%</span>  
      </div>  
      <div class="hud-box">  
        <span class="hud-label">Puntos Rescate</span>  
        <span class="hud-val" id="hudScore">0</span>  
      </div>  
      <div class="hud-box">  
        <span class="hud-label">Escena</span>  
        <span class="hud-val" id="hudScene">ACCESO</span>  
      </div>  
      <div class="hud-box">  
        <span class="hud-label">Audio Synth</span>  
        <button class="btn btn-small" id="btnMute" type="button">🔊 Activar / Mute</button>  
      </div>  
    </div>  
  
    <!-- PANTALLA DE ACCESO -->  
    <div id="lockScreen" class="stage lock-screen">  
      <div class="speaker">TERMINAL DE EMERGENCIA — EXPEDIENTE 2026</div>  
      <p class="dialog-text" style="color: var(--text);">  
        Tu pareja fue retenida por <strong>El Archivero</strong>. Ingresa la contraseña escondida en tu hoja impresa para abrir el caso.  
      </p>  
      <div style="font-size: 12px; color: var(--muted);">  
        Pista de prueba (demo): <strong>AMOR</strong> (las iniciales de <em>A</em>niversario, <em>M</em>omentos, <em>O</em>portunidades, <em>R</em>escate).  
      </div>  
      <div style="display:flex; gap:8px; flex-wrap:wrap; align-items:center;">  
        <input type="text" id="passInput" placeholder="CLAVE..." maxlength="12" />  
        <button class="btn btn-primary" id="btnUnlock" type="button">DESBLOQUEAR</button>  
      </div>  
      <div id="lockError" style="color: var(--danger); font-size: 12px; min-height: 18px;"></div>  
    </div>  
  
    <!-- PANTALLA DEL JUEGO -->  
    <div id="gameScreen" style="display:none;">  
      <div class="stage" id="stageBox">  
        <div class="scene-row">  
          <div>  
            <canvas id="sceneCanvas" class="pixel-canvas" width="160" height="120"></canvas>  
            <div class="track-note" id="musicLabel">♪ Pista: Suspense de Terminal (Synth)</div>  
          </div>  
          <div class="inventory-box">  
            <div class="inventory-title">EVIDENCIAS &amp; RECONSTRUCCIÓN</div>  
            <div class="chips" id="inventoryChips">  
              <span class="chip" style="color: var(--muted);">Sin evidencias aún</span>  
            </div>  
            <div id="clueBox" style="margin-top:10px; font-size:12px; color:#fde68a;"></div>  
          </div>  
        </div>  
      </div>  
  
      <div class="dialog-box">  
        <div class="speaker" id="speakerName">EL ARCHIVERO</div>  
        <p class="dialog-text" id="dialogText"></p>  
        <div id="feedbackBadge"></div>  
      </div>  
  
      <div class="choices" id="choicesBox"></div>  
  
      <div class="footer-bar">  
        <button class="btn btn-warn btn-small" id="btnHint" type="button">Pedir pista (-1 pt / +10% alerta)</button>  
        <button class="btn btn-small" id="btnRestart" type="button">Reiniciar demo</button>  
      </div>  
    </div>  
  </div>  
  
  <script>  
    // ==========================================  
    // CONFIGURACIÓN RÁPIDA (MODO A + OVERRIDE B)  
    // ==========================================  
    const CONFIG = {  
      passwords: ["AMOR", "1234"],  
      // Si algún día quieres usar PNGs tuyos en vez del pixel art integrado, pon la ruta aquí:  
      customEvidenceImages: {  
        cita1: "",  
        cita2: ""  
      }  
    };  
  
    // ==========================================  
    // MOTOR DE AUDIO CHIPTUNE (WEB AUDIO API)  
    // ==========================================  
    const AudioEngine = {  
      ctx: null,  
      muted: true,  
      timer: null,  
      step: 0,  
      mood: "intro",  
      patterns: {  
        intro: [220, 0, 261.63, 0, 293.66, 0, 246.94, 0],  
        mystery: [196, 220, 261.63, 220, 174.61, 196, 220, 0],  
        twist: [329.63, 311.13, 293.66, 261.63, 220, 246.94, 293.66, 0],  
        victory: [523.25, 659.25, 783.99, 659.25, 587.33, 783.99, 880, 1046.5]  
      },  
      toggle() {  
        if (!this.ctx) {  
          const AudioCtx = window.AudioContext || window.webkitAudioContext;  
          this.ctx = new AudioCtx();  
        }  
        if (this.ctx.state === "suspended") this.ctx.resume();  
        this.muted = !this.muted;  
        if (!this.muted) {  
          this.startLoop();  
        } else {  
          this.stopLoop();  
        }  
        return this.muted;  
      },  
      setMood(mood, label) {  
        this.mood = mood;  
        const el = document.getElementById("musicLabel");  
        if (el && label) el.textContent = "♪ " + label;  
      },  
      playTone(freq, dur = 0.14, type = "square", gainVal = 0.03) {  
        if (this.muted || !this.ctx || !freq) return;  
        const osc = this.ctx.createOscillator();  
        const gain = this.ctx.createGain();  
        osc.type = type;  
        osc.frequency.value = freq;  
        gain.gain.setValueAtTime(gainVal, this.ctx.currentTime);  
        gain.gain.exponentialRampToValueAtTime(0.0001, this.ctx.currentTime + dur);  
        osc.connect(gain);  
        gain.connect(this.ctx.destination);  
        osc.start();  
        osc.stop(this.ctx.currentTime + dur);  
      },  
      startLoop() {  
        this.stopLoop();  
        this.timer = setInterval(() => {  
          const seq = this.patterns[this.mood] || this.patterns.intro;  
          const freq = seq[this.step % seq.length];  
          this.playTone(freq, 0.16, this.mood === "victory" ? "triangle" : "square", 0.022);  
          this.step++;  
        }, 280);  
      },  
      stopLoop() {  
        if (this.timer) clearInterval(this.timer);  
        this.timer = null;  
      }  
    };  
  
    // ==========================================  
    // HISTORIA DE DEMO (7 ESCENAS + GIRO)  
    // ==========================================  
    const SCENES = [  
      {  
        id: "s1",  
        tag: "1/7",  
        mood: "intro",  
        track: "Pista: Interferencia en la Sala B",  
        sceneType: "hostage",  
        speaker: "EL ARCHIVERO",  
        text: "Lo tengo aquí. Está bien, aunque ya pidió agua y se quejó del ruido. Si quieres su ubicación, elige tu primer movimiento.",  
        hint: "Las rutas de sigilo o astucia mantienen baja la alerta.",  
        choices: [  
          { label: "Revisar cámaras viejas (Sigilo)", points: 2, alertDelta: 0, item: "Cuadro congelado", feedback: "Buen ojo. La cámara captó un reflejo." },  
          { label: "Rastrear su último antojo (Astucia)", points: 2, alertDelta: 5, item: "Ticket térmico", feedback: "El Archivero sonrió: 'Demasiado predecible'." },  
          { label: "Patear la puerta de datos (Caos)", points: 1, alertDelta: 15, item: "Bisagra rota", feedback: "¡Ruido! Subió la alerta del edificio." }  
        ]  
      },  
      {  
        id: "s2",  
        tag: "2/7",  
        mood: "mystery",  
        track: "Pista: Recuerdo de Cine (Demo)",  
        sceneType: "date1",  
        revealStage: 0,  
        speaker: "FORENSE VISUAL #1",  
        text: "Se recuperó un pixel art borroso de una cita. Hay palomitas y una pantalla iluminada. ¿Qué plan estamos reconstruyendo?",  
        hint: "Mira el objeto principal en el canvas: es un clásico de tarde.",  
        choices: [  
          { label: "Tarde de cine con palomitas", points: 2, alertDelta: -5, item: "Cita #1: Cine", reveal: 2, feedback: "¡Evidencia verificada! Se enfocó la imagen." },  
          { label: "Un concierto al aire libre", points: 1, alertDelta: 5, item: "Pista dudosa", feedback: "Casi, pero no había bocinas en el registro." },  
          { label: "Comprar tornillos en la ferretería", points: 0, alertDelta: 10, feedback: "El rehén gritó: '¡Eso es mi chamba, no una cita!'" }  
        ]  
      },  
      {  
        id: "s3",  
        tag: "3/7",  
        mood: "mystery",  
        track: "Pista: Interrogatorio",  
        sceneType: "hostage",  
        speaker: "EL ARCHIVERO",  
        text: "Primera prueba sobre ÉL: lo dejé sin su cosa favorita por 5 minutos. ¿Cuál es su reacción más probable?",  
        hint: "Piensa en alguien analítico que odia perder el control.",  
        choices: [  
          { label: "Analiza qué falló y pide café/agua", points: 2, alertDelta: -5, item: "Perfil: Analítico", feedback: "Correcto. Hasta el guardia anotó el dato." },  
          { label: "Se pone a bailar cumbia", points: 0, alertDelta: 12, feedback: "¡Alarma! Eso solo pasa en modo fiesta." },  
          { label: "Suspira largo y mira el reloj", points: 1, alertDelta: 0, item: "Nota de paciencia", feedback: "Bastante cerca de la realidad." }  
        ]  
      },  
      {  
        id: "s4",  
        tag: "4/7",  
        mood: "mystery",  
        track: "Pista: Café y Lluvia (Demo)",  
        sceneType: "date2",  
        revealStage: 0,  
        speaker: "FORENSE VISUAL #2",  
        text: "Segunda reconstrucción: una taza humeante junto a una ventana con gotas. ¿Qué momento del archivo es?",  
        hint: "Es el refugio clásico cuando llueve o hace frío.",  
        choices: [  
          { label: "Café de emergencia bajo la lluvia", points: 2, alertDelta: -5, item: "Cita #2: Café", reveal: 2, feedback: "¡Imagen restaurada al 100%!" },  
          { label: "Camping en el desierto", points: 0, alertDelta: 10, feedback: "Error de clima. Cero nubes ahí." },  
          { label: "Carrera de karts", points: 1, alertDelta: 5, feedback: "Buen intento, pero no hay casco en el cuadro." }  
        ]  
      },  
      {  
        id: "s5",  
        tag: "5/7",  
        mood: "mystery",  
        track: "Pista: Archivo de la Relación",  
        sceneType: "hostage",  
        speaker: "TERMINAL DE MEMORIA",  
        text: "Prueba de la relación: cuando ambos tienen cero energía después de un día pesado, ¿cuál es la mejor extracción?",  
        hint: "Menos fricción, más comodidad.",  
        choices: [  
          { label: "Comida rica + modo tranquis sin prisas", points: 2, alertDelta: -5, item: "Protocolo Cómplice", feedback: "Protocolo aprobado por ambos." },  
          { label: "Resolver 40 ecuaciones de memoria", points: 0, alertDelta: 10, feedback: "El sistema marcó 'agotamiento inmediato'." },  
          { label: "Un reto sorpresa de 12 horas", points: 1, alertDelta: 5, feedback: "Solo si hay premio doble." }  
        ]  
      },  
      {  
        id: "s6",  
        tag: "6/7",  
        mood: "twist",  
        track: "Pista: ¡GIRO DE TRAMA!",  
        sceneType: "twist",  
        speaker: "EL ARCHIVERO (SIN DISFRAZ)",  
        text: "¡ESPERA! Se cae la máscara... El Archivero eras TÚ MISMO del futuro (o un cómplice del grupo) secuestrando el plan para proteger el aniversario. ¿Qué haces?",  
        hint: "Cualquier opción cierra el caso, pero cambia el sello final.",  
        choices: [  
          { label: "Perdonarlo y cobrar el rescate completo", points: 3, alertDelta: -15, item: "Sello: Giro Resuelto", feedback: "¡Plot twist! El caso se volvió legendario." },  
          { label: "Interrogarlo por una pista extra de la salida", points: 2, alertDelta: -5, item: "Pista Extra", feedback: "Confesó todo bajo presión." },  
          { label: "Dejarlo encerrado un minuto por el susto", points: 1, alertDelta: 10, feedback: "Justicia poética." }  
        ]  
      },  
      {  
        id: "s7",  
        tag: "7/7",  
        mood: "victory",  
        track: "Pista: Extracción Exitosa",  
        sceneType: "hostage",  
        speaker: "CUARTEL DE ANIVERSARIO",  
        text: "Puerta abierta. El rehén está a salvo y la salida ya está lista. Última decisión: ¿cómo cierras la misión?",  
        hint: "Suma tus puntos finales para ver tu cofre.",  
        choices: [  
          { label: "Activar modo celebración oficial", points: 2, alertDelta: -10, item: "Pase de Extracción", feedback: "¡Misión cumplida!" },  
          { label: "Guardar un vale sorpresa para después", points: 2, alertDelta: 0, item: "Vale Secreto", feedback: "¡Misión cumplida con reserva!" }  
        ]  
      }  
    ];  
  
    const state = {  
      index: 0,  
      score: 0,  
      alert: 10,  
      inventory: [],  
      revealDate1: 0,  
      revealDate2: 0,  
      tick: 0,  
      finished: false  
    };  
  
    // ==========================================  
    // RENDER PIXEL ART CON ANIMACIÓN IDLE  
    // ==========================================  
    const canvas = document.getElementById("sceneCanvas");  
    const ctx = canvas.getContext("2d");  
  
    function drawRect(x, y, w, h, color) {  
      ctx.fillStyle = color;  
      ctx.fillRect(Math.round(x), Math.round(y), Math.round(w), Math.round(h));  
    }  
  
    function drawCharacter(x, y, opts) {  
      const bob = Math.round(Math.sin(state.tick * 0.08 + (opts.phase || 0)) * 1.5);  
      const blink = (state.tick % 90) > 84;  
      const py = y + bob;  
  
      // Sombra  
      drawRect(x + 2, y + 26, 16, 3, "rgba(0,0,0,0.45)");  
      // Cuerpo / sudadera  
      drawRect(x + 3, py + 14, 14, 12, opts.shirt || "#38bdf8");  
      // Cabeza  
      drawRect(x + 4, py + 3, 12, 11, opts.skin || "#f1c29b");  
      // Cabello  
      drawRect(x + 3, py + 1, 14, 4, opts.hair || "#1e293b");  
      if (opts.bandana) {  
        drawRect(x + 3, py + 4, 14, 2, "#f8fafc");  
      }  
      if (opts.hat) {  
        drawRect(x + 1, py + 1, 18, 3, "#78350f");  
        drawRect(x + 5, py - 2, 10, 4, "#92400e");  
      }  
      // Ojos  
      if (!blink) {  
        drawRect(x + 6, py + 8, 2, 2, "#0f172a");  
        drawRect(x + 12, py + 8, 2, 2, "#0f172a");  
      } else {  
        drawRect(x + 6, py + 9, 2, 1, "#0f172a");  
        drawRect(x + 12, py + 9, 2, 1, "#0f172a");  
      }  
      // Gota de sudor si está secuestrado  
      if (opts.sweat) {  
        drawRect(x + 17, py + 4 + (state.tick % 4), 2, 3, "#60a5fa");  
      }  
    }  
  
    function drawDateArt(type, level) {  
      // Fondo base  
      drawRect(0, 0, 160, 120, type === "date1" ? "#172554" : "#1f2937");  
      // Rejilla de escáner  
      for (let y = 0; y < 120; y += 8) {  
        drawRect(0, y, 160, 1, "rgba(148,163,184,0.12)");  
      }  
  
      if (type === "date1") {  
        // Cine + palomitas  
        drawRect(24, 18, 112, 54, level >= 1 ? "#e2e8f0" : "#334155");  
        if (level >= 2) {  
          drawRect(40, 28, 80, 34, "#38bdf8");  
          drawRect(60, 78, 40, 26, "#ef4444");  
          drawRect(64, 72, 32, 8, "#fef08a");  
        }  
      } else {  
        // Café + lluvia  
        drawRect(20, 20, 64, 56, level >= 1 ? "#7dd3fc" : "#334155");  
        if (level >= 2) {  
          drawRect(98, 56, 34, 34, "#f8fafc");  
          drawRect(104, 62, 22, 22, "#78350f");  
          drawRect(108, 44, 4, 10, "rgba(255,255,255,0.6)");  
          drawRect(118, 42, 4, 12, "rgba(255,255,255,0.6)");  
        }  
      }  
  
      if (level < 2) {  
        drawRect(12, 92, 136, 18, "rgba(239,68,68,0.25)");  
        ctx.fillStyle = "#fca5a5";  
        ctx.font = "bold 9px monospace";  
        ctx.fillText("IMAGEN RECONSTRUYENDOSE...", 18, 104);  
      } else {  
        ctx.fillStyle = "#4ade80";  
        ctx.font = "bold 10px monospace";  
        ctx.fillText("VERIFICADO", 52, 112);  
      }  
    }  
  
    function renderFrame() {  
      state.tick++;  
      const scene = SCENES[state.index] || SCENES[SCENES.length - 1];  
  
      if (state.finished) {  
        drawRect(0, 0, 160, 120, "#052e16");  
        drawCharacter(42, 62, { shirt: "#4ade80", hair: "#1e293b", phase: 0 });  
        drawCharacter(96, 62, { shirt: "#111827", hair: "#0f172a", bandana: true, phase: 2 });  
        ctx.fillStyle = "#bbf7d0";  
        ctx.font = "bold 10px monospace";  
        ctx.fillText("RESCATE COMPLETADO", 32, 28);  
      } else if (scene.sceneType === "date1") {  
        drawDateArt("date1", state.revealDate1);  
      } else if (scene.sceneType === "date2") {  
        drawDateArt("date2", state.revealDate2);  
      } else {  
        // Sala de expediente con personajes  
        drawRect(0, 0, 160, 120, "#111827");  
        drawRect(0, 88, 160, 32, "#1f2937");  
        // Detective (ella)  
        drawCharacter(22, 60, { shirt: "#e5e7eb", hair: "#3f2e21", phase: 0 });  
        // Villano  
        const villainColor = scene.sceneType === "twist" ? "#4ade80" : "#92400e";  
        drawCharacter(72, 60, { shirt: villainColor, hair: "#111827", hat: scene.sceneType !== "twist", phase: 1.4 });  
        // Rehén (tú)  
        drawCharacter(122, 60, { shirt: "#090d16", hair: "#0f172a", bandana: true, sweat: true, phase: 2.8 });  
      }  
  
      requestAnimationFrame(renderFrame);  
    }  
  
    // ==========================================  
    // LÓGICA DEL JUEGO  
    // ==========================================  
    function updateHUD() {  
      state.alert = Math.max(0, Math.min(100, state.alert));  
      document.getElementById("hudAlert").textContent = state.alert + "%";  
      document.getElementById("hudAlert").style.color =  
        state.alert >= 70 ? "var(--danger)" : state.alert >= 40 ? "var(--warn)" : "var(--accent)";  
      document.getElementById("hudScore").textContent = state.score;  
      document.getElementById("hudScene").textContent = state.finished ? "FIN" : SCENES[state.index].tag;  
  
      const chips = document.getElementById("inventoryChips");  
      if (!state.inventory.length) {  
        chips.innerHTML = '<span class="chip" style="color: var(--muted);">Sin evidencias aún</span>';  
      } else {  
        chips.innerHTML = state.inventory.map(item => `<span class="chip">◆ ${item}</span>`).join("");  
      }  
    }  
  
    function renderScene() {  
      updateHUD();  
      const clueBox = document.getElementById("clueBox");  
      clueBox.textContent = "";  
  
      if (state.finished) {  
        AudioEngine.setMood("victory", "Victoria de Aniversario");  
        let tier = "Bronce — Rescate con turbulencia";  
        let prize = "Elegir la próxima peli o un dulce extra.";  
        if (state.score >= 13) {  
          tier = "Oro — Mente Maestra del Rescate";  
          prize = "Vale comodín + primera pista de un extra de la salida.";  
        } else if (state.score >= 9) {  
          tier = "Plata — Operación Limpia";  
          prize = "Vale por antojo/cena o masaje.";  
        }  
        document.getElementById("speakerName").textContent = "COFRE DE RECOMPENSAS";  
        document.getElementById("dialogText").textContent =  
          `Puntaje final: ${state.score} pts · Alerta final: ${state.alert}%. Rango: ${tier}. Premio demo: ${prize}`;  
        document.getElementById("feedbackBadge").innerHTML = `<span class="badge">CASO CERRADO</span>`;  
        document.getElementById("choicesBox").innerHTML =  
          `<button class="btn btn-primary" onclick="restartGame()">Jugar otra vez</button>`;  
        return;  
      }  
  
      const scene = SCENES[state.index];  
      AudioEngine.setMood(scene.mood, scene.track);  
      document.getElementById("speakerName").textContent = scene.speaker;  
      document.getElementById("dialogText").textContent = scene.text;  
      document.getElementById("feedbackBadge").innerHTML = "";  
  
      const choicesBox = document.getElementById("choicesBox");  
      choicesBox.innerHTML = "";  
  
      scene.choices.forEach(choice => {  
        const btn = document.createElement("button");  
        btn.className = "btn";  
        btn.textContent = "▶ " + choice.label;  
        btn.onclick = () => selectChoice(scene, choice);  
        choicesBox.appendChild(btn);  
      });  
    }  
  
    function selectChoice(scene, choice) {  
      state.score += choice.points;  
      state.alert += choice.alertDelta;  
      if (choice.item && !state.inventory.includes(choice.item)) {  
        state.inventory.push(choice.item);  
      }  
      if (scene.sceneType === "date1") state.revealDate1 = choice.reveal || 1;  
      if (scene.sceneType === "date2") state.revealDate2 = choice.reveal || 1;  
  
      if (choice.alertDelta > 0) {  
        const stage = document.getElementById("stageBox");  
        stage.classList.remove("shake");  
        void stage.offsetWidth;  
        stage.classList.add("shake");  
        AudioEngine.playTone(140, 0.22, "sawtooth", 0.05);  
      } else {  
        AudioEngine.playTone(587.33, 0.12, "triangle", 0.04);  
      }  
  
      updateHUD();  
      document.getElementById("feedbackBadge").innerHTML =  
        `<span class="badge">${choice.feedback} (${choice.points >= 0 ? "+" : ""}${choice.points} pts)</span>`;  
  
      const choicesBox = document.getElementById("choicesBox");  
      choicesBox.innerHTML = `<button class="btn btn-primary" id="btnNext">CONTINUAR ▶</button>`;  
      document.getElementById("btnNext").onclick = () => {  
        if (state.index < SCENES.length - 1) {  
          state.index++;  
        } else {  
          state.finished = true;  
        }  
        renderScene();  
      };  
    }  
  
    function restartGame() {  
      state.index = 0;  
      state.score = 0;  
      state.alert = 10;  
      state.inventory = [];  
      state.revealDate1 = 0;  
      state.revealDate2 = 0;  
      state.finished = false;  
      renderScene();  
    }  
  
    document.getElementById("btnUnlock").onclick = () => {  
      const val = document.getElementById("passInput").value.trim().toUpperCase();  
      if (CONFIG.passwords.includes(val)) {  
        document.getElementById("lockScreen").style.display = "none";  
        document.getElementById("gameScreen").style.display = "block";  
        state.score += 1;  
        state.inventory.push("Clave desbloqueada");  
        AudioEngine.playTone(523.25, 0.15, "square", 0.04);  
        renderFrame();  
        renderScene();  
      } else {  
        document.getElementById("lockError").textContent = "Clave incorrecta. Prueba con AMOR.";  
        AudioEngine.playTone(130, 0.25, "sawtooth", 0.05);  
      }  
    };  
  
    document.getElementById("btnHint").onclick = () => {  
      if (state.finished) return;  
      const scene = SCENES[state.index];  
      state.score = Math.max(0, state.score - 1);  
      state.alert = Math.min(100, state.alert + 10);  
      document.getElementById("clueBox").textContent = "Pista del cuartel: " + scene.hint;  
      updateHUD();  
    };  
  
    document.getElementById("btnRestart").onclick = restartGame;  
  
    document.getElementById("btnMute").onclick = (e) => {  
      const muted = AudioEngine.toggle();  
      e.target.textContent = muted ? "🔇 Silenciado" : "🔊 Sonando";  
    };  
  </script>  
</body>  
</html>  
