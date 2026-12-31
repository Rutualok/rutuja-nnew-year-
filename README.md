
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Rutuja ❤️ | Happy New Year 2027</title>

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cormorant+Garamond:wght@400;500;600&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 background:#10080d;
 color:#fff;
 font-family:'Poppins',sans-serif;
 overflow-x:hidden;
}
:root{
 --gold:#eacb87;
 --pink:#ff829f;
 --wine:#581b32;
}
#intro{
 position:fixed;inset:0;z-index:1000;
 background:radial-gradient(circle,#401526,#10080d 70%);
 display:flex;align-items:center;justify-content:center;
 flex-direction:column;text-align:center;
 transition:1.5s;
}
.intro-title{
 font-family:'Great Vibes',cursive;
 color:var(--gold);font-size:clamp(55px,12vw,110px);
 animation:glow 2s infinite alternate;
}
.intro-sub{letter-spacing:5px;font-size:10px;margin:15px;color:#e8c9cf}
.enter{
 margin-top:35px;padding:15px 35px;
 background:transparent;border:1px solid var(--gold);
 color:var(--gold);border-radius:30px;letter-spacing:2px;
 cursor:pointer;transition:.4s;
}
.enter:hover{background:var(--gold);color:#210d15;box-shadow:0 0 25px #eacb87}
@keyframes glow{to{text-shadow:0 0 30px #ff8ba7,0 0 60px #eacb87}}
#main{display:none}
section{
 min-height:100vh;padding:90px 22px;
 display:flex;flex-direction:column;
 justify-content:center;align-items:center;
 text-align:center;position:relative;
}
.hero{
 background:linear-gradient(#160a12aa,#160a12cc),
 url('images/cover.jpg') center/cover;
}
.small{color:var(--gold);letter-spacing:5px;font-size:11px}
.hero h1{
 font-family:'Great Vibes',cursive;
 font-size:clamp(65px,13vw,130px);
 color:#f4d5a0;margin:20px 0;
 text-shadow:0 0 30px #a33b57;
}
.hero p{max-width:500px;color:#eadce0;line-height:2;font-size:13px}
.scroll{margin-top:65px;color:#eacb87;font-size:11px;letter-spacing:3px;animation:bob 2s infinite}
@keyframes bob{50%{transform:translateY(10px)}}

/* ENVELOPE */
.envelope-section{background:linear-gradient(160deg,#180b12,#3a1428)}
.section-title{
 font-family:'Great Vibes',cursive;
 color:var(--gold);font-size:clamp(40px,8vw,65px);
 margin:20px 0;
}
.envelope{
 position:relative;width:min(320px,85vw);height:200px;
 margin:50px auto;cursor:pointer;
 background:#8a304a;border-radius:5px;
 box-shadow:0 20px 60px #0008;
 perspective:800px;
}
.env-front{
 position:absolute;inset:0;
 background:#9e3b57;
 clip-path:polygon(0 0,50% 60%,100% 0,100% 100%,0 100%);
 z-index:3;
}
.env-flap{
 position:absolute;inset:0;
 background:#bd5570;
 clip-path:polygon(0 0,100% 0,50% 65%);
 transform-origin:top;
 transition:transform 1s;z-index:4;
}
.seal{
 position:absolute;top:43%;left:50%;
 transform:translate(-50%,-50%);
 width:55px;height:55px;border-radius:50%;
 background:#e8c47b;color:#70213b;
 display:grid;place-items:center;font-size:25px;
 z-index:5;
}
.envelope.open .env-flap{transform:rotateX(180deg);z-index:1}
.env-text{margin-top:15px;color:#eacb87;font-size:12px;letter-spacing:2px}

/* LETTER */
.letter{
 display:none;background:#f4e6d3;color:#4b2430;
 width:min(520px,92vw);padding:35px 25px;
 border-radius:4px;
 box-shadow:0 20px 70px #0009;
 font-family:'Cormorant Garamond',serif;
 text-align:left;line-height:1.9;
 animation:appear 1.2s;
}
.letter h2{font-family:'Great Vibes',cursive;font-size:43px;color:#9e3655;text-align:center;margin-bottom:15px}
.letter p{font-size:19px;margin:12px 0}
.letter .sign{font-family:'Great Vibes',cursive;font-size:35px;text-align:right;color:#a33958}
@keyframes appear{from{opacity:0;transform:translateY(30px)}to{opacity:1;transform:translateY(0)}}

/* MEMORIES */
.memories{background:#130a10}
.gallery{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:14px;width:min(600px,100%);margin-top:35px;
}
.photo{
 height:220px;overflow:hidden;border:1px solid #8a5262;
 border-radius:5px;position:relative;
}
.photo img{width:100%;height:100%;object-fit:cover;transition:.7s}
.photo:hover img{transform:scale(1.1)}
.photo span{
 position:absolute;bottom:0;left:0;width:100%;
 padding:10px;background:#0009;color:#f5d8ad;
 font-size:11px;
}

/* REASONS */
.reasons{background:linear-gradient(#230e19,#10080d)}
.reason{
 width:min(440px,90vw);padding:20px;margin:10px;
 background:#ffffff08;border:1px solid #a45c70;
 border-radius:8px;color:#f1d5dc;
 cursor:pointer;transition:.4s;
}
.reason:hover{background:#6d2944}
.reason .answer{display:none;margin-top:12px;color:var(--gold);line-height:1.8}
.reason.active .answer{display:block;animation:appear .6s}

/* FINAL */
.final{
 background:radial-gradient(circle at center,#592037,#10080d 70%);
}
.final h1{
 font-family:'Great Vibes',cursive;
 font-size:clamp(65px,14vw,125px);
 color:#f0ce92;
 text-shadow:0 0 30px #d75d83;
}
.final p{max-width:480px;line-height:2;color:#f4dfe4;margin:20px}
.final button{
 border:1px solid var(--gold);padding:14px 27px;
 background:transparent;color:var(--gold);
 border-radius:30px;margin-top:20px;cursor:pointer;
}
.heart{position:fixed;pointer-events:none;z-index:50;animation:float 5s linear forwards}
@keyframes float{to{transform:translateY(-110vh) rotate(360deg);opacity:0}}
.spark{position:fixed;pointer-events:none;z-index:90;animation:boom 1.3s ease-out forwards}
@keyframes boom{to{transform:translate(var(--x),var(--y)) scale(.1);opacity:0}}
footer{padding:30px;text-align:center;color:#9b7783;font-size:10px;letter-spacing:2px;background:#10080d}
@media(max-width:500px){
 .gallery{gap:8px}
 .photo{height:170px}
 section{padding:75px 18px}
}
</style>
</head>

<body>

<div id="intro">
 <div class="intro-sub">A LITTLE WORLD MADE JUST FOR YOU</div>
 <div class="intro-title">Rutuja ❤️</div>
 <p style="color:#dfbfc9;font-size:12px">Before the year begins, there's something for you...</p>
 <button class="enter" onclick="enter()">OPEN YOUR SURPRISE ✨</button>
</div>

<div id="main">

<section class="hero">
 <div class="small">31 DECEMBER • ONE LAST NIGHT OF 2026</div>
 <h1>My Rutuja</h1>
 <p>Some people make ordinary days feel magical.
 And then there's you... the reason behind so many of my smiles. ❤️</p>
 <div class="scroll">SCROLL TO FEEL THE LOVE ↓</div>
</section>

<section class="envelope-section">
 <div class="small">A SECRET MESSAGE FOR YOU</div>
 <h2 class="section-title">Something from my heart...</h2>
 <p style="font-size:12px;color:#e6bbc9">There's a letter waiting just for you.</p>

 <div class="envelope" id="env" onclick="openLetter()">
  <div class="env-flap"></div>
  <div class="env-front"></div>
  <div class="seal">♥</div>
 </div>
 <div class="env-text" id="hint">TAP THE ENVELOPE TO OPEN 💌</div>

 <div class="letter" id="letter">
  <h2>My Dearest Rutuja...</h2>
  <p>Dear Rutuja, ❤️</p>
  <p>
   2026 मधले कितीतरी दिवस आले आणि गेले,
   पण त्या प्रत्येक दिवसात तुझं असणं माझ्यासाठी
   काहीतरी वेगळंच होतं.
  </p>
  <p>
   कधी तुझं हसणं, कधी तुझं रागावणं,
   कधी तुझ्याशी केलेल्या छोट्या छोट्या गप्पा...
   या सगळ्या गोष्टी माझ्या मनाच्या खूप जवळ आहेत.
  </p>
  <p>
   I don't need a perfect year.
   I just want more beautiful moments,
   more silly conversations, more laughter
   and more memories with you.
  </p>
  <p>
   नवीन वर्षात तुझ्या चेहऱ्यावरचं हसू कधीच कमी होऊ नये.
   तुझी प्रत्येक इच्छा पूर्ण व्हावी आणि तुझ्या प्रत्येक
   स्वप्नाला सुंदर दिशा मिळावी.
  </p>
  <p>
   Thank you for being such a beautiful part
   of my world. You're not just someone I love,
   you're someone who makes my world feel different.
  </p>
  <p>Happy New Year, my favourite person! 🥹❤️</p>
  <div class="sign">Forever yours,<br>Alok ❤️</div>
 </div>
</section>

<section class="memories">
 <div class="small">LITTLE PIECES OF FOREVER</div>
 <h2 class="section-title">Our Beautiful Memories</h2>
 <p style="color:#c9aab5;font-size:12px">Every picture has a story. Every story has you.</p>

 <div class="gallery">
  <div class="photo"><img src="images/photo1.jpeg"><span>Our special moment ❤️</span></div>
  <div class="photo"><img src="images/photo2.jpeg"><span>That beautiful smile 🥹</span></div>
  <div class="photo"><img src="images/photo3.jpeg"><span>Just us 💗</span></div>
  <div class="photo"><img src="images/photo4.jpeg"><span>A memory to keep forever ✨</span></div>
 </div>
</section>

<section class="reasons">
 <div class="small">A FEW LITTLE CONFESSIONS</div>
 <h2 class="section-title">Why You're Special</h2>
 <p style="color:#d4b4c0;font-size:12px;margin-bottom:25px">Tap each one, my girl... 💌</p>

 <div class="reason" onclick="toggle(this)">
  01. Your Smile 🌷
  <div class="answer">Because one genuine smile from you can make my entire day better.</div>
 </div>
 <div class="reason" onclick="toggle(this)">
  02. Your Little Things 🥹
  <div class="answer">Your छोटी छोटी गोष्टी, तुझं बोलणं आणि तुझे expressions... सगळंच special आहे.</div>
 </div>
 <div class="reason" onclick="toggle(this)">
  03. Your Presence ❤️
  <div class="answer">Even an ordinary moment feels beautiful when you're a part of it.</div>
 </div>
 <div class="reason" onclick="toggle(this)">
  04. Simply YOU ✨
  <div class="answer">No big reason. No explanation. I just love the person you are.</div>
 </div>
</section>

<section class="final">
 <div class="small">A NEW YEAR • A BEAUTIFUL NEW CHAPTER</div>
 <h1>Happy New Year</h1>
 <h2 style="font-family:'Great Vibes';font-size:55px;color:#ffb4c5">Rutuja ❤️</h2>
 <p>
  365 new chances to smile.<br>
  12 new chapters to write.<br>
  Countless beautiful moments to make.<br><br>
  And my favourite wish of all...
  May we keep finding happiness in each other.
 </p>
 <button onclick="celebrate()">ONE LAST SURPRISE 🎆</button>
 <p id="last" style="font-family:'Great Vibes';font-size:35px;color:#f3ce94"></p>
</section>

<footer>
 MADE WITH LOVE, JUST FOR RUTUJA ❤️<br><br>
 — ALOK • 2027 —
</footer>
</div>

<script>
function enter(){
 document.getElementById('intro').style.opacity='0';
 setTimeout(()=>{
  document.getElementById('intro').style.display='none';
  document.getElementById('main').style.display='block';
  window.scrollTo(0,0);
  hearts();
 },1300);
}

function openLetter(){
 const env=document.getElementById('env');
 env.classList.add('open');
 document.getElementById('hint').innerText='A LETTER FROM MY HEART ❤️';
 setTimeout(()=>{
  document.getElementById('letter').style.display='block';
 },700);
}

function toggle(el){el.classList.toggle('active')}

function hearts(){
 setInterval(()=>{
  let h=document.createElement('div');
  h.className='heart';
  h.innerHTML=['❤️','💗','✨','🌹','💕'][Math.floor(Math.random()*5)];
  h.style.left=Math.random()*100+'vw';
  h.style.top='100vh';
  h.style.fontSize=(15+Math.random()*20)+'px';
  document.body.appendChild(h);
  setTimeout(()=>h.remove(),5000);
 },850);
}

function celebrate(){
 const emojis=['✨','💖','❤️','🌹','💕','🎆'];
 for(let i=0;i<100;i++){
  let s=document.createElement('div');
  s.className='spark';
  s.innerHTML=emojis[Math.floor(Math.random()*emojis.length)];
  s.style.left='50%';s.style.top='50%';
  s.style.setProperty('--x',(Math.random()-.5)*window.innerWidth*1.5+'px');
  s.style.setProperty('--y',(Math.random()-.5)*window.innerHeight*1.5+'px');
  document.body.appendChild(s);
  setTimeout(()=>s.remove(),1500);
 }
 document.getElementById('last').innerHTML=
 'You make my world beautiful, Rutuja... ❤️';
}
</script>
</body>
</html>
