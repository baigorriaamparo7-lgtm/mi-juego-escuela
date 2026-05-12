<!DOCTYPE html>

<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PokéEntrenamiento — Aprende Jugando</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P\\\&family=Nunito:wght@400;600;700;800;900\\\&display=swap" rel="stylesheet">
  <style>
    :root {
      --pk-red:       #CC0000;
      --pk-red-dark:  #880000;
      --pk-yellow:    #FFCB05;
      --pk-yellow-dk: #CC9900;
      --pk-blue:      #1A4FA0;
      --dark:         #0d0d1a;
      --dark2:        #14142a;
      --dark3:        #1e1e3a;
      --border:       #2a2a50;
      --text:         #f0f0f8;
      --muted:        #7070a0;
      --cat1:         #FF6B35; /\\\* Aguda / Carnivoro \\\*/
      --cat2:         #3BC8D8; /\\\* Grave / Herbivoro \\\*/
      --cat3:         #FFCB05; /\\\* Esdruj / Omnivoro \\\*/
      --ok:           #3CB870;
      --fail:         #CC2222;
    }

&#x20;   \*, \*::before, \*::after { box-sizing: border-box; margin: 0; padding: 0; }
body {
font-family: 'Nunito', sans-serif;
background: var(--dark);
color: var(--text);
min-height: 100vh;
display: flex;
align-items: center;
justify-content: center;
padding: 12px;
overflow-x: hidden;
}

