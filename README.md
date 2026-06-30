# Mi10-ta.github.io
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Welcher Kreativtyp bist du?</title>
<style>
  :root{
    --bg:#F5F4FA;
    --surface:#FFFFFF;
    --text:#1A1A2E;
    --muted:#6B7280;
    --accent:#4338CA;
    --accent-soft:#E7E4FB;
    --line:#E4E2F1;
    --radius:18px;
    --shadow:0 12px 30px -10px rgba(35,29,82,.18);
    --type-color:#4338CA;
  }

  *{box-sizing:border-box;}

  body{
    margin:0;
    min-height:100vh;
    background:var(--bg);
    color:var(--text);
    font-family:"Helvetica Neue",Arial,sans-serif;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:24px;
  }

  [hidden]{display:none !important;}

  .app{
    width:100%;
    max-width:640px;
  }

  /* ---------- Progress ---------- */
  .progress-wrap{
    display:flex;
    align-items:center;
    gap:14px;
    margin-bottom:28px;
  }
  .progress-track{
    position:relative;
    flex:1;
    height:6px;
    background:var(--line);
    border-radius:99px;
    overflow:visible;
  }
  .progress-fill{
    height:100%;
    width:0%;
    background:var(--accent);
    border-radius:99px;
    transition:width .45s cubic-bezier(.4,0,.2,1);
  }
  .progress-paw{
    position:absolute;
    top:50%;
    left:0%;
    transform:translate(-50%,-50%);
    font-size:18px;
    transition:left .45s cubic-bezier(.4,0,.2,1);
    filter:drop-shadow(0 2px 3px rgba(0,0,0,.18));
  }
  .progress-label{
    font-size:13px;
    color:var(--muted);
    white-space:nowrap;
    font-weight:600;
    letter-spacing:.02em;
  }

  /* ---------- Stage / Screens ---------- */
  .stage{position:relative;}

  .screen{
    background:var(--surface);
    border-radius:var(--radius);
    box-shadow:var(--shadow);
    padding:44px 40px;
  }

  @keyframes enterAnim{
    from{opacity:0; transform:translateY(14px);}
    to{opacity:1; transform:translateY(0);}
  }
  .screen.enter{animation:enterAnim .45s cubic-bezier(.4,0,.2,1);}

  /* ---------- Start screen ---------- */
  .screen-start{
    text-align:center;
  }
  .start-badge{
    font-size:44px;
    line-height:1;
    margin-bottom:18px;
  }
  .start-title{
    font-family:Georgia,"Iowan Old Style","Palatino Linotype",serif;
    font-size:clamp(28px,5vw,38px);
    line-height:1.15;
    margin:0 0 14px;
    letter-spacing:-.01em;
  }
  .start-text{
    color:var(--muted);
    font-size:16px;
    line-height:1.6;
    max-width:420px;
    margin:0 auto 30px;
  }
  .meta{
    margin-top:18px;
    font-size:13px;
    color:var(--muted);
    letter-spacing:.02em;
  }

  /* ---------- Question screen ---------- */
  .question-eyebrow{
    font-size:13px;
    font-weight:700;
    color:var(--accent);
    letter-spacing:.06em;
    text-transform:uppercase;
    margin:0 0 10px;
  }
  .question-text{
    font-family:Georgia,"Iowan Old Style","Palatino Linotype",serif;
    font-size:clamp(22px,4vw,28px);
    line-height:1.3;
    margin:0 0 26px;
    letter-spacing:-.01em;
  }

  .options{
    display:flex;
    flex-direction:column;
    gap:10px;
    margin-bottom:30px;
  }
  .option{
    display:flex;
    align-items:center;
    gap:14px;
    width:100%;
    text-align:left;
    background:var(--surface);
    border:1.5px solid var(--line);
    border-radius:12px;
    padding:14px 16px;
    font-size:15.5px;
    color:var(--text);
    cursor:pointer;
    font-family:inherit;
    transition:border-color .18s ease, background .18s ease, transform .12s ease;
  }
  .option:hover{
    border-color:var(--accent);
    background:var(--accent-soft);
  }
  .option:active{transform:scale(.99);}
  .option:focus-visible{
    outline:2px solid var(--accent);
    outline-offset:2px;
  }
  .option-letter{
    flex:0 0 auto;
    width:28px;
    height:28px;
    border-radius:50%;
    border:1.5px solid var(--line);
    display:flex;
    align-items:center;
    justify-content:center;
    font-size:12.5px;
    font-weight:700;
    color:var(--muted);
    transition:background .18s ease, color .18s ease, border-color .18s ease;
  }
  .option.selected{
    border-color:var(--accent);
    background:var(--accent-soft);
  }
  .option.selected .option-letter{
    background:var(--accent);
    border-color:var(--accent);
    color:#fff;
  }

  .nav-buttons{
    display:flex;
    justify-content:space-between;
    align-items:center;
    gap:12px;
  }

  /* ---------- Buttons ---------- */
  .btn{
    border:none;
    border-radius:10px;
    font-size:15px;
    font-weight:700;
    padding:13px 22px;
    cursor:pointer;
    font-family:inherit;
    transition:opacity .15s ease, transform .12s ease, background .15s ease;
  }
  .btn:active{transform:scale(.98);}
  .btn:focus-visible{outline:2px solid var(--accent); outline-offset:2px;}
  .btn-primary{
    background:var(--accent);
    color:#fff;
  }
  .btn-primary:disabled{
    background:var(--line);
    color:var(--muted);
    cursor:not-allowed;
  }
  .btn-primary:not(:disabled):hover{opacity:.9;}
  .btn-ghost{
    background:transparent;
    color:var(--muted);
    padding:13px 8px;
  }
  .btn-ghost:hover{color:var(--text);}
  .btn-ghost:disabled{opacity:.35; cursor:not-allowed;}

  /* ---------- Result screen ---------- */
  .screen-result{
    text-align:center;
    border-top:5px solid var(--type-color);
  }
  .result-emoji{
    font-size:54px;
    line-height:1;
    margin-bottom:16px;
  }
  .result-title{
    font-family:Georgia,"Iowan Old Style","Palatino Linotype",serif;
    font-size:clamp(26px,5vw,32px);
    margin:0 0 14px;
    color:var(--type-color);
  }
  .result-desc{
    color:var(--text);
    font-size:16px;
    line-height:1.65;
    max-width:440px;
    margin:0 auto 30px;
  }

  @media (max-width:480px){
    .screen{padding:32px 22px;}
    .nav-buttons .btn-primary{padding:13px 18px;}
  }

  @media (prefers-reduced-motion: reduce){
    .screen.enter{animation:none;}
    .progress-fill, .progress-paw, .option, .btn{transition:none;}
  }
