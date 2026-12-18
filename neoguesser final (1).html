<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Guess the Map | Philippine Geography Game</title>
<style>
:root{
  --s50:#f4f7f0;--s100:#e6eedd;--s200:#d3e0c6;--s300:#b9cfa8;--s400:#9db98b;--s500:#7f9f6f;--s700:#4e6847;--s900:#2e3f2b;
  --cream:#fbf9f2;--blush:#f3d5cc;--blush-d:#9a5a4c;--butter:#f6e7b0;--butter-d:#7a6420;--sky:#d3e6e8;--sky-d:#3f6c72;
  --ink:#2f3e2c;--muted:#6b7d66;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;font-family:"Trebuchet MS",Arial,sans-serif;color:var(--ink);background:var(--cream);line-height:1.6}
header{position:sticky;top:0;z-index:10;display:flex;justify-content:space-between;align-items:center;gap:16px;padding:14px 7%;background:rgba(251,249,242,.92);backdrop-filter:blur(8px);border-bottom:1px solid var(--s200)}
.brand{font-weight:900;letter-spacing:1px;color:var(--s700);display:flex;align-items:center;gap:8px}
.brand i{width:14px;height:14px;border-radius:50% 50% 50% 0;background:var(--s500);transform:rotate(-45deg);display:inline-block}
nav{display:flex;gap:22px;flex-wrap:wrap}
nav a{text-decoration:none;color:var(--ink);font-size:.9rem;font-weight:700;padding-bottom:2px;border-bottom:2px solid transparent}
nav a:hover{border-color:var(--s400)}
.hero{display:grid;grid-template-columns:1.05fr .95fr;gap:34px;align-items:center;padding:64px 7% 56px;background:radial-gradient(circle at 85% 20%,var(--butter) 0,transparent 32%),radial-gradient(circle at 10% 90%,var(--blush) 0,transparent 30%),linear-gradient(135deg,var(--s200),var(--s100) 60%,var(--sky))}
.eyebrow{display:inline-block;padding:6px 13px;border-radius:30px;background:rgba(255,255,255,.7);color:var(--s700);font-size:.76rem;font-weight:800;letter-spacing:1.2px}
h1{margin:16px 0 12px;font-size:clamp(2.4rem,6vw,4.4rem);line-height:1.02;color:var(--s900)}
h1 span{color:var(--s500);position:relative;white-space:nowrap}
h1 span::after{content:"";position:absolute;left:0;right:0;bottom:2px;height:10px;background:var(--butter);z-index:-1;border-radius:6px}
.hero p{max-width:560px;color:#4a5c46;font-size:1.06rem}
.btn{display:inline-block;border:0;border-radius:30px;padding:13px 24px;margin:10px 8px 0 0;font:800 .95rem "Trebuchet MS",Arial,sans-serif;text-decoration:none;cursor:pointer;transition:transform .2s,box-shadow .2s}
.btn:hover{transform:translateY(-2px)}
.btn:focus-visible,.answer:focus-visible{outline:3px solid var(--sky-d);outline-offset:2px}
.btn-main{background:var(--s700);color:#fff;box-shadow:0 7px 16px rgba(78,104,71,.28)}
.btn-soft{background:#fff;color:var(--s700)}
.btn-ghost{background:var(--butter);color:var(--butter-d)}
.btn:disabled{opacity:.45;cursor:default;transform:none}
.stats{display:flex;gap:22px;margin-top:24px;flex-wrap:wrap}
.stats b{display:block;font-size:1.6rem;color:var(--s700);line-height:1}
.stats small{color:var(--muted);font-weight:700}
.map-art{background:rgba(255,255,255,.6);border-radius:30px;padding:14px;box-shadow:0 14px 34px rgba(46,63,43,.1)}
.map-art svg{width:100%;height:auto;display:block}
.float{animation:float 5s ease-in-out infinite}
.float.d2{animation-delay:-1.6s}.float.d3{animation-delay:-3.2s}
@keyframes float{50%{transform:translateY(-7px)}}
.wave{animation:drift 9s linear infinite}
@keyframes drift{to{transform:translateX(-40px)}}
section{padding:62px 7%}
.sh{text-align:center;max-width:680px;margin:0 auto 30px}
.sh h2{font-size:clamp(1.7rem,4vw,2.4rem);margin:0 0 8px;color:var(--s900)}
.sh p{margin:0;color:var(--muted)}
.cards{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.card{background:#fff;border-radius:22px;padding:26px;border:1px solid var(--s200);box-shadow:0 8px 22px rgba(46,63,43,.05)}
.card:nth-child(1){border-top:6px solid var(--s400)}
.card:nth-child(2){border-top:6px solid var(--butter)}
.card:nth-child(3){border-top:6px solid var(--blush)}
.card .num{font-size:1.7rem;font-weight:900;color:var(--s500)}
.card h3{margin:6px 0 4px}.card p{margin:0;color:var(--muted)}
#play{background:var(--s100)}
.panel{max-width:780px;margin:auto;background:#fff;border-radius:28px;padding:30px;box-shadow:0 14px 34px rgba(46,63,43,.1)}
.top{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap;margin-bottom:12px}
.pill{padding:6px 12px;border-radius:20px;font-size:.8rem;font-weight:800;background:var(--s200);color:var(--s700)}
.pill.cat{background:var(--butter);color:var(--butter-d)}
.pill.streak{background:var(--blush);color:var(--blush-d)}
.bar{height:10px;background:var(--s100);border-radius:10px;overflow:hidden}
.bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--s400),var(--s500));border-radius:10px;transition:width .4s}
.clue{margin:18px 0;padding:24px;border-radius:20px;background:var(--s50);border:2px dashed var(--s300)}
.clue small{color:var(--s700);font-weight:900;letter-spacing:1.2px}
.clue h3{margin:8px 0 0;font-size:1.22rem}
.answers{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.answer{border:2px solid var(--s200);background:#fff;border-radius:14px;padding:14px;text-align:left;color:var(--ink);font:700 .98rem "Trebuchet MS",Arial,sans-serif;cursor:pointer;transition:all .15s}
.answer:hover:not(:disabled){border-color:var(--s500);background:var(--s50);transform:translateY(-1px)}
.answer:disabled{cursor:default}
.answer.correct{border-color:var(--s500);background:var(--s200)}
.answer.wrong{border-color:#d49a8c;background:#fbe9e4;animation:shake .35s}
.answer.gone{opacity:.25;text-decoration:line-through}
@keyframes shake{25%{transform:translateX(-5px)}75%{transform:translateX(5px)}}
#feedback{min-height:52px;margin:14px 0 0;font-weight:700}
.actions{display:flex;gap:10px;align-items:center;flex-wrap:wrap}
.center{text-align:center;padding:10px 0}
.center h3{font-size:1.7rem;margin:10px 0 6px;color:var(--s900)}
.center p{color:var(--muted);max-width:520px;margin:0 auto 10px}
.badge{display:inline-flex;width:92px;height:92px;border-radius:50%;align-items:center;justify-content:center;font-size:2.6rem;background:var(--s200);border:6px solid var(--s300)}
.hidden{display:none!important}
.about{display:grid;grid-template-columns:1fr 1fr;gap:30px;align-items:center}
.about h2{color:var(--s900)}
.box{background:var(--s200);border-radius:24px;padding:28px}
.box h3{margin-top:0;color:var(--s700)}.box p{margin-bottom:0;color:#46583f}
footer{text-align:center;padding:28px 7%;background:var(--s900);color:#fff;font-size:.9rem}
footer span{color:var(--butter)}
@media(max-width:800px){header{flex-direction:column}.hero,.about,.cards{grid-template-columns:1fr}.hero{padding-top:46px}}
@media(max-width:520px){nav{justify-content:center;gap:13px}nav a{font-size:.82rem}.answers{grid-template-columns:1fr}.panel{padding:18px}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<header>
  <div class="brand"><i></i>GUESS THE MAP</div>
  <nav>
    <a href="#home">Home</a><a href="#how">How to Play</a><a href="#play">Play</a><a href="#about">About</a>
  </nav>
</header>

<main>
<section class="hero" id="home">
  <div>
    <span class="eyebrow">PHILIPPINE GEOGRAPHY GAME</span>
    <h1>How well do you know the <span>Philippines?</span></h1>
    <p>Read the clue, make your guess, and uncover fun facts about the cities, provinces, and landmarks that make our archipelago unforgettable.</p>
    <a class="btn btn-main" href="#play">Start Guessing</a>
    <a class="btn btn-soft" href="#how">How to Play</a>
    <div class="stats">
      <div><b>20</b><small>Clues in the bank</small></div>
      <div><b>10</b><small>Per round</small></div>
      <div><b>5</b><small>Explorer ranks</small></div>
    </div>
  </div>
  <div class="map-art">
    <svg viewBox="0 0 440 400" role="img" aria-label="Stylized map of the Philippine islands: Luzon, Visayas and Mindanao with location pins">
      <rect width="440" height="400" rx="22" fill="#e3eef0"/>
      <g class="wave" fill="none" stroke="#c4dadd" stroke-width="3" stroke-linecap="round">
        <path d="M-40 60q20-14 40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0"/>
        <path d="M-40 360q20-14 40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0"/>
        <path d="M-40 215q20-14 40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0t40 0" opacity=".6"/>
      </g>
      <path d="M170 36c22-8 44 6 48 30 3 20-8 34-4 52 5 20 26 24 20 46-5 17-24 14-38 8-18-8-22-26-30-40-10-18-30-26-22-52 4-18 14-38 26-44z" fill="#9db98b"/>
      <path d="M150 128c10-6 24 0 22 12s-14 16-24 10-8-17 2-22z" fill="#b9cfa8"/>
      <path d="M96 150c14-4 24 6 18 18s-22 14-26 4 2-19 8-22z" fill="#b9cfa8"/>
      <path d="M232 176c14-10 38-6 42 10 3 14-14 20-26 18s-26-14-16-28z" fill="#b9cfa8"/>
      <path d="M268 168c12-4 26 4 22 16s-18 12-24 4 0-16 2-20z" fill="#9db98b"/>
      <path d="M200 206c16-6 30 4 26 18s-20 16-32 10-8-24 6-28z" fill="#9db98b"/>
      <path d="M60 232c10-18 34-6 44 8s18 34 8 52-20 4-34-6-28-38-18-54z" fill="#b9cfa8"/>
      <path d="M276 244c28-24 72-10 92 14 14 18 8 42-12 52-18 8-30-6-44-4-22 4-40 36-62 28-26-10-18-48 4-62 8-6 14-20 22-28z" fill="#7f9f6f"/>
      <path d="M368 292c14-4 24 8 14 20s-24 6-24-6 4-12 10-14z" fill="#b9cfa8"/>
      <g class="float"><path d="M196 78a11 11 0 1 1 .01 0l-.01 0 0 0c0 0-12-6-12-12" fill="#f3d5cc" stroke="#9a5a4c" stroke-width="2.5"/><circle cx="196" cy="68" r="4" fill="#9a5a4c"/></g>
      <g class="float d2"><circle cx="248" cy="184" r="8" fill="#f6e7b0" stroke="#7a6420" stroke-width="2.5"/><circle cx="248" cy="184" r="2.5" fill="#7a6420"/></g>
      <g class="float d3"><circle cx="318" cy="268" r="8" fill="#d3e6e8" stroke="#3f6c72" stroke-width="2.5"/><circle cx="318" cy="268" r="2.5" fill="#3f6c72"/></g>
      <text x="168" y="30" font-size="12" font-weight="800" fill="#4e6847" font-family="Trebuchet MS">LUZON</text>
      <text x="226" y="250" font-size="12" font-weight="800" fill="#4e6847" font-family="Trebuchet MS">VISAYAS</text>
      <text x="302" y="352" font-size="12" font-weight="800" fill="#fff" font-family="Trebuchet MS">MINDANAO</text>
      <text x="40" y="326" font-size="11" font-weight="800" fill="#4e6847" font-family="Trebuchet MS">PALAWAN</text>
    </svg>
  </div>
</section>

<section id="how">
  <div class="sh"><h2>Discover the Philippines, One Clue at a Time</h2><p>A simple and fun way to learn about places around the country.</p></div>
  <div class="cards">
    <article class="card"><div class="num">01</div><h3>Read the Clue</h3><p>Every round gives you a hint about a Philippine city, province, or landmark.</p></article>
    <article class="card"><div class="num">02</div><h3>Pick Your Answer</h3><p>Choose from four options. Stuck? Use the one-time 50/50 lifeline to remove two wrong answers.</p></article>
    <article class="card"><div class="num">03</div><h3>Learn and Rank Up</h3><p>Get a fun fact after each guess, build a streak, and earn a rank from Tourist to Master Cartographer.</p></article>
  </div>
</section>

<section id="play">
  <div class="sh"><h2>Try the Geography Challenge!</h2><p>Each round shuffles 10 clues from a bank of 20, so every game feels fresh.</p></div>
  <div class="panel">
    <div id="startView" class="center">
      <div class="badge" aria-hidden="true">🧭</div>
      <h3>Ready to explore?</h3>
      <p>Ten clues. Four choices each. One lifeline. See how high you can climb the explorer ranks.</p>
      <p id="bestLine"></p>
      <button class="btn btn-main" id="startBtn">Start Round</button>
    </div>

    <div id="gameView" class="hidden">
      <div class="top">
        <span class="pill" id="count">QUESTION 1 OF 10</span>
        <span class="pill cat" id="cat">Province</span>
        <span class="pill streak" id="streak">Streak: 0</span>
        <span class="pill" id="score">Score: 0</span>
      </div>
      <div class="bar" aria-hidden="true"><i id="progress"></i></div>
      <div class="clue"><small>YOUR CLUE</small><h3 id="clue"></h3></div>
      <div class="answers" id="answers"></div>
      <p id="feedback" aria-live="polite"></p>
      <div class="actions">
        <button class="btn btn-ghost" id="lifeline">50/50 Lifeline</button>
        <button class="btn btn-main hidden" id="nextBtn">Next Question</button>
      </div>
    </div>

    <div id="endView" class="center hidden">
      <div class="badge" id="rankIcon" aria-hidden="true">🏆</div>
      <h3 id="rankTitle"></h3>
      <p id="endScore"></p>
      <p id="endMsg"></p>
      <button class="btn btn-main" id="againBtn">Play Again</button>
    </div>
  </div>
</section>

<section id="about">
  <div class="about">
    <div>
      <span class="eyebrow">ABOUT THE PROJECT</span>
      <h2>Learning Geography Can Be Fun</h2>
      <p>GUESS THE MAP is an educational website that helps people become more familiar with the cities, provinces, and landmarks of the Philippines. Through clues and short quizzes, it makes geography easier to explore and remember.</p>
    </div>
    <div class="box">
      <h3>My Advocacy</h3>
      <p>To promote geographical awareness and appreciation of the Philippines by making learning interactive, accessible, and enjoyable for students and other curious learners.</p>
    </div>
  </div>
</section>
</main>

<footer>
  <strong>GUESS THE MAP</strong> <span>•</span> Learn, Explore, Discover the Philippines.
  <br>An educational geography advocacy project.
</footer>

<script>
// [category, clue, answer, three wrong choices, fun fact]
const BANK = [
 ["Province","I am a province in the Bicol Region, famous for a nearly perfect cone-shaped volcano. What province am I?","Albay",["Sorsogon","Camarines Sur","Catanduanes"],"Mayon Volcano, known for its near-perfect cone, rises in Albay."],
 ["City","I am called the Queen City of the South and I celebrate the colorful Sinulog Festival. What city am I?","Cebu City",["Davao City","Iloilo City","Bacolod City"],"Cebu City hosts the Sinulog every January in honor of the Santo Niño."],
 ["Province","Thousands of grass-covered limestone mounds turn brown in the dry season in my province. What province am I?","Bohol",["Leyte","Siquijor","Negros Oriental"],"The Chocolate Hills of Bohol number more than a thousand. Bohol is also home to the tiny tarsier."],
 ["Province","My province is home to a famous underground river that is one of the New7Wonders of Nature. What province am I?","Palawan",["Mindoro Occidental","Romblon","Masbate"],"The Puerto Princesa Subterranean River flows straight into the sea through a cave in Palawan."],
 ["Province","Ancient terraces carved into mountainsides by hand earned my province a UNESCO World Heritage listing. What province am I?","Ifugao",["Benguet","Kalinga","Mountain Province"],"The Banaue Rice Terraces in Ifugao are often called the Eighth Wonder of the World."],
 ["City","I host the Kadayawan Festival, and Mount Apo and the Philippine Eagle are close to my home. What city am I?","Davao City",["Cagayan de Oro","General Santos","Zamboanga City"],"Davao City is one of the largest cities in the world by land area."],
 ["City","I am the capital of the Philippines and home to the walled city of Intramuros. What city am I?","Manila",["Quezon City","Makati","Pasig"],"Manila sits on Manila Bay, and Intramuros was the heart of the Spanish colonial city."],
 ["Province","A volcano sits on an island inside a lake in my province, which is south of Metro Manila. What province am I?","Batangas",["Cavite","Laguna","Quezon"],"Taal Volcano sits inside Taal Lake and is among the world's smallest active volcanoes."],
 ["Province","The Ati-Atihan Festival, with its tribal costumes and sooty faces, is celebrated in Kalibo in my province. What province am I?","Aklan",["Capiz","Antique","Iloilo"],"Aklan is also the gateway to Boracay Island."],
 ["City","I am the City of Smiles, and my MassKara Festival is famous for its bright smiling masks. What city am I?","Bacolod City",["Dumaguete City","Roxas City","Tacloban City"],"Bacolod is the capital of Negros Occidental, the sugar-producing heart of the Philippines."],
 ["Island","Which is the largest island in the Philippines by land area?","Luzon",["Mindanao","Samar","Palawan"],"Luzon is home to Metro Manila and is the country's most populous island."],
 ["Landmark","What is the highest mountain in the Philippines, at about 2,954 meters?","Mount Apo",["Mount Pulag","Mount Mayon","Mount Kanlaon"],"Mount Apo stands in Mindanao and is the home of the Philippine Eagle's habitat."],
 ["Province","My island is the surfing capital of the Philippines, with famous waves at Cloud 9. What province am I part of?","Surigao del Norte",["Siargao Sur","Leyte","Camiguin"],"Siargao Island belongs to Surigao del Norte and its waves draw surfers from all over the world."],
 ["City","I am a UNESCO World Heritage city with cobblestone streets and Spanish-era mansions. What province am I in?","Ilocos Sur",["Ilocos Norte","La Union","Pangasinan"],"Vigan is one of the best-preserved Spanish colonial towns in Asia."],
 ["Province","Over a hundred small islands dot the waters of Lingayen Gulf in my province. What province am I?","Pangasinan",["Zambales","Bataan","Tarlac"],"The Hundred Islands National Park is in Alaminos City, Pangasinan, and actually has 124 islands at low tide."],
 ["City","I am known as Asia's Latin City, and colorful vinta sails glide past Fort Pilar. What city am I?","Zamboanga City",["Cotabato City","Iligan City","Butuan City"],"Zamboanga's Chavacano language is a Spanish-based creole spoken nowhere else in Asia as widely."],
 ["City","I am the Summer Capital of the Philippines, a cool pine-covered city in the mountains. What city am I?","Baguio",["Tagaytay","Sagada","Vigan"],"Baguio sits in the Cordillera at around 1,500 meters above sea level."],
 ["Quick Fact","About how many islands make up the Philippine archipelago?","7,641",["7,107","6,500","8,200"],"The Philippines officially counts 7,641 islands, up from the old figure of 7,107."],
 ["Province","A wide curtain-style waterfall nicknamed the Niagara Falls of the Philippines is in my province. What province am I?","Surigao del Sur",["Agusan del Norte","Davao Oriental","Bukidnon"],"Tinuy-an Falls in Surigao del Sur is a multi-tiered waterfall about 95 meters wide."],
 ["Region","Which island group in the Philippines includes Cebu, Bohol, Leyte, and Negros?","Visayas",["Luzon","Mindanao","Palawan"],"The Visayas sits in the middle of the country, between Luzon and Mindanao."]
];
const ROUND = 10;
const $ = id => document.getElementById(id);
const RANKS = [
  [10,"🏆","Master Cartographer"],[8,"🗺️","Pathfinder"],[6,"🧭","Navigator"],[4,"🥾","Explorer"],[0,"🎒","Tourist"]
];
let round=[], idx=0, score=0, streak=0, answered=false, lifeUsed=false, best=0;

function shuffle(a){for(let i=a.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a}
function loadBest(){try{best=parseInt(localStorage.getItem("gtm-best")||"0",10)||0}catch(e){best=0}}
function saveBest(){try{localStorage.setItem("gtm-best",String(best))}catch(e){}}
function showBest(){$("bestLine").textContent = best ? "Your best score: " + best + " / " + ROUND : ""}
function view(name){["startView","gameView","endView"].forEach(v=>$(v).classList.toggle("hidden",v!==name))}

function startRound(){
  round = shuffle(BANK.slice()).slice(0,ROUND);
  idx=0; score=0; streak=0; lifeUsed=false;
  $("lifeline").disabled=false;
  view("gameView");
  showQuestion();
}

function showQuestion(){
  answered=false;
  const q=round[idx];
  $("count").textContent="QUESTION "+(idx+1)+" OF "+ROUND;
  $("cat").textContent=q[0];
  $("score").textContent="Score: "+score;
  $("streak").textContent="Streak: "+streak;
  $("progress").style.width=(idx/ROUND*100)+"%";
  $("clue").textContent=q[1];
  $("feedback").textContent="";
  $("nextBtn").classList.add("hidden");
  $("lifeline").classList.remove("hidden");
  $("lifeline").disabled=lifeUsed;
  const box=$("answers"); box.innerHTML="";
  shuffle([q[2],...q[3]]).forEach((c,i)=>{
    const b=document.createElement("button");
    b.className="answer"; b.dataset.answer=c;
    b.textContent=String.fromCharCode(65+i)+". "+c;
    b.addEventListener("click",()=>check(b,c));
    box.appendChild(b);
  });
}

function check(btn,choice){
  if(answered) return;
  answered=true;
  const q=round[idx], fb=$("feedback");
  document.querySelectorAll(".answer").forEach(b=>{
    b.disabled=true;
    if(b.dataset.answer===q[2]) b.classList.add("correct");
  });
  if(choice===q[2]){
    score++; streak++;
    fb.textContent="That's right! "+q[4]+(streak>=3?"  🔥 "+streak+" in a row!":"");
    fb.style.color="#3d6b3a";
  }else{
    streak=0;
    btn.classList.add("wrong");
    fb.textContent="Not quite! The answer is "+q[2]+". "+q[4];
    fb.style.color="#9a5a4c";
  }
  $("score").textContent="Score: "+score;
  $("streak").textContent="Streak: "+streak;
  $("lifeline").classList.add("hidden");
  $("nextBtn").textContent = idx===ROUND-1 ? "See Result" : "Next Question";
  $("nextBtn").classList.remove("hidden");
  $("nextBtn").focus();
}

$("lifeline").addEventListener("click",()=>{
  if(answered||lifeUsed) return;
  lifeUsed=true; $("lifeline").disabled=true;
  const q=round[idx];
  const wrong=shuffle([...document.querySelectorAll(".answer")].filter(b=>b.dataset.answer!==q[2])).slice(0,2);
  wrong.forEach(b=>{b.disabled=true;b.classList.add("gone")});
});

$("nextBtn").addEventListener("click",()=>{
  if(idx<ROUND-1){idx++;showQuestion()}else finish();
});

function finish(){
  $("progress").style.width="100%";
  if(score>best){best=score;saveBest()}
  const r=RANKS.find(x=>score>=x[0]);
  $("rankIcon").textContent=r[1];
  $("rankTitle").textContent=r[2];
  $("endScore").textContent="You scored "+score+" out of "+ROUND+"!";
  $("endMsg").textContent = score===ROUND ? "Perfect! You know your Philippine geography inside out."
    : score>=6 ? "Great run! A few more rounds and you will master the map."
    : "Nice try! Every round teaches you something new about the Philippines.";
  showBest();
  view("endView");
}

$("startBtn").addEventListener("click",startRound);
$("againBtn").addEventListener("click",startRound);
loadBest(); showBest();
</script>
</body>
</html>
