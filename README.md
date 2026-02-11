<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cerita Kita ❤️</title>

<style>
*{box-sizing:border-box;font-family:system-ui,Arial;}
body{margin:0;background:black;color:white;text-align:center;overflow-x:hidden;}

#intro{
position:fixed;top:0;left:0;width:100%;height:100%;
background:black;display:flex;justify-content:center;align-items:center;
flex-direction:column;animation:fadeOut 2s forwards;animation-delay:4s;z-index:10;
}
#intro h1{opacity:0;animation:fadeIn 3s forwards;}
@keyframes fadeIn{to{opacity:1;}}
@keyframes fadeOut{to{opacity:0;visibility:hidden;}}

.main{
display:none;
background:linear-gradient(160deg,#ff758c,#ff7eb3);
min-height:100vh;
padding:20px;
animation:zoomPage 1.5s forwards;
}
@keyframes zoomPage{
from{transform:scale(1.2);opacity:0;}
to{transform:scale(1);opacity:1;}
}

.container{max-width:420px;margin:auto;}

.slide{display:none;}
.slide.active{display:block;animation:fadeZoom 0.8s ease;}

@keyframes fadeZoom{
from{opacity:0;transform:scale(0.9);}
to{opacity:1;transform:scale(1);}
}

.slide img{
width:100%;
border-radius:20px;
box-shadow:0 8px 20px rgba(0,0,0,0.3);
cursor:pointer;
}

.pesan{
margin-top:8px;
font-size:14px;
background:rgba(255,255,255,0.15);
padding:10px;
border-radius:15px;
}

/* VIDEO */
video{
width:100%;
margin-top:20px;
border-radius:20px;
box-shadow:0 8px 20px rgba(0,0,0,0.4);
}

/* LOVE */
.love{
position:fixed;
top:-20px;
font-size:20px;
animation:fall linear forwards;
pointer-events:none;
}
@keyframes fall{
to{transform:translateY(110vh);opacity:0;}
}

#ending{
display:none;
margin-top:20px;
font-size:18px;
font-weight:bold;
white-space:pre-line;
}
</style>
</head>

<body>

<div id="intro">
<h1>Setiap Kenangan Bersamamu… ❤️</h1>
</div>

<div class="main" id="main">
<div class="container">

<h2>Klik fotonya ya 💕</h2>

<div class="slide active">
<img src="idar.jpg" onclick="nextSlide()">
<div class="pesan">waduh ada ciapa nihh  😆</div>
</div>

<div class="slide">
<img src="sayang.jpg" onclick="nextSlide()">
<div class="pesan">Senyum kamu yangg inii akuu sukaa bgttt 💖</div>
</div>

<div class="slide">
<img src="bb.jpg" onclick="nextSlide()">
<div class="pesan">aku suka bgtt fotoo kmuu yang inii awww 🌸</div>
</div>

<div class="slide">
<img src="ily.jpg" onclick="nextSlide()">
<div class="pesan">inii lucuuu bgtt plisss ❤️ ❤️</div>
</div>

<div id="ending"></div>

<!-- 🎬 VIDEO ROMANTIS -->
<video autoplay loop muted playsinline>
<source src="anu.mp4" type="video/mp4">
</video>

</div>
</div>

<audio id="music" loop>
<source src="lagu tasya.mp3" type="audio/mpeg">
</audio>

<script>

setTimeout(()=>{
document.getElementById("main").style.display="block";
document.getElementById("music").play().catch(()=>{});
startLove();
},4500);

let index=0;
const slides=document.querySelectorAll(".slide");

function nextSlide(){
slides[index].classList.remove("active");
index++;
if(index<slides.length){
slides[index].classList.add("active");
}else{
showEnding();
}
}

function showEnding(){
const text="hapyy valentine bb, maaff udahh nyebelinnn,maaf jugaa gabisaa ngasih apa apaa dihari valentine ini\n, I don’t know what tomorrow will bring, but I know that every day feels brighter with you in my life. Your smile is my favorite view, your laugh is my favorite sound, and yourpresence is my favorite place to be. I’m grateful for you—always. ❤️";
const el=document.getElementById("ending");
el.style.display="block";
let i=0;
function type(){
if(i<text.length){
el.innerHTML+=text.charAt(i);
i++;
setTimeout(type,50);
}
}
type();
}

function startLove(){
setInterval(()=>{
const love=document.createElement("div");
love.className="love";
love.innerHTML="❤️";
love.style.left=Math.random()*100+"%";
love.style.animationDuration=(3+Math.random()*5)+"s";
document.body.appendChild(love);
setTimeout(()=>love.remove(),8000);
},300);
}

</script>
</body>
</html>
