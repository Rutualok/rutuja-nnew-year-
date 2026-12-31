
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#10090c">
<title>Rutuja — A Letter Across Time</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600;700&family=DM+Sans:wght@300;400;500&family=Italiana&display=swap" rel="stylesheet">

<style>
:root{
 --black:#10090c;
 --wine:#32121e;
 --burgundy:#571e32;
 --gold:#c7a779;
 --cream:#eee4d9;
 --muted:#a99ba0;
}
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 background:var(--black);
 color:var(--cream);
 font-family:'DM Sans',sans-serif;
 font-weight:300;
 overflow-x:hidden;
}
::selection{background:#87445c;color:white}
button{font:inherit}
a{color:inherit;text-decoration:none}

.loader{
 position:fixed;inset:0;z-index:1000;
 display:flex;align-items:center;justify-content:center;
 flex-direction:column;
 background:#10090c;
 transition:opacity 1.2s,visibility 1.2s;
}
.loader.hide{opacity:0;visibility:hidden}
.loader-line{
 width:35px;height:1px;background:var(--gold);
 margin:25px 0;
 animation:line 2s infinite alternate;
}
@keyframes line{to{width:130px}}
.loader h1{
 font-family:'Italiana',serif;
 font-size:clamp(50px,10vw,85px);
 font-weight:400;letter-spacing:5px;
}
.loader p{
 font-size:9px;letter-spacing:5px;
 color:var(--gold);margin-top:15px;
}
.enter{
 margin-top:40px;
 border:1px solid #a88767;
 background:transparent;
 color:var(--cream);
 padding:16px 35px;
 font-size:9px;letter-spacing:3px;
 cursor:pointer;transition:.4s;
}
.enter:hover{background:var(--gold);color:#10090c}

nav{
 position:absolute;top:0;left:0;width:100%;
 padding:28px 7%;
 display:flex;justify-content:space-between;
 align-items:center;z-index:5;
 font-size:9px;letter-spacing:3px;
}
nav .brand{color:var(--gold)}
nav .year{color:#b4a3a5}

.hero{
 min-height:100svh;
 display:flex;align-items:center;justify-content:center;
 position:relative;text-align:center;
 background:
 linear-gradient(180deg,#10090c66,#10090caa 75%,#10090c),
 url('images/cover.jpg') center/cover;
}
.hero-content{padding:100px 20px 60px}
.eyebrow{
 font-size:9px;letter-spacing:5px;
 color:var(--gold);text-transform:uppercase;
}
.hero h1{
 font-family:'Italiana',serif;
 font-size:clamp(85px,18vw,190px);
 line-height:.95;font-weight:400;
 letter-spacing:-5px;margin:30px 0;
}
.hero .italic{
 font-family:'Cormorant Garamond',serif;
 font-style:italic;font-size:clamp(22px,4vw,38px);
 color:#d7b7b9;
}
.hero-description{
 max-width:420px;margin:28px auto;
 font-size:11px;line-height:2.1;color:#c1afb4;
}
.scroll{
 position:absolute;bottom:35px;
 font-size:8px;letter-spacing:4px;color:var(--gold);
}
.scroll:after{
 content:"";display:block;width:1px;height:40px;
 background:var(--gold);margin:15px auto 0;
}

.section{
 padding:120px 8%;
 position:relative;
}
.center{text-align:center}
.section-number{
 font-size:9px;letter-spacing:4px;color:var(--gold);
}
.heading{
 font-family:'Italiana',serif;
 font-weight:400;
 font-size:clamp(45px,8vw,85px);
 line-height:1.1;margin:25px 0;
}
.description{
 max-width:520px;margin:0 auto;
 font-size:12px;line-height:2.1;color:var(--muted);
}
.divider{
 width:55px;height:1px;
 background:var(--gold);margin:35px auto;
}

/* LETTER */
.letter-section{
 background:linear-gradient(140deg,#160b10,#32121e,#10090c);
}
.letter-card{
 max-width:690px;margin:55px auto 0;
 padding:clamp(30px,7vw,70px);
 background:#eee4d9;
 color:#38202a;
 position:relative;
 box-shadow:0 30px 90px #0008;
}
.letter-card:before{
 content:"";position:absolute;inset:10px;
 border:1px solid #bca88e;
 pointer-events:none;
}
.letter-card h3{
 font-family:'Italiana',serif;
 font-size:42px;font-weight:400;
 text-align:center;color:#6b293e;
}
.letter-card .body{
 font-family:'Cormorant Garamond',serif;
 font-size:20px;line-height:1.85;
 margin-top:30px;
}
.letter-card .body p{margin-bottom:20px}
.signature{
 text-align:right;margin-top:35px;
 font-family:'Italiana',serif;
 font-size:35px;color:#6b293e;
}
.open-letter{
 margin-top:35px;
 background:transparent;border:1px solid var(--gold);
 color:var(--gold);padding:16px 28px;
 letter-spacing:3px;font-size:9px;
 cursor:pointer;
}
#letterContent{display:none}
#letterContent.show{display:block;animation:reveal 1.2s ease}
@keyframes reveal{
 from{opacity:0;transform:translateY(25px)}
 to{opacity:1;transform:translateY(0)}
}

/* GALLERY */
.gallery-section{background:#10090c}
.gallery{
 display:grid;
 grid-template-columns:repeat(12,1fr);
 gap:15px;max-width:1100px;
 margin:65px auto 0;
}
.gallery-item{
 position:relative;overflow:hidden;
 background:#25141b;
 grid-column:span 4;
 aspect-ratio:4/5;
}
.gallery-item:nth-child(1),
.gallery-item:nth-child(5),
.gallery-item:nth-child(9){grid-column:span 6;aspect-ratio:5/4}
.gallery-item img{
 width:100%;height:100%;
 object-fit:cover;
 filter:brightness(.8) saturate(.8);
 transition:transform 1s,filter 1s;
}
.gallery-item:hover img{
 transform:scale(1.06);
 filter:brightness(1) saturate(1);
}
.gallery-item:after{
 content:"";position:absolute;inset:0;
 background:linear-gradient(transparent 60%,#0009);
 pointer-events:none;
}
.photo-number{
 position:absolute;bottom:15px;left:17px;
 z-index:2;font-size:9px;
 letter-spacing:3px;color:white;
}

/* STORY */
.story-section{
 background:#190c12;
}
.story{
 max-width:720px;margin:60px auto 0;
 border-left:1px solid #77505d;
 padding-left:35px;text-align:left;
}
.story-item{margin-bottom:65px;position:relative}
.story-item:before{
 content:"";position:absolute;
 left:-40px;top:5px;width:9px;height:9px;
 border:1px solid var(--gold);
 border-radius:50%;background:var(--black);
}
.story-item h3{
 font-family:'Cormorant Garamond',serif;
 font-size:29px;color:var(--gold);
 font-weight:400;
}
.story-item p{
 font-size:11px;color:var(--muted);
 line-height:2;margin-top:10px;
}

/* NOTES */
.notes-section{background:#10090c}
.notes{
 display:grid;grid-template-columns:repeat(2,1fr);
 gap:15px;max-width:750px;margin:55px auto 0;
}
.note{
 padding:27px 18px;
 border:1px solid #55303d;
 background:linear-gradient(140deg,#24121a,#140b10);
 min-height:135px;text-align:left;
 cursor:pointer;transition:.4s;
}
.note:hover{border-color:var(--gold);transform:translateY(-4px)}
.note .num{font-size:9px;letter-spacing:3px;color:var(--gold)}
.note .question{
 font-family:'Cormorant Garamond',serif;
 font-size:23px;margin-top:15px;
}
.note .answer{
 display:none;font-size:11px;line-height:1.9;
 color:#c8afb6;margin-top:15px;
}
.note.active .answer{display:block;animation:reveal .5s}

/* END */
.final{
 min-height:100svh;
 background:
 radial-gradient(ellipse at center,#401725,#10090c 68%);
 display:flex;align-items:center;justify-content:center;
 text-align:center;padding:80px 20px;
 position:relative;overflow:hidden;
}
.final h2{
 font-family:'Italiana',serif;
 font-size:clamp(65px,13vw,140px);
 font-weight:400;line-height:1.1;
 margin:25px 0;
}
.final .rutuja{
 font-family:'Cormorant Garamond',serif;
 font-style:italic;color:var(--gold);
 font-size:clamp(32px,7vw,65px);
}
.final p{
 font-size:11px;line-height:2.2;
 color:#c4adb5;max-width:450px;margin:25px auto;
}
.final button{
 border:1px solid var(--gold);
 background:transparent;color:var(--gold);
 padding:17px 30px;letter-spacing:3px;
 font-size:9px;cursor:pointer;margin-top:25px;
 transition:.4s;
}
.final button:hover{background:var(--gold);color:#10090c}
#final-message{
 font-family:'Cormorant Garamond',serif;
 font-style:italic;font-size:30px;
 color:var(--gold);margin-top:35px;
}
footer{
 padding:35px;text-align:center;
 font-size:8px;letter-spacing:4px;
 color:#88727a;background:#10090c;
}
.particle{
 position:fixed;pointer-events:none;
 width:3px;height:3px;border-radius:50%;
 background:#d8b77d;opacity:.5;
 animation:float 7s linear forwards;
}
@keyframes float{
 to{transform:translateY(-100vh);opacity:0}
}
@media(max-width:600px){
 .section{padding:90px 6%}
 .gallery{gap:8px}
 .gallery-item{grid-column:span 6}
 .gallery-item:nth-child(1),
 .gallery-item:nth-child(5),
 .gallery-item:nth-child(9){grid-column:span 12}
 .notes{gap:9px}
 .note{padding:20px 13px}
 .note .question{font-size:19px}
}
</style>
</head>

<body>

<div class="loader" id="loader">
 <div class="eyebrow">A PERSONAL EDITION</div>
 <h1>RUTUJA</h1>
 <div class="loader-line"></div>
 <p>AN EXPERIENCE BY ALOK</p>
 <button class="enter" onclick="start()">DISCOVER YOUR SURPRISE</button>
</div>

<nav>
 <div class="brand">A / R</div>
 <div class="year">NEW YEAR EDITION — 2027</div>
</nav>

<main>
<section class="hero">
 <div class="hero-content">
  <div class="eyebrow">A STORY WRITTEN WITH LOVE</div>
  <h1>Rutuja.</h1>
  <div class="italic">Some people are simply unforgettable.</div>
  <p class="hero-description">
   या नवीन वर्षाच्या सुरुवातीला,
   तुझ्यासाठी एक छोटीशी दुनिया तयार केली आहे.
   A little something, made entirely for you.
  </p>
 </div>
 <div class="scroll">SCROLL TO EXPLORE</div>
</section>

<section class="section letter-section center">
 <div class="section-number">01 / A PERSONAL LETTER</div>
 <h2 class="heading">Words I never want<br>to leave unsaid.</h2>
 <p class="description">
  काही भावना message मध्ये मावू शकत नाहीत.
  So I made you something a little more special.
 </p>
 <button class="open-letter" onclick="showLetter()">
  OPEN YOUR LETTER
 </button>

 <div id="letterContent">
  <div class="letter-card">
   <h3>My Dearest Rutuja,</h3>
   <div class="body">
    <p>काही लोक आयुष्यात येतात आणि नकळत आपल्या जगण्याचा एक सुंदर भाग बनतात. माझ्यासाठी ती व्यक्ती तू आहेस.</p>
    <p>तुझ्यासोबतचे छोटे छोटे moments, आपलं हसणं, गप्पा, कधी रुसणं तर कधी एकमेकांना समजून घेणं... या सगळ्या गोष्टी माझ्यासाठी खूप मौल्यवान आहेत.</p>
    <p>I know I am not always perfect with words. But there are so many things I feel that I don't always know how to express.</p>
    <p>या नवीन वर्षात तुला भरपूर आनंद मिळावा, तुझी स्वप्नं पूर्ण व्हावीत आणि तू स्वतःची सगळी सुंदर स्वप्नं जगावीस हीच मनापासून इच्छा.</p>
    <p>I don't want a perfect story. I want something real, something meaningful, something worth remembering.</p>
    <p>Thank you for being a beautiful part of my life. तू अशीच हसत राहा. That's one of my favourite things in the world.</p>
    <p>Happy New Year, Rutuja.</p>
   </div>
   <div class="signature">Yours, Bala.</div>
  </div>
 </div>
</section>

<section class="section gallery-section center">
 <div class="section-number">02 / OUR MEMORIES</div>
 <h2 class="heading">Moments that<br>mean everything.</h2>
 <p class="description">
  A collection of little moments.
  Each one holding a story that belongs to us.
 </p>

 

<div class="gallery">

 background:
linear-gradient(180deg,#10090c66,#10090caa 75%,#10090c),
url('./images/cover.jpeg') center/cover;
 
  <div class="gallery-item">
    <img src="./images/photo1.jpeg" alt="Our memory 1" loading="lazy">
    <span class="photo-number">MEMORY 01</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo2.jpeg" alt="Our memory 2" loading="lazy">
    <span class="photo-number">MEMORY 02</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo3.jpeg" alt="Our memory 3" loading="lazy">
    <span class="photo-number">MEMORY 03</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo4.jpeg" alt="Our memory 4" loading="lazy">
    <span class="photo-number">MEMORY 04</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo5.jpeg" alt="Our memory 5" loading="lazy">
    <span class="photo-number">MEMORY 05</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo6.jpeg" alt="Our memory 6" loading="lazy">
    <span class="photo-number">MEMORY 06</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo7.jpeg" alt="Our memory 7" loading="lazy">
    <span class="photo-number">MEMORY 07</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo8.jpeg" alt="Our memory 8" loading="lazy">
    <span class="photo-number">MEMORY 08</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo9.jpeg" alt="Our memory 9" loading="lazy">
    <span class="photo-number">MEMORY 09</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo10.jpeg" alt="Our memory 10" loading="lazy">
    <span class="photo-number">MEMORY 10</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo11.jpeg" alt="Our memory 11" loading="lazy">
    <span class="photo-number">MEMORY 11</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo12.jpeg" alt="Our memory 12" loading="lazy">
    <span class="photo-number">MEMORY 12</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo13.jpeg" alt="Our memory 13" loading="lazy">
    <span class="photo-number">MEMORY 13</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo14.jpeg" alt="Our memory 14" loading="lazy">
    <span class="photo-number">MEMORY 14</span>
  </div>

  <div class="gallery-item">
    <img src="./images/photo15.jpeg" alt="Our memory 15" loading="lazy">
    <span class="photo-number">MEMORY 15</span>
  </div>

</div>

</section>

<section class="section story-section center">
 <div class="section-number">03 / THE STORY SO FAR</div>
 <h2 class="heading">A few chapters<br>of our story.</h2>
 <div class="story">
  <div class="story-item">
   <h3>The First Hello.</h3>
   <p>कधीतरी सुरू झालेल्या एका छोट्याशा conversation ने हळूहळू एक सुंदर जागा तयार केली.</p>
  </div>
  <div class="story-item">
   <h3>The Little Things.</h3>
   <p>छोट्या गप्पा, अचानक आलेलं हसू आणि आपल्यातल्या त्या खास गोष्टी.</p>
  </div>
  <div class="story-item">
   <h3>Growing Memories.</h3>
   <p>प्रत्येक आठवणीत काहीतरी वेगळं होतं. And every little moment mattered.</p>
  </div>
  <div class="story-item">
   <h3>To Be Continued...</h3>
   <p>ही गोष्ट इथे संपत नाही. There's another chapter waiting for us.</p>
  </div>
 </div>
</section>

<section class="section notes-section center">
 <div class="section-number">04 / LITTLE CONFESSIONS</div>
 <h2 class="heading">Things about you.</h2>
 <p class="description">A few things I notice, appreciate and quietly adore.</p>
 <div class="notes">
  <div class="note" onclick="this.classList.toggle('active')">
   <div class="num">NOTE 001</div>
   <div class="question">Your smile.</div>
   <div class="answer">The kind of smile that makes even an ordinary day feel different.</div>
  </div>
  <div class="note" onclick="this.classList.toggle('active')">
   <div class="num">NOTE 002</div>
   <div class="question">Your personality.</div>
   <div class="answer">तुझ्यातलं तुझं वेगळेपण. There's something beautiful about being yourself.</div>
  </div>
  <div class="note" onclick="this.classList.toggle('active')">
   <div class="num">NOTE 003</div>
   <div class="question">Your little habits.</div>
   <div class="answer">काही गोष्टी तुला कदाचित छोट्या वाटतील, पण मला त्या नेहमी लक्षात राहतात.</div>
  </div>
  <div class="note" onclick="this.classList.toggle('active')">
   <div class="num">NOTE 004</div>
   <div class="question">Simply you.</div>
   <div class="answer">No comparisons. No conditions. Just the person you are.</div>
  </div>
 </div>
</section>

<section class="final">
 <div>
  <div class="eyebrow">05 / THE BEGINNING OF SOMETHING BEAUTIFUL</div>
  <h2>Happy New<br>Year.</h2>
  <div class="rutuja">Rutuja, with love.</div>
  <p>
   नवीन वर्ष तुझ्यासाठी सुंदर असो.<br>
   तुझ्या प्रत्येक स्वप्नाला नवी दिशा मिळो.<br>
   And may you never run out of reasons to smile.
  </p>
  <button onclick="finalSurprise()">ONE LAST THING</button>
  <div id="final-message"></div>
 </div>
</section>
</main>

<footer>
 A PRIVATE LITTLE WORLD — MADE FOR RUTUJA<br><br>
 CONCEPT & LOVE BY BALA · 2027
</footer>

<script>
function start(){
 document.getElementById('loader').classList.add('hide');
 document.body.style.overflow='auto';
 setInterval(particles,1000);
}
function showLetter(){
 const el=document.getElementById('letterContent');
 el.classList.add('show');
 el.scrollIntoView({behavior:'smooth',block:'center'});
}
function particles(){
 if(document.hidden)return;
 const p=document.createElement('div');
 p.className='particle';
 p.style.left=Math.random()*100+'vw';
 p.style.bottom='-5px';
 p.style.animationDuration=(5+Math.random()*5)+'s';
 document.body.appendChild(p);
 setTimeout(()=>p.remove(),10000);
}
function finalSurprise(){
 const el=document.getElementById('final-message');
 el.innerHTML='For you, always. <br><span style="font-size:19px">तुझा Bala. ❤️</span>';
 for(let i=0;i<65;i++){
  let p=document.createElement('div');
  p.className='particle';
  p.style.width='4px';
  p.style.height='4px';
  p.style.background=['#c7a779','#c65b77','#f4d8dd'][i%3];
  p.style.left=Math.random()*100+'vw';
  p.style.top=(20+Math.random()*60)+'vh';
  p.style.animationDuration=(2+Math.random()*3)+'s';
  document.body.appendChild(p);
  setTimeout(()=>p.remove(),5000);
 }
}
</script>
</body>
</html>