</style>
</head>
<body>

<div class="app">

  <header class="progress-wrap" id="progressWrap" hidden>
    <div class="progress-track">
      <div class="progress-fill" id="progressFill"></div>
      <span class="progress-paw" id="progressPaw">🐾</span>
    </div>
    <span class="progress-label" id="progressLabel">Frage 1 / 6</span>
  </header>

  <main class="stage">

    <section class="screen screen-start enter" id="screenStart">
      <div class="start-badge">🐾</div>
      <h1 class="start-title">Welcher Kreativtyp bist du?</h1>
      <p class="start-text">Sechs kurze Fragen, ein ehrliches Ergebnis. Finde heraus, welches der sechs Kreativtiere am besten zu deiner Arbeitsweise passt.</p>
      <button class="btn btn-primary" id="btnStart">Test starten →</button>
      <p class="meta">6 Fragen · ca. 2 Minuten</p>
    </section>

    <section class="screen screen-question" id="screenQuestion" hidden>
      <p class="question-eyebrow" id="questionEyebrow">Frage 1</p>
      <h2 class="question-text" id="questionText"></h2>
      <div class="options" id="optionsList"></div>
      <div class="nav-buttons">
        <button class="btn btn-ghost" id="btnBack">← Zurück</button>
        <button class="btn btn-primary" id="btnNext" disabled>Weiter →</button>
      </div>
    </section>

    <section class="screen screen-result" id="screenResult" hidden>
      <div class="result-emoji" id="resultEmoji"></div>
      <h2 class="result-title" id="resultTitle"></h2>
      <p class="result-desc" id="resultDesc"></p>
      <button class="btn btn-ghost" id="btnRestart">↺ Test wiederholen</button>
    </section>

  </main>