&#x20;   body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: radial-gradient(circle, rgba(255,203,5,0.08) 1px, transparent 1px);
      background-size: 28px 28px;
      pointer-events: none;
    }

    #app { position: relative; z-index: 1; width: 100%; max-width: 530px; }

    .pokedex {
      border-radius: 22px;
      overflow: hidden;
      box-shadow: 0 0 0 3px #550000, 0 24px 70px rgba(204,0,0,0.28), 0 6px 24px rgba(0,0,0,0.9);
    }

    .pdx-top {
      background: linear-gradient(140deg, var(--pk-red) 0%, var(--pk-red-dark) 100%);
      padding: 13px 18px;
      display: flex; align-items: center; gap: 10px;
      border-bottom: 3px solid #770000;
    }
    .top-lens {
      width: 40px; height: 40px; border-radius: 50%;
      background: radial-gradient(circle at 32% 32%, #80c0ff 0%, var(--pk-blue) 60%, #0a2060 100%);
      border: 3px solid #050505;
      box-shadow: 0 0 12px rgba(26,79,200,0.7);
    }
    .pdx-title {
      margin-left: auto; font-family: 'Press Start 2P', monospace;
      font-size: 10px; color: var(--pk-yellow);
    }

    .pdx-body { background: linear-gradient(180deg, var(--dark2) 0%, var(--dark) 100%); padding: 22px; }

    .screen { display: none; }
    .screen.active { display: block; animation: fadeSlide .32s ease; }
    @keyframes fadeSlide { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }

    /\\\* MENU SELECTION \\\*/
    .menu-grid { display: grid; grid-template-columns: 1fr; gap: 15px; margin-top: 20px; }
    .btn-menu {
      background: var(--dark3); border: 2px solid var(--border); color: #fff;
      padding: 20px; border-radius: 15px; cursor: pointer; text-align: left;
      transition: all 0.2s; display: flex; align-items: center; gap: 15px;
    }
    .btn-menu:hover { border-color: var(--pk-yellow); transform: scale(1.02); background: #252545; }
    .btn-menu i { font-size: 30px; }
    .btn-menu div b { display: block; font-family: 'Press Start 2P'; font-size: 10px; color: var(--pk-yellow); margin-bottom: 5px; }
    .btn-menu div span { font-size: 12px; color: var(--muted); }

    /\\\* GAME ELEMENTS \\\*/
    .stats-row { display: flex; gap: 8px; margin-bottom: 14px; }
    .stat-chip { flex: 1; background: var(--dark3); border: 1px solid var(--border); border-radius: 10px; padding: 8px 6px; text-align: center; }
    .chip-lbl { font-family: 'Press Start 2P', monospace; font-size: 7px; color: var(--muted); display: block; margin-bottom: 4px; }
    .chip-val { font-family: 'Press Start 2P', monospace; font-size: 17px; }

    .word-card {
      background: var(--dark3); border: 2px solid var(--border); border-radius: 16px;
      padding: 30px 20px; text-align: center; margin-bottom: 18px; min-height: 140px;
      position: relative; overflow: hidden;
    }
    .w-word { font-family: 'Press Start 2P', monospace; font-size: 24px; color: #fff; margin: 10px 0; }
    .fb-badge { position: absolute; top: 10px; right: 10px; padding: 4px 10px; border-radius: 20px; font-weight: 900; font-size: 10px; opacity: 0; }
    .fb-badge.show { opacity: 1; }

    .opts-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-bottom: 15px; }
    .btn-opt {
      border: none; border-radius: 12px; padding: 15px 5px; font-weight: 900; cursor: pointer;
      color: #fff; transition: transform 0.1s; font-size: 11px;
    }
    .btn-opt:active { transform: translateY(3px); }
    .btn-opt:disabled { opacity: 0.5; cursor: default; }

    .b-1 { background: var(--cat1); box-shadow: 0 4px 0 #883300; }
    .b-2 { background: var(--cat2); box-shadow: 0 4px 0 #1A7A8A; }
    .b-3 { background: var(--cat3); box-shadow: 0 4px 0 #996600; color: #000; }

    .btn-next {
      display: none; width: 100%; background: var(--pk-blue); color: #fff;
      border: none; border-radius: 10px; padding: 12px; font-family: 'Press Start 2P'; font-size: 10px; margin-top: 10px;
    }
    .btn-next.show { display: block; }

    .bg-balls { position: fixed; inset: 0; pointer-events: none; z-index: 0; }
    .bg-ball { position: absolute; opacity: 0.05; animation: floatUp linear infinite; }
    @keyframes floatUp { 0% { transform: translateY(110vh) rotate(0deg); } 100% { transform: translateY(-20vh) rotate(360deg); } }





</style>
</head>
<body>

<div class="bg-balls" id="bgBalls"></div>

<div id="app">
  <div class="pokedex">
    <div class="pdx-top">
      <div class="top-lens"></div>
      <div class="pdx-title" id="pdxTitle">POKÉ-TRAINING</div>
    </div>

&#x20;   <div class="pdx-body">
<div class="screen active" id="s-menu">
<div style="text-align: center; margin-bottom: 20px;">
<h2 style="font-family: 'Press Start 2P'; font-size: 16px; color: var(--pk-yellow);">¿QUÉ QUIERES ENTRENAR?</h2>
</div>
<div class="menu-grid">
<button class="btn-menu" onclick="initMode('lengua')">
*📚*
<div>
**LENGUA**
<span>Reglas de acentuación (Agudas, Graves...)</span>
</div>
</button>
<button class="btn-menu" onclick="initMode('ciencias')">
*🦁*
<div>
**CIENCIAS NATURALES**
<span>Clasificación de animales (Alimentación)</span>
</div>
</button>
</div>
</div>

&#x20;     <div class="screen" id="s-game">
        <div class="stats-row">
          <div class="stat-chip"><span class="chip-lbl">PUNTOS</span><span class="chip-val" id="scoreVal" style="color:var(--pk-yellow)">0</span></div>
          <div class="stat-chip"><span class="chip-lbl">RACHA</span><span class="chip-val" id="streakVal" style="color:#FF8844">0</span></div>
          <div class="stat-chip"><span class="chip-lbl">FALTAN</span><span class="chip-val" id="leftVal" style="color:var(--cat2)">0</span></div>
        </div>

        <div class="word-card" id="wordCard">
          <span class="chip-lbl" id="qLabel">¿CÓMO SE CLASIFICA?</span>
          <div class="w-word" id="wordTxt">---</div>
          <div id="wHint" style="font-size:12px; color:var(--pk-yellow); margin-top:10px;"></div>
          <div class="fb-badge" id="fbBadge"></div>
        </div>

        <div class="opts-grid">
          <button class="btn-opt b-1" id="opt1" onclick="pick(1)"></button>
          <button class="btn-opt b-2" id="opt2" onclick="pick(2)"></button>
          <button class="btn-opt b-3" id="opt3" onclick="pick(3)"></button>
        </div>

        <button class="btn-next" id="btnNext" onclick="advance()">SIGUIENTE ▶</button>
      </div>

      <div class="screen" id="s-end" style="text-align:center">
        <h2 style="font-family:'Press Start 2P'; color:var(--pk-yellow); margin-bottom:20px;">¡FIN DEL ENTRENAMIENTO!</h2>
        <div id="finalScore" style="font-size:24px; font-weight:900; margin-bottom:20px;"></div>
        <button class="btn-menu" style="justify-content:center; width:100%" onclick="location.reload()">
            <b>VOLVER AL INICIO</b>
        </button>
      </div>

    </div>


</div>
</div>

<script>
const DB\\\_LENGUA = \\\[
    { w: "Café", t: 1, h: "Aguda: Última sílaba" }, { w: "Árbol", t: 2, h: "Grave: Penúltima sílaba" },
    { w: "Música", t: 3, h: "Esdrújula: Antepenúltima" }, { w: "Ratón", t: 1, h: "Aguda" },
    { w: "Lápiz", t: 2, h: "Grave" }, { w: "Médico", t: 3, h: "Esdrújula" },
    { w: "Camión", t: 1, h: "Aguda" }, { w: "Casa", t: 2, h: "Grave" },
    { w: "Sílaba", t: 3, h: "Esdrújula" }, { w: "Papel", t: 1, h: "Aguda" }
];

const DB\\\_CIENCIAS = \\\[
    { w: "León", t: 1, h: "Carnívoro: Come carne" }, { w: "Vaca", t: 2, h: "Herbívoro: Come plantas" },
    { w: "Cerdo", t: 3, h: "Omnívoro: Come de todo" }, { w: "Tiburón", t: 1, h: "Carnívoro" },
    { w: "Elefante", t: 2, h: "Herbívoro" }, { w: "Oso", t: 3, h: "Omnívoro" },
    { w: "Lobo", t: 1, h: "Carnívoro" }, { w: "Conejo", t: 2, h: "Herbívoro" },
    { w: "Humano", t: 3, h: "Omnívoro" }, { w: "Águila", t: 1, h: "Carnívoro" }
];

let currentDB = \\\[];
let currentIndex = 0;
let score = 0;
let streak = 0;
let waiting = false;

function initMode(mode) {
    if(mode === 'lengua') {
        currentDB = shuffle(DB\\\_LENGUA);
        setupButtons("AGUDA", "GRAVE", "ESDRÚJULA");
        document.getElementById('pdxTitle').textContent = "POKÉ-LENGUA";
    } else {
        currentDB = shuffle(DB\\\_CIENCIAS);
        setupButtons("CARNÍVORO", "HERBÍVORO", "OMNÍVORO");
        document.getElementById('pdxTitle').textContent = "POKÉ-CIENCIAS";
    }
    currentIndex = 0;
    score = 0;
    streak = 0;
    showScreen('s-game');
    loadQuestion();
}

function setupButtons(b1, b2, b3) {
    document.getElementById('opt1').textContent = b1;
    document.getElementById('opt2').textContent = b2;
    document.getElementById('opt3').textContent = b3;
}

function loadQuestion() {
    waiting = false;
    const item = currentDB\\\[currentIndex];
    document.getElementById('wordTxt').textContent = item.w;
    document.getElementById('wHint').textContent = "";
    document.getElementById('fbBadge').classList.remove('show');
    document.getElementById('btnNext').classList.remove('show');
    document.getElementById('wordCard').style.borderColor = "#2a2a50";
    
    document.querySelectorAll('.btn-opt').forEach(b => {
        b.disabled = false;
        b.style.opacity = "1";
    });

    updateStats();
}

function pick(option) {
    if(waiting) return;
    waiting = true;
    const item = currentDB\\\[currentIndex];
    const isCorrect = (option === item.t);
    const badge = document.getElementById('fbBadge');
    
    document.querySelectorAll('.btn-opt').forEach(b => b.disabled = true);

    if(isCorrect) {
        score += 10 + (streak \\\* 2);
        streak++;
        badge.textContent = "¡CORRECTO!";
        badge.style.background = "var(--ok)";
        document.getElementById('wordCard').style.borderColor = "var(--ok)";
    } else {
        streak = 0;
        badge.textContent = "INCORRECTO";
        badge.style.background = "var(--fail)";
        document.getElementById('wordCard').style.borderColor = "var(--fail)";
    }

    document.getElementById('wHint').textContent = item.h;
    badge.classList.add('show');
    document.getElementById('btnNext').classList.add('show');
    updateStats();
}

function advance() {
    currentIndex++;
    if(currentIndex >= currentDB.length) {
        showScreen('s-end');
        document.getElementById('finalScore').textContent = `Puntuación Total: ${score}`;
    } else {
        loadQuestion();
    }
}

function updateStats() {
    document.getElementById('scoreVal').textContent = score;
    document.getElementById('streakVal').textContent = streak;
    document.getElementById('leftVal').textContent = currentDB.length - currentIndex;
}

function showScreen(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
}

function shuffle(a) { return a.sort(() => Math.random() - 0.5); }

// Generar Pokeballs de fondo
function makeBg() {
    const c = document.getElementById('bgBalls');
    for(let i=0; i<10; i++) {
        const d = document.createElement('div');
        d.className = 'bg-ball';
        d.innerHTML = `<svg width="40" height="40" viewBox="0 0 100 100"><circle cx="50" cy="50" r="45" fill="white" stroke="black" stroke-width="5"/><path d="M5 50 A45 45 0 0 1 95 50 Z" fill="red"/><circle cx="50" cy="50" r="10" fill="white" stroke="black" stroke-width="5"/></svg>`;
        d.style.left = Math.random() \\\* 100 + "%";
        d.style.animationDuration = (10 + Math.random() \\\* 10) + "s";
        d.style.animationDelay = Math.random() \\\* 10 + "s";
        c.appendChild(d);
    }
}
makeBg();

</body>
</html>


