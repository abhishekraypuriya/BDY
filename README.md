<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>A Little Something For You ✨</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,500;1,600&display=swap');
:root{--ink:#49343e;--muted:#8d737d;--pink:#e88eaa;--rose:#c75c83;--cream:#fff9f5;--gold:#c8a46a}
*{box-sizing:border-box}body{margin:0;background:#f9e9ee;color:var(--ink);font-family:'DM Sans',sans-serif;min-height:100vh;display:grid;place-items:center;padding:16px}
.shell{width:min(100%,440px);min-height:min(850px,94vh);background:var(--cream);border-radius:30px;overflow:hidden;position:relative;box-shadow:0 25px 80px #8c526433;border:1px solid #fff}
.top{height:46px;padding:15px 22px 0;display:flex;justify-content:space-between;align-items:center;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:#a98791}
.progress{display:flex;gap:5px}.progress i{width:17px;height:3px;border-radius:5px;background:#f0dce2}.progress i.on{background:var(--rose)}
.screen{display:none;min-height:calc(min(850px,94vh) - 46px);padding:30px 27px 34px;text-align:center;position:relative;overflow:hidden;flex-direction:column;align-items:center;justify-content:center;background:radial-gradient(ellipse at 20% 20%,#fff 0,transparent 42%),radial-gradient(ellipse at 90% 85%,#f9dce6 0,transparent 45%),var(--cream)}
.screen.active{display:flex;animation:appear .65s ease both}@keyframes appear{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:none}}
.eyebrow{font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--rose);font-weight:700;margin-bottom:16px}
h1,h2{font-family:'Playfair Display',serif;font-weight:500;line-height:1.12;margin:0 0 16px}h1{font-size:clamp(35px,9vw,48px)}h2{font-size:35px}h1 em,h2 em{color:var(--rose);font-weight:500}
p{color:var(--muted);font-size:13px;line-height:1.8;max-width:310px;margin:0 auto 22px}
button{border:0;border-radius:30px;padding:14px 23px;background:linear-gradient(135deg,#ed9db7,#d96f98);color:white;font:600 12px 'DM Sans';letter-spacing:.3px;box-shadow:0 9px 22px #d96f9845;cursor:pointer;transition:.2s}
button:hover{transform:translateY(-2px);box-shadow:0 12px 26px #d96f9860}button:active{transform:scale(.97)}
.secondary{background:#fff;color:var(--rose);border:1px solid #f2d4df;box-shadow:none}
.art{font-size:78px;margin:8px 0 20px;filter:drop-shadow(0 12px 12px #d99aae35);animation:float 3s ease-in-out infinite}@keyframes float{50%{transform:translateY(-9px)}}
.envelope{width:190px;height:130px;margin:18px auto 25px;position:relative;background:linear-gradient(145deg,#f6d9df,#eeb9c8);border-radius:8px;box-shadow:0 18px 35px #bd789033;display:grid;place-items:center;font-size:45px}
.envelope:before{content:"";position:absolute;inset:0;background:#f8e5e8;clip-path:polygon(0 0,50% 58%,100% 0);border-radius:8px 8px 0 0}
.envelope span{position:relative;z-index:2;margin-top:25px}
.night{background:radial-gradient(circle at 50% 20%,#473a66,#17172f 70%);color:#fff}.night p{color:#d4c7df}.night .eyebrow{color:#f0c7d8}.moon{font-size:76px;margin:15px 0 24px;filter:drop-shadow(0 0 25px #f5d7a6)}
.memories{display:grid;grid-template-columns:1fr 1fr;gap:12px;width:100%;margin:12px 0 20px}
.memory{height:132px;border-radius:15px;background:linear-gradient(145deg,#f8dce5,#f4e9dc);display:grid;place-items:center;font-size:38px;position:relative;overflow:hidden;border:5px solid white;box-shadow:0 8px 20px #a86b7d20}
.memory small{position:absolute;bottom:8px;font-size:9px;letter-spacing:.6px;color:#8d6573;background:#ffffffc9;padding:4px 8px;border-radius:20px}
.cake{font-size:105px;line-height:1.3;filter:drop-shadow(0 12px 15px #d68aa833);margin:15px 0}
.letter{background:#fffdf9;border:1px solid #f1e4df;border-radius:16px;padding:25px 22px;text-align:left;box-shadow:0 14px 35px #9f71851a;width:100%;margin:8px 0 20px}
.letter h2{font-size:29px}.letter p{font-family:'Playfair Display',serif;font-size:15px;line-height:1.85;color:#795e68;margin:0;max-width:none}
.signature{font-family:'Playfair Display',serif;font-style:italic;text-align:right;color:var(--rose);margin-top:18px}
.final{background:radial-gradient(ellipse at 50% 45%,#fff9fc,#f8dce8 72%,#f2c7d9)}
.confetti{position:absolute;inset:0;pointer-events:none;overflow:hidden}.confetti b{position:absolute;top:-20px;width:7px;height:12px;background:#e98eaa;animation:fall 5s linear infinite;opacity:.7}.confetti b:nth-child(3n){background:#d6b777}.confetti b:nth-child(2n){background:#b7a5d5}@keyframes fall{to{transform:translateY(900px) rotate(620deg)}}
.footer{position:absolute;bottom:13px;font-size:9px;color:#b69aa4;letter-spacing:1px}
.tiny{font-size:10px;color:#b18e9b;margin-top:18px}
@media(max-height:700px){.screen{padding-top:18px;padding-bottom:24px}.art{font-size:60px;margin:4px 0 12px}.memories .memory{height:105px}.letter{padding:17px}}
</style>
</head>
<body>
<main class="shell">
 <div class="top"><span>A LITTLE SURPRISE</span><div class="progress" id="progress"></div></div>

 <section class="screen active" id="s0">
  <div class="eyebrow">A tiny moment, made just for you</div>
  <div class="envelope"><span>💌</span></div>
  <h1>There's something<br><em>for you.</em></h1>
  <p>A little surprise for someone who makes ordinary days feel special.</p>
  <button onclick="go(1)">Open your surprise ✨</button>
  <div class="tiny">Made with a little extra love</div>
 </section>

 <section class="screen night" id="s1">
  <div class="eyebrow">Just for a moment...</div><div class="moon">🌙</div>
  <h2>Shhh...<br>The world can wait.</h2>
  <p>Take a breath. This little corner of the universe is yours.</p>
  <button onclick="go(2)">Turn on the lights ✨</button>
 </section>

 <section class="screen" id="s2">
  <div class="eyebrow">The little things matter</div><h2>Some moments are<br><em>worth keeping.</em></h2>
  <p>Every smile, every silly conversation, every memory — a few little things that make you, you.</p>
  <div class="memories">
   <div class="memory">🌷<small>your lovely smile</small></div><div class="memory">🧸<small>the cute moments</small></div>
   <div class="memory">🌅<small>the random talks</small></div><div class="memory">💗<small>one of a kind</small></div>
  </div>
  <button onclick="go(3)">There's more 💫</button>
 </section>

 <section class="screen" id="s3">
  <div class="eyebrow">A little wish for you</div><div class="art">🧸🎂</div>
  <h2>Close your eyes...</h2><p>Think of one thing your heart wishes for. Hold it close.</p>
  <button onclick="go(4)">I made my wish ✨</button>
 </section>

 <section class="screen" id="s4">
  <div class="eyebrow">Make a wish</div><h2>Ready for the<br><em>sweetest moment?</em></h2>
  <div class="cake">🎂</div><p>One little cake, a thousand wishes, and a whole lot of reasons to smile.</p>
  <button onclick="go(5)">Cut the cake 🎉</button>
 </section>

 <section class="screen" id="s5">
  <div class="eyebrow">A note from me</div>
  <div class="letter">
   <h2>For you, <em>beautiful soul.</em></h2>
   <p>Some people make life feel a little softer just by being in it. You are one of those people. I hope you never forget how special you are, how much happiness you deserve, and how beautifully you make the world around you brighter.<br><br>May this year bring you peaceful days, unexpected happiness, big dreams coming true, and countless reasons to smile. Keep being your wonderful self.</p>
   <div class="signature">With warm wishes ♡<br><span id="fromName">Someone who cares</span></div>
  </div>
  <button onclick="go(6)">One last thing 💗</button>
 </section>

 <section class="screen final" id="s6">
  <div class="confetti" id="confetti"></div><div class="eyebrow">Today is all about you</div>
  <div class="art">🧸🎈💐</div><h1>Happy Birthday<br><em id="herFinal">Beautiful!</em></h1>
  <p>May your life be filled with little miracles, genuine smiles, and all the love your heart can hold.</p>
  <button class="secondary" onclick="go(0)">Replay the surprise ↻</button>
  <div class="tiny">You deserve all the lovely things.</div>
 </section>
 <div class="footer"> A LITTLE SOMETHING, JUST FOR YOU ♡</div>
</main>
<script>
// PERSONALIZE THESE TWO VALUES:
const HER_NAME = "YASHII";       // Replace with her name
const YOUR_NAME = "Abhishek"; // Replace with your name

document.getElementById("herFinal").textContent = HER_NAME;
document.getElementById("fromName").textContent = YOUR_NAME;
const total=7, progress=document.getElementById("progress");
for(let i=0;i<total;i++){const el=document.createElement("i");progress.appendChild(el)}
function go(n){
 document.querySelectorAll(".screen").forEach((s)=>s.classList.remove("active"));
 document.getElementById("s"+n).classList.add("active");
 [...progress.children].forEach((p,i)=>p.classList.toggle("on",i<=n));
 if(n===6) makeConfetti();
}
function makeConfetti(){
 const box=document.getElementById("confetti");box.innerHTML="";
 for(let i=0;i<42;i++){const b=document.createElement("b");b.style.left=Math.random()*100+"%";b.style.animationDelay=(Math.random()*4)+"s";b.style.animationDuration=(3+Math.random()*4)+"s";box.appendChild(b)}
}
go(0);
</script>
</body>
</html>
