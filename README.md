# musical-octo-spoon
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bestie Sleepover ✨</title>
<style>
  :root{
    --pink:#f7b7cf;
    --blush:#fff0f6;
    --rose:#c85f8b;
    --rose-soft:#f8d9e6;
    --lav:#ddd4f5;
    --lav-deep:#9c89d0;
    --cream:#fffaf5;
    --gold:#ffe9a8;
    --gold-deep:#f7d36b;
    --mint:#dffaf2;
    --ink:#463846;
    --muted:#816f7d;
    --white:#fff;
    --shadow:0 16px 38px rgba(120,72,100,.18);
    --radius:28px;
  }

  *{box-sizing:border-box}

  html{scroll-behavior:smooth}

  body{
    margin:0;
    font-family: ui-rounded, "Avenir Next", "Trebuchet MS", system-ui, sans-serif;
    color:var(--ink);
    background:
      radial-gradient(circle at 15% 15%, rgba(255,214,228,.95), transparent 18%),
      radial-gradient(circle at 85% 18%, rgba(222,216,255,.95), transparent 20%),
      radial-gradient(circle at 50% 90%, rgba(255,239,171,.8), transparent 18%),
      linear-gradient(145deg, #fffafc 0%, #f9f0ff 40%, #fff4f8 72%, #fffaf0 100%);
    min-height:100vh;
    overflow-x:hidden;
    display:flex;
    align-items:flex-start;
    justify-content:center;
    padding:22px 12px 40px;
  }

  .app-shell{
    width:min(100%, 430px);
    background:rgba(255,255,255,.7);
    border:1px solid rgba(255,255,255,.86);
    border-radius:34px;
    box-shadow:0 18px 50px rgba(90,63,95,.18);
    backdrop-filter:blur(14px);
    overflow:hidden;
    position:relative;
  }

  .app-topbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:18px 18px 12px;
    background:linear-gradient(180deg, rgba(255,255,255,.9), rgba(255,255,255,.6));
    border-bottom:1px solid rgba(170,136,176,.12);
    position:sticky;
    top:0;
    z-index:10;
  }

  .app-topbar .left {
    display:flex;
    align-items:center;
    gap:10px;
    font-weight:800;
    color:#5b3d61;
  }

  .dot{
    width:10px;
    height:10px;
    border-radius:50%;
    background:linear-gradient(135deg, var(--rose), #f7bfa4);
    box-shadow:0 0 0 6px rgba(255,200,223,.4);
  }

  .app-topbar .right{
    background:linear-gradient(135deg, #fef3d1, #f9e8ff);
    color:#6c4f7d;
    border-radius:999px;
    padding:7px 10px;
    font-size:.7rem;
    font-weight:800;
  }

  body::before,
  body::after{
    content:"";
    position:fixed;
    width:200px;
    height:200px;
    border-radius:50%;
    background:rgba(255,255,255,.22);
    filter:blur(18px);
    z-index:0;
    pointer-events:none;
  }

  body::before{top:-50px; left:-35px}
  body::after{bottom:-45px; right:-20px}

  body::selection{background:rgba(200,95,139,.2)}

  header, main{position:relative; z-index:1}

  header{
    padding:42px 20px 10px;
    text-align:center;
  }

  .sparkle{font-size:1.5rem; letter-spacing:.25rem; animation:bounce 2.8s ease-in-out infinite}

  @keyframes bounce {
    0%, 100% { transform: translateY(0) scale(1) }
    50% { transform: translateY(-6px) scale(1.06) }
  }

  h1{
    margin:8px 0 5px;
    font-size:clamp(2.5rem,7vw,5rem);
    letter-spacing:-.07em;
    line-height:0.9;
    color:#5f3b61;
    text-shadow:0 4px 18px rgba(192,117,161,.12);
  }

  .royal-badge{
    display:inline-block;
    padding:8px 15px;
    border-radius:999px;
    background:linear-gradient(135deg, #fff2d1, #ffe3eb);
    border:1px solid rgba(201,167,88,.22);
    color:#7b4d77;
    font-weight:800;
    letter-spacing:.10em;
    text-transform:uppercase;
    font-size:.68rem;
    margin-top:8px;
  }

  .subtitle{
    color:var(--muted);
    font-size:1.05rem;
    margin-bottom:18px;
  }

  .stat-row{
    display:grid;
    grid-template-columns:repeat(3, minmax(0, 1fr));
    gap:10px;
    margin-top:18px;
  }

  .stat-card{
    min-width:0;
    background:linear-gradient(180deg, rgba(255,255,255,.8), rgba(255,248,252,.78));
    border:1px solid rgba(255,255,255,.95);
    backdrop-filter:blur(6px);
    border-radius:18px;
    box-shadow:0 10px 20px rgba(120,72,100,.08);
    padding:10px 12px;
  }

  .stat-card .label{
    display:block;
    font-size:.72rem;
    letter-spacing:.08em;
    text-transform:uppercase;
    color:var(--muted);
    margin-bottom:6px;
  }

  .stat-card strong{
    font-size:1.08rem;
    color:var(--ink);
  }

  .wrap{max-width:100%;margin:auto;padding:0 14px 94px}

  .hero{
    background:linear-gradient(135deg, rgba(255,255,255,.82), rgba(255,244,250,.8));
    border:1px solid rgba(255,255,255,.95);
    box-shadow:0 12px 28px rgba(120,72,100,.12);
    border-radius:28px;
    padding:18px 16px;
    display:grid;
    grid-template-columns:1fr;
    gap:14px;
    align-items:center;
    backdrop-filter:blur(10px);
    margin-top:8px;
    position:relative;
    overflow:hidden;
  }

  .hero::before{
    content:"✨ ✨ ✨";
    position:absolute;
    right:22px;
    top:18px;
    color:rgba(199,119,161,.35);
    font-size:1.2rem;
    letter-spacing:.4rem;
  }

  .eyebrow{
    display:inline-block;
    font-size:.72rem;
    letter-spacing:.12em;
    text-transform:uppercase;
    background:var(--rose-soft);
    color:var(--rose);
    font-weight:800;
    border-radius:999px;
    padding:8px 12px;
    margin-bottom:10px;
  }

  .hero h2{
    font-size:clamp(1.7rem, 3vw, 2.6rem);
    line-height:1.1;
    margin:0 0 10px;
    letter-spacing:-.05em;
  }

  .hero p{margin:0 0 14px; color:var(--muted); line-height:1.6}

  .pill-row{display:flex; flex-wrap:wrap; gap:8px; margin-top:12px}

  .pill{
    display:inline-block;
    padding:8px 12px;
    border-radius:999px;
    background:linear-gradient(135deg, var(--blush), #fdf0f8);
    color:var(--rose);
    font-weight:700;
    font-size:.82rem;
    border:1px solid rgba(200,95,139,.12);
  }

  .hero-side{
    display:grid;
    gap:14px;
  }

  .mini-card{
    background:linear-gradient(145deg, rgba(255,255,255,.9), rgba(246,239,255,.82));
    border:1px solid rgba(255,255,255,.9);
    border-radius:20px;
    padding:16px 18px;
    box-shadow:0 10px 20px rgba(124,92,135,.08);
  }

  .mini-card .tiny-label{
    display:block;
    font-size:.72rem;
    letter-spacing:.08em;
    text-transform:uppercase;
    color:var(--muted);
    margin-bottom:8px;
  }

  .playlist-name{
    font-weight:800;
    color:var(--ink);
    line-height:1.5;
  }

  button{
    border:0;
    border-radius:16px;
    padding:12px 16px;
    background:linear-gradient(135deg, var(--rose), #d96d96);
    color:white;
    font-weight:800;
    cursor:pointer;
    box-shadow:0 8px 18px rgba(200,95,139,.25);
    transition:transform .18s ease, box-shadow .18s ease, opacity .18s ease;
  }

  button:hover{transform:translateY(-1px); box-shadow:0 12px 22px rgba(200,95,139,.28)}
  button:active{transform:translateY(1px)}
  button.secondary{
    background:linear-gradient(135deg, #efe9ff, #e9f5ff);
    color:#5f4b6b;
    box-shadow:none;
  }

  .toolbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap:10px;
    flex-wrap:wrap;
    margin-top:20px;
  }

  .mood-picker{
    display:flex;
    flex-wrap:wrap;
    gap:8px;
  }

  .mood-btn{
    padding:8px 10px;
    border-radius:999px;
    background:#f4efe8;
    color:var(--ink);
    box-shadow:none;
    font-size:.78rem;
  }

  .mood-btn.active{
    background:linear-gradient(135deg, var(--pink), #f5d4e7);
    color:var(--ink);
    box-shadow:0 8px 16px rgba(230,130,171,.18);
  }

  .section-title{
    margin:32px 4px 14px;
    font-size:1.6rem;
    letter-spacing:-.04em;
  }

  .bar{
    position:relative;
    height:11px;
    background:rgba(235,229,236,.9);
    border-radius:99px;
    overflow:hidden;
    margin:10px 0 18px;
    border:1px solid rgba(180,155,176,.22);
  }

  .fill{
    height:100%;
    width:0;
    background:linear-gradient(90deg, var(--rose), #ec8fb2, var(--lav-deep));
    border-radius:inherit;
    transition:width .28s ease;
  }

  .schedule{display:grid;gap:16px}

  .card{
    background:rgba(255,255,255,.88);
    border-radius:22px;
    padding:14px 14px;
    box-shadow:0 10px 22px rgba(120,72,100,.08);
    border:1px solid rgba(255,255,255,.9);
    display:grid;
    grid-template-columns:88px 1fr;
    gap:12px;
    transition:transform .2s ease, box-shadow .2s ease;
  }

  .card:hover{transform:translateY(-2px)}

  .time{
    color:var(--rose);
    font-weight:900;
    font-size:1.07rem;
    padding-top:4px;
    letter-spacing:.04em;
  }

  .card h3{margin:0 0 7px;font-size:1.18rem; letter-spacing:-.03em}
  .card p{margin:0 0 10px;color:var(--muted);line-height:1.5}

  label.check{
    display:flex;
    align-items:center;
    gap:9px;
    margin:8px 0;
    cursor:pointer;
    color:var(--ink);
    font-weight:600;
  }

  input[type="checkbox"]{
    accent-color:var(--rose);
    width:18px;
    height:18px;
    transform:scale(1.02);
  }

  .grid{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:16px;
    margin-top:20px;
  }

  .box{
    background:linear-gradient(160deg, rgba(255,255,255,.86), rgba(252,245,255,.82));
    padding:22px 20px;
    border-radius:var(--radius);
    box-shadow:var(--shadow);
    border:1px solid rgba(255,255,255,.9);
  }

  .box h3{margin:0 0 12px; font-size:1.15rem}
  ul{padding-left:20px;line-height:1.8;margin:0}
  .playlist-list li{margin-bottom:6px}

  .note{
    margin-top:24px;
    background:linear-gradient(135deg, #fff9d8, #fff2c4);
    padding:18px 20px;
    border-radius:20px;
    line-height:1.5;
    border:1px solid rgba(201,167,88,.18);
  }

  .custom-box{
    margin-top:20px;
    background:rgba(255,255,255,.88);
    border-radius:22px;
    box-shadow:0 10px 20px rgba(120,72,100,.08);
    padding:16px 14px;
    border:1px solid rgba(255,255,255,.9);
  }

  .custom-box h3{margin-top:0}

  .task-list{
    display:grid;
    gap:10px;
    margin:14px 0;
  }

  .task-item{display:flex; align-items:center; justify-content:space-between; gap:10px; background:#fdf8ff; border-radius:14px; padding:10px 12px; border:1px solid rgba(196,178,214,.28)}

  .task-item label{display:flex; align-items:center; gap:10px; flex:1; margin:0; font-weight:600}

  .task-item button{padding:8px 10px; font-size:.8rem; border-radius:10px; background:#f1eafc; color:#4e3c5d; box-shadow:none}

  .mini-form{display:flex; gap:10px; margin-top:12px}

  .mini-form input,
  textarea{
    width:100%;
    border:1px solid rgba(149,117,165,.18);
    background:#fff;
    border-radius:14px;
    padding:12px 14px;
    font:inherit;
    color:var(--ink);
  }

  textarea{min-height:110px; resize:vertical}

  .save-row{display:flex; justify-content:space-between; align-items:center; gap:12px; margin-top:12px}

  .fortune-text{margin:12px 0; color:var(--muted); line-height:1.6; font-weight:600}

  .footer{
    text-align:center;
    color:var(--muted);
    padding:30px 10px 0;
    font-size:.9rem;
  }

  .bottom-nav{
    position:sticky;
    bottom:0;
    display:grid;
    grid-template-columns:repeat(4, 1fr);
    gap:8px;
    padding:10px 12px 14px;
    background:rgba(255,255,255,.78);
    backdrop-filter:blur(10px);
    border-top:1px solid rgba(170,136,176,.14);
  }

  .nav-item{
    display:flex;
    flex-direction:column;
    align-items:center;
    gap:4px;
    border-radius:16px;
    padding:10px 8px;
    background:transparent;
    color:#6a5274;
    box-shadow:none;
    font-size:.7rem;
    font-weight:800;
  }

  .nav-item.active{
    background:linear-gradient(135deg, rgba(247,183,207,.26), rgba(221,212,245,.35));
    color:#4a3255;
  }

  @media(max-width:820px){
    .hero{grid-template-columns:1fr}
    .grid{grid-template-columns:1fr}
  }

  @media(max-width:700px){
    .card{grid-template-columns:1fr;gap:6px}
    .toolbar{align-items:flex-start}
    .mini-form{flex-direction:column}
    .stat-row{grid-template-columns:1fr}
  }

  @media(max-width:460px){
    body{padding:0}
    .app-shell{width:100%; border-radius:0; min-height:100vh; border:none; box-shadow:none}
  }
</style>
</head>
<body>
  <div class="app-shell">
    <div class="app-topbar">
      <div class="left"><span class="dot"></span> Sleepover</div>
      <div class="right">Saturday</div>
    </div>

    <header>
      <div class="sparkle">✨ 🎀 ✨</div>
      <h1>Bestie Sleepover</h1>
      <div class="royal-badge">👑 Princess Party Club</div>
      <div class="subtitle">The official Saturday sleepover headquarters</div>

      <div class="stat-row">
        <div class="stat-card">
          <span class="label">Royal mood</span>
          <strong id="moodLabel">Main character vibes</strong>
        </div>
        <div class="stat-card">
          <span class="label">Magic countdown</span>
          <strong id="countdown">--</strong>
        </div>
        <div class="stat-card">
          <span class="label">Sparkle score</span>
          <strong id="fortScore">0/10</strong>
        </div>
      </div>
    </header>

    <main class="wrap">
  <section class="hero">
    <div>
      <span class="eyebrow">Saturday plan + fairy-tale vibes</span>
      <h2>Glow-up, cookies, fort building, and a full-on enchanted night.</h2>
      <p>Makeovers first. Hamilton on repeat. Bracelets, smoothie station, late-night movie mode, and a pillow fight that is 100% palace-approved.</p>
      <div class="pill-row">
        <span class="pill">💄 Glow-up</span>
        <span class="pill">🍪 Cookies</span>
        <span class="pill">🧵 Bracelets</span>
        <span class="pill">🔥 S'mores</span>
        <span class="pill">🌙 Fairytale fort</span>
      </div>
    </div>

    <div class="hero-side">
      <div class="mini-card">
        <span class="tiny-label">Tonight's vibe</span>
        <div class="playlist-name">Hamilton + dreamy pop + dramatic karaoke energy</div>
      </div>
      <div class="mini-card">
        <span class="tiny-label">Quote of the night</span>
        <div id="quoteBox">“The best sleepovers are the ones where the fun starts before the clock is even ready.”</div>
        <div style="margin-top:12px; text-align:right">
          <button class="secondary" id="quoteBtn" type="button">New quote</button>
        </div>
      </div>
    </div>
  </section>

  <div class="toolbar">
    <div class="mood-picker" aria-label="Mood picker">
      <button class="mood-btn active" type="button" data-mood="main character">Main character</button>
      <button class="mood-btn" type="button" data-mood="cozy chaos">Cozy chaos</button>
      <button class="mood-btn" type="button" data-mood="sparkly glam">Sparkly glam</button>
      <button class="mood-btn" type="button" data-mood="chaotic fun">Chaotic fun</button>
    </div>
    <button type="button" onclick="window.print()">Print planner</button>
  </div>

  <h2 class="section-title">🌷 The plan</h2>
  <div class="bar"><div class="fill" id="progress"></div></div>

  <div class="schedule">
    <article class="card">
      <div class="time">4:00 PM</div>
      <div>
        <h3>🎀 The girls have arrived</h3>
        <p>Get settled, grab drinks, put on comfy clothes, and start Hamilton in the background.</p>
        <label class="check"><input type="checkbox"> Bags + belongings sorted</label>
        <label class="check"><input type="checkbox"> Comfy clothes on</label>
        <label class="check"><input type="checkbox"> Hamilton started</label>
      </div>
    </article>

    <article class="card">
      <div class="time">4:15 PM</div>
      <div>
        <h3>💄 Glow-up lab</h3>
        <p>The makeover comes first, just like requested. Hamilton keeps playing while you get ready.</p>
        <label class="check"><input type="checkbox"> Skincare</label>
        <label class="check"><input type="checkbox"> Makeup</label>
        <label class="check"><input type="checkbox"> Do each other's hair</label>
        <label class="check"><input type="checkbox"> Paint nails</label>
        <label class="check"><input type="checkbox"> Take before/after pics</label>
      </div>
    </article>

    <article class="card">
      <div class="time">5:30 PM</div>
      <div>
        <h3>👗 Runway time</h3>
        <p>Use your own clothes and turn the bedroom into a tiny fashion show.</p>
        <label class="check"><input type="checkbox"> Choose outfits</label>
        <label class="check"><input type="checkbox"> Fashion show</label>
        <label class="check"><input type="checkbox"> Take pictures</label>
      </div>
    </article>

    <article class="card">
      <div class="time">6:00 PM</div>
      <div>
        <h3>🍪 Cookie mission</h3>
        <p>Make chocolate-chip cookies from scratch. Hamilton continues while the cookies bake.</p>
        <label class="check"><input type="checkbox"> Gather ingredients</label>
        <label class="check"><input type="checkbox"> Make dough</label>
        <label class="check"><input type="checkbox"> Bake</label>
        <label class="check"><input type="checkbox"> Taste-test</label>
      </div>
    </article>

    <article class="card">
      <div class="time">6:45 PM</div>
      <div>
        <h3>🧵 Bracelet boutique</h3>
        <p>Bring out the bracelet supplies and make friendship bracelets while Hamilton plays.</p>
        <label class="check"><input type="checkbox"> Supplies out</label>
        <label class="check"><input type="checkbox"> Make one for each other</label>
        <label class="check"><input type="checkbox"> Make a matching bracelet</label>
      </div>
    </article>

    <article class="card">
      <div class="time">7:30 PM</div>
      <div>
        <h3>🥤 Smoothie bar</h3>
        <p>Make smoothies, taste-test them, and give them unnecessarily fancy names.</p>
        <label class="check"><input type="checkbox"> Pick flavors</label>
        <label class="check"><input type="checkbox"> Make smoothies</label>
        <label class="check"><input type="checkbox"> Clean up</label>
      </div>
    </article>

    <article class="card">
      <div class="time">8:00 PM</div>
      <div>
        <h3>🏕️ Fort construction</h3>
        <p>Build the trampoline fort. This becomes headquarters for the rest of the night.</p>
        <label class="check"><input type="checkbox"> Blankets</label>
        <label class="check"><input type="checkbox"> Pillows</label>
        <label class="check"><input type="checkbox"> Stuffies</label>
        <label class="check"><input type="checkbox"> Snacks + drinks</label>
        <label class="check"><input type="checkbox"> Fort officially open</label>
      </div>
    </article>

    <article class="card">
      <div class="time">8:45 PM</div>
      <div>
        <h3>🔥 S'more o'clock</h3>
        <p>Head outside for s'mores over the fire pit. Keep the snack situation elevated and safe.</p>
        <label class="check"><input type="checkbox"> Marshmallows</label>
        <label class="check"><input type="checkbox"> Graham crackers</label>
        <label class="check"><input type="checkbox"> Chocolate</label>
        <label class="check"><input type="checkbox"> Fire pit ready</label>
      </div>
    </article>

    <article class="card">
      <div class="time">9:30 PM</div>
      <div>
        <h3>🎤 Karaoke break</h3>
        <p>TV karaoke. No song list required. Pick whatever sounds fun in the moment.</p>
        <label class="check"><input type="checkbox"> Pick a song</label>
        <label class="check"><input type="checkbox"> Duet</label>
        <label class="check"><input type="checkbox"> Dramatic performance</label>
      </div>
    </article>

    <article class="card">
      <div class="time">10:15 PM</div>
      <div>
        <h3>🌙 Fort mode</h3>
        <p>Pajamas, blankets, snacks, bracelets, and whatever Hamilton is still doing.</p>
        <label class="check"><input type="checkbox"> Pajamas</label>
        <label class="check"><input type="checkbox"> Fort reset</label>
        <label class="check"><input type="checkbox"> Cozy snacks ready</label>
      </div>
    </article>

    <article class="card">
      <div class="time">11:00 PM</div>
      <div>
        <h3>🌸 Tangled time</h3>
        <p>Full movie mode. Get cozy in the fort and try very hard not to fall asleep.</p>
        <label class="check"><input type="checkbox"> Movie ready</label>
        <label class="check"><input type="checkbox"> Blankets acquired</label>
        <label class="check"><input type="checkbox"> Cookies secured</label>
      </div>
    </article>

    <article class="card">
      <div class="time">12:30 AM</div>
      <div>
        <h3>🥊 Pillow fight: round one</h3>
        <p>The official anti-sleep protocol. Clear breakable things first, then pillow chaos.</p>
        <label class="check"><input type="checkbox"> Safe space cleared</label>
        <label class="check"><input type="checkbox"> Pillow battle</label>
        <label class="check"><input type="checkbox"> Water break after</label>
      </div>
    </article>

    <article class="card">
      <div class="time">1:00 AM+</div>
      <div>
        <h3>✨ The “we're not tired” era</h3>
        <p>Flexible mode. Pick whatever sounds fun until sleep finally wins.</p>
        <label class="check"><input type="checkbox"> More bracelets</label>
        <label class="check"><input type="checkbox"> Karaoke round two</label>
        <label class="check"><input type="checkbox"> Fort hangout</label>
        <label class="check"><input type="checkbox"> Late-night talking</label>
        <label class="check"><input type="checkbox"> Finish Hamilton if needed</label>
      </div>
    </article>
  </div>

  <div class="grid">
    <section class="box">
      <h3>🎒 Bring</h3>
      <ul>
        <li>Pajamas</li>
        <li>Next-day clothes</li>
        <li>Toothbrush + toothpaste</li>
        <li>Hairbrush + accessories</li>
        <li>Makeup + skincare</li>
        <li>Nail polish</li>
        <li>Phone + charger</li>
        <li>Friendship-bracelet supplies</li>
      </ul>
    </section>

    <section class="box">
      <h3>🎧 Playlist picks</h3>
      <ul class="playlist-list">
        <li>Hamilton soundtrack</li>
        <li>Disney girl-power pop</li>
        <li>Cozy y2k hits</li>
        <li>Late-night karaoke bangers</li>
        <li>Soft instrumentals for fort vibes</li>
      </ul>
    </section>
  </div>

  <div class="grid">
    <section class="box">
      <h3>🍪 Food station</h3>
      <ul>
        <li>Chocolate-chip cookie ingredients</li>
        <li>Smoothie ingredients</li>
        <li>Marshmallows</li>
        <li>Graham crackers</li>
        <li>Chocolate</li>
        <li>Drinks + water</li>
        <li>Extra snacks</li>
      </ul>
    </section>

    <section class="box">
      <h3>✨ Sleepover mission</h3>
      <p class="fortune-text" id="fortuneText">Tonight's main objective: make the memory as dramatic and fun as possible.</p>
      <button class="secondary" type="button" id="fortuneBtn">Reveal tonight's fortune</button>
    </section>
  </div>

  <div class="custom-box">
    <h3>📝 Mini must-do list</h3>
    <div id="customTasks" class="task-list"></div>
    <div class="mini-form">
      <input id="taskInput" type="text" maxlength="80" placeholder="Add a tiny sleepover mission..." aria-label="Custom task">
      <button type="button" id="addTaskBtn">Add task</button>
    </div>
  </div>

  <div class="custom-box" style="margin-top:20px;">
    <h3>💌 Memory notes</h3>
    <textarea id="noteInput" aria-label="Sleepover note">Tonight is going to be chaotic in the best way. We are making memories, laughing too hard, and not taking any of it seriously.</textarea>
    <div class="save-row">
      <div style="color:var(--muted); font-size:.85rem">Saved locally on this device</div>
      <button type="button" id="saveNoteBtn">Save note</button>
    </div>
  </div>

  <div class="note">
    <strong>⭐ Planner note:</strong> The times are a first draft, not a sleepover prison schedule. If cookies take longer, the fashion show takes over the universe, or Hamilton needs another chunk, just shift the next thing down.
  </div>

  <div class="footer">Made for one extremely important Saturday night ✨</div>
    </main>

    <nav class="bottom-nav" aria-label="Main navigation">
      <button class="nav-item active" type="button">🏠<span>Home</span></button>
      <button class="nav-item" type="button">📝<span>Plan</span></button>
      <button class="nav-item" type="button">🎧<span>Music</span></button>
      <button class="nav-item" type="button">✨<span>Vibes</span></button>
    </nav>
  </div>

<script>
  const storage = {
    checkboxes: 'bestie-sleepover-checks',
    customTasks: 'bestie-sleepover-custom-tasks',
    notes: 'bestie-sleepover-notes',
    mood: 'bestie-sleepover-mood',
    quote: 'bestie-sleepover-quote-index'
  };

  const quoteBank = [
    '“The best sleepovers are the ones where the fun starts before the clock is even ready.”',
    '“A perfect sleepover is 40% chaos, 60% glitter, and 100% memories.”',
    '“If there is laughter, snacks, and a fort, the night is already winning.”',
    '“Besties who stay up too late together make the best stories.”',
    '“This is not a schedule. This is a vibe with a timeline.”'
  ];

  const fortunes = [
    'Tonight’s main objective: make the memory as dramatic and fun as possible.',
    'Your bestie energy is so strong that the entire night will feel like a movie scene.',
    'The fort is officially the most important structure in the universe tonight.',
    'A ridiculous amount of laughter is on the way, and it is completely valid.',
    'Your sleepover glow-up is about to become the main character moment.'
  ];

  function getCheckboxes() {
    return Array.from(document.querySelectorAll('input[type="checkbox"]'));
  }

  function updateProgress() {
    const checks = getCheckboxes();
    const done = checks.filter((box) => box.checked).length;
    const progressBar = document.getElementById('progress');
    const percent = (done / checks.length) * 100;
    progressBar.style.width = percent + '%';

    const fortScore = document.getElementById('fortScore');
    fortScore.textContent = Math.min(10, Math.max(0, Math.round(percent / 10))) + '/10';
  }

  function saveCheckboxes() {
    const checks = getCheckboxes();
    localStorage.setItem(storage.checkboxes, JSON.stringify(checks.map((box) => box.checked)));
  }

  function loadCheckboxes() {
    const checks = getCheckboxes();
    const saved = JSON.parse(localStorage.getItem(storage.checkboxes) || '[]');
    checks.forEach((box, index) => {
      box.checked = !!saved[index];
      box.addEventListener('change', () => {
        saveCheckboxes();
        updateProgress();
      });
    });
    updateProgress();
  }

  function renderCustomTasks() {
    const taskList = document.getElementById('customTasks');
    const tasks = JSON.parse(localStorage.getItem(storage.customTasks) || '[]');
    taskList.innerHTML = '';

    tasks.forEach((task) => {
      const row = document.createElement('div');
      row.className = 'task-item';
      row.innerHTML = `
        <label>
          <input type="checkbox" ${task.checked ? 'checked' : ''}>
          <span>${task.text}</span>
        </label>
        <button type="button" data-remove="${task.id}">Remove</button>
      `;
      const checkbox = row.querySelector('input');
      checkbox.addEventListener('change', () => {
        const current = JSON.parse(localStorage.getItem(storage.customTasks) || '[]');
        const updated = current.map((item) => item.id === task.id ? { ...item, checked: checkbox.checked } : item);
        localStorage.setItem(storage.customTasks, JSON.stringify(updated));
        updateProgress();
      });

      const removeBtn = row.querySelector('button');
      removeBtn.addEventListener('click', () => {
        const current = JSON.parse(localStorage.getItem(storage.customTasks) || '[]');
        const updated = current.filter((item) => item.id !== task.id);
        localStorage.setItem(storage.customTasks, JSON.stringify(updated));
        renderCustomTasks();
        updateProgress();
      });

      taskList.appendChild(row);
    });

    const checks = getCheckboxes();
    if (checks.length) {
      updateProgress();
    }
  }

  function addCustomTask() {
    const input = document.getElementById('taskInput');
    const text = input.value.trim();
    if (!text) return;

    const tasks = JSON.parse(localStorage.getItem(storage.customTasks) || '[]');
    tasks.push({ id: Date.now() + Math.random(), text, checked: false });
    localStorage.setItem(storage.customTasks, JSON.stringify(tasks));
    input.value = '';
    renderCustomTasks();
  }

  function setMood(mood) {
    const moodLabel = document.getElementById('moodLabel');
    const moodButtons = document.querySelectorAll('.mood-btn');
    moodLabel.textContent = mood;
    moodButtons.forEach((button) => {
      button.classList.toggle('active', button.dataset.mood === mood);
    });
    localStorage.setItem(storage.mood, mood);
  }

  function hydrateMood() {
    const savedMood = localStorage.getItem(storage.mood) || 'main character';
    setMood(savedMood);
  }

  function updateQuote() {
    const quoteBox = document.getElementById('quoteBox');
    const savedIndex = Number(localStorage.getItem(storage.quote) || 0);
    let nextIndex = savedIndex;
    do {
      nextIndex = Math.floor(Math.random() * quoteBank.length);
    } while (nextIndex === savedIndex && quoteBank.length > 1);
    localStorage.setItem(storage.quote, String(nextIndex));
    quoteBox.textContent = quoteBank[nextIndex];
  }

  function updateFortune() {
    const text = fortunes[Math.floor(Math.random() * fortunes.length)];
    const fortuneText = document.getElementById('fortuneText');
    fortuneText.textContent = text;
  }

  function updateCountdown() {
    const countdown = document.getElementById('countdown');
    const now = new Date();
    const saturday = new Date();
    saturday.setDate(now.getDate() + ((6 - now.getDay() + 7) % 7 || 7));
    saturday.setHours(16, 0, 0, 0);

    if (saturday < now) {
      saturday.setDate(saturday.getDate() + 7);
    }

    let diff = saturday - now;
    const days = Math.floor(diff / (1000 * 60 * 60 * 24));
    diff -= days * (1000 * 60 * 60 * 24);
    const hours = Math.floor(diff / (1000 * 60 * 60));
    diff -= hours * (1000 * 60 * 60);
    const minutes = Math.floor(diff / (1000 * 60));
    countdown.textContent = `${days}d ${hours}h ${minutes}m`;
  }

  function loadNote() {
    const noteInput = document.getElementById('noteInput');
    noteInput.value = localStorage.getItem(storage.notes) || noteInput.value;
  }

  document.getElementById('quoteBtn').addEventListener('click', updateQuote);
  document.getElementById('fortuneBtn').addEventListener('click', updateFortune);
  document.getElementById('addTaskBtn').addEventListener('click', addCustomTask);
  document.getElementById('taskInput').addEventListener('keydown', (event) => {
    if (event.key === 'Enter') addCustomTask();
  });
  document.getElementById('saveNoteBtn').addEventListener('click', () => {
    localStorage.setItem(storage.notes, document.getElementById('noteInput').value);
  });

  document.querySelectorAll('.mood-btn').forEach((button) => {
    button.addEventListener('click', () => setMood(button.dataset.mood));
  });

  loadCheckboxes();
  renderCustomTasks();
  hydrateMood();
  updateQuote();
  updateFortune();
  updateCountdown();
  loadNote();
  setInterval(updateCountdown, 60000);
</script>
</body>
</html>