</div>

<script>
(function(){

  const questions = [
    {
      text:"Ein neues Projekt startet. Was machst du zuerst?",
      options:[
        ["Ich überlege, wie man es technisch am cleversten umsetzen kann.","fuchs"],
        ["Ich sammle Inspirationen und denke über das Design nach.","panda"],
        ["Mir fallen sofort zehn verrückte Ideen ein.","affe"],
        ["Ich bespreche die Idee mit anderen.","delfin"],
        ["Ich denke über das langfristige Potenzial nach.","adler"],
        ["Ich erstelle einen Plan und lege los.","biber"]
      ]
    },
    {
      text:"Im Team bist du meistens...",
      options:[
        ["der Problemlöser.","fuchs"],
        ["der Gestalter.","panda"],
        ["die Ideenmaschine.","affe"],
        ["der Vermittler.","delfin"],
        ["der Visionär.","adler"],
        ["der Organisator.","biber"]
      ]
    },
    {
      text:"Was macht dir am meisten Spaß?",
      options:[
        ["Programmieren","fuchs"],
        ["Designen","panda"],
        ["Brainstorming","affe"],
        ["Präsentieren","delfin"],
        ["Strategie","adler"],
        ["Umsetzen","biber"]
      ]
    },
    {
      text:"Dein Schreibtisch ist...",
      options:[
        ["voller Technik.","fuchs"],
        ["ästhetisch.","panda"],
        ["kreatives Chaos.","affe"],
        ["Treffpunkt für alle.","delfin"],
        ["voller Zukunftsideen.","adler"],
        ["gut organisiert.","biber"]
      ]
    },
    {
      text:"Wenn etwas schiefgeht...",
      options:[
        ["suche ich den Bug.","fuchs"],
        ["verbessere ich das Erlebnis.","panda"],
        ["probiere ich etwas Neues.","affe"],
        ["rede ich mit dem Team.","delfin"],
        ["denke ich langfristig.","adler"],
        ["erstelle ich einen Plan.","biber"]
      ]
    },
    {
      text:"Welche Aussage passt am besten zu dir?",
      options:[
        ["Es gibt eine smarte Lösung.","fuchs"],
        ["Das könnte schöner sein.","panda"],
        ["Was wäre wenn...?","affe"],
        ["Lasst uns reden.","delfin"],
        ["Denkt größer!","adler"],
        ["Wer macht was?","biber"]
      ]
    }
  ];

  const TYPES = {
    fuchs:  {emoji:"🦊", title:"IT-Fuchs",                color:"#F97316", desc:"Probleme sind für dich ungelöste Rätsel. Während andere noch diskutieren, hast du schon einen Workaround gebaut."},
    panda:  {emoji:"🐼", title:"Design-Panda",             color:"#0D9488", desc:"Du erkennst sofort, wenn etwas schöner sein könnte. Ästhetik ist deine Superkraft."},
    affe:   {emoji:"🐒", title:"Ideen-Affe",               color:"#D97706", desc:"Dein Kopf produziert Ideen schneller, als du sie aufschreiben kannst."},
    delfin: {emoji:"🐬", title:"Kommunikations-Delfin",    color:"#2563EB", desc:"Du bringst Menschen und Ideen zusammen und machst selbst trockene Themen spannend."},
    adler:  {emoji:"🦅", title:"Visionär-Adler",           color:"#7C3AED", desc:"Du denkst groß und weit voraus und erkennst Chancen früh."},
    biber:  {emoji:"🦫", title:"Projekt-Biber",            color:"#B45309", desc:"Während andere brainstormen, setzt du die Ideen bereits um."}
  };

  const TOTAL = questions.length;
  let current = 0;
  let answers = new Array(TOTAL).fill(null);

  const screenStart    = document.getElementById("screenStart");
  const screenQuestion = document.getElementById("screenQuestion");
  const screenResult   = document.getElementById("screenResult");
  const progressWrap   = document.getElementById("progressWrap");
  const progressFill   = document.getElementById("progressFill");
  const progressPaw    = document.getElementById("progressPaw");
  const progressLabel  = document.getElementById("progressLabel");
  const questionEyebrow= document.getElementById("questionEyebrow");
  const questionText   = document.getElementById("questionText");
  const optionsList    = document.getElementById("optionsList");
  const btnStart       = document.getElementById("btnStart");
  const btnBack        = document.getElementById("btnBack");
  const btnNext        = document.getElementById("btnNext");
  const btnRestart     = document.getElementById("btnRestart");
  const resultEmoji    = document.getElementById("resultEmoji");
  const resultTitle    = document.getElementById("resultTitle");
  const resultDesc     = document.getElementById("resultDesc");

  function playEnter(el){
    el.classList.remove("enter");
    void el.offsetWidth;
    el.classList.add("enter");
  }

  function updateProgress(){
    const pct = (current / TOTAL) * 100;
    progressFill.style.width = pct + "%";
    progressPaw.style.left = pct + "%";
    progressLabel.textContent = "Frage " + (current+1) + " / " + TOTAL;
  }

  function renderQuestion(){
    const q = questions[current];
    questionEyebrow.textContent = "Frage " + (current+1);
    questionText.textContent = q.text;
    optionsList.innerHTML = "";

    q.options.forEach((opt, idx)=>{
      const letter = String.fromCharCode(65+idx);
      const btn = document.createElement("button");
      btn.type = "button";
      btn.className = "option" + (answers[current] === opt[1] ? " selected" : "");
      btn.innerHTML = '<span class="option-letter">'+letter+'</span><span class="option-text"></span>';
      btn.querySelector(".option-text").textContent = opt[0];
      btn.addEventListener("click", ()=> selectOption(opt[1], btn));
      optionsList.appendChild(btn);
    });

    btnBack.disabled = current === 0;
    btnNext.textContent = current === TOTAL-1 ? "Auswerten ✓" : "Weiter →";
    btnNext.disabled = answers[current] === null;

    updateProgress();
    playEnter(screenQuestion);
  }

  function selectOption(type, btnEl){
    answers[current] = type;
    optionsList.querySelectorAll(".option").forEach(b=>b.classList.remove("selected"));
    btnEl.classList.add("selected");
    btnNext.disabled = false;
  }

  function goNext(){
    if(answers[current] === null) return;
    if(current === TOTAL-1){
      finish();
    } else {
      current++;
      renderQuestion();
    }
  }

  function goBack(){
    if(current === 0) return;
    current--;
    renderQuestion();
  }

  function finish(){
    const scores = {fuchs:0,panda:0,affe:0,delfin:0,adler:0,biber:0};
    answers.forEach(a=>{ if(a) scores[a]++; });
    const best = Object.keys(scores).reduce((a,b)=> scores[a] >= scores[b] ? a : b);
    const t = TYPES[best];

    screenQuestion.setAttribute("hidden","");
    progressWrap.setAttribute("hidden","");

    resultEmoji.textContent = t.emoji;
    resultTitle.textContent = t.title;
    resultDesc.textContent = t.desc;
    screenResult.style.setProperty("--type-color", t.color);

    screenResult.removeAttribute("hidden");
    playEnter(screenResult);
  }

  function restart(){
    answers = new Array(TOTAL).fill(null);
    current = 0;
    screenResult.setAttribute("hidden","");
    screenStart.removeAttribute("hidden");
    playEnter(screenStart);
  }

  btnStart.addEventListener("click", ()=>{
    screenStart.setAttribute("hidden","");
    screenQuestion.removeAttribute("hidden");
    progressWrap.removeAttribute("hidden");
    renderQuestion();
  });

  btnNext.addEventListener("click", goNext);
  btnBack.addEventListener("click", goBack);
  btnRestart.addEventListener("click", restart);

})();
</script>

</body>
</html>
