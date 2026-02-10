<!DOCTYPE html>
<html lang="bn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You 🤍</title>

<link href="https://fonts.googleapis.com/css2?family=Handlee&display=swap" rel="stylesheet">

<style>
body {
  margin:0;
  background: radial-gradient(circle at top, #3b2f1c, #120e09);
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  overflow:hidden;
  font-family:'Handlee', cursive;
}

/* STARS */
.star {
  position:absolute;
  width:2px;
  height:2px;
  background:white;
  border-radius:50%;
  opacity:.7;
  animation: twinkle 6s infinite alternate;
}
@keyframes twinkle {
  from {opacity:.2;}
  to {opacity:1;}
}

/* CONTAINER */
.container {
  position:relative;
  width:260px;
  height:180px;
  z-index:2;
}

/* ENVELOPE */
.envelope {
  width:100%;
  height:100%;
  background:#c9a36a;
  border-radius:8px;
  position:relative;
  cursor:pointer;
  overflow:hidden;
  perspective:800px;
}

/* FLAP */
.flap {
  position:absolute;
  top:0;
  left:0;
  width:100%;
  height:100%;
  background:#b08a52;
  clip-path: polygon(0 0, 50% 55%, 100% 0);
  transform-origin: top;
  transition:1s ease;
  z-index:3;
}

/* OPEN FLAP */
.container.open .flap {
  transform: rotateX(180deg);
}

/* TAP TEXT */
.tap {
  position:absolute;
  bottom:12px;
  width:100%;
  text-align:center;
  color:#3b2b12;
  z-index:4;
}

/* LETTER */
.letter {
  position:absolute;
  top:20px;
  left:5%;
  width:90%;
  height:320px;
  background:#f4e7c5;
  border-radius:6px;
  padding:20px;
  box-sizing:border-box;
  overflow-y:auto;
  color:#3a2a14;
  transform: translateY(100%);
  transition:1.4s cubic-bezier(.22,.61,.36,1);
  z-index:1;
  box-shadow:0 10px 20px rgba(0,0,0,.3);
}

/* LETTER OUT */
.container.open .letter {
  transform: translateY(-230px);
}

/* HEARTS */
.heart {
  position:absolute;
  color:white;
  font-size:14px;
  animation:float 6s linear infinite;
  opacity:0.7;
}
@keyframes float {
  from {transform:translateY(100vh); opacity:1;}
  to {transform:translateY(-10vh); opacity:0;}
}
</style>
</head>

<body>

<audio id="music" loop>
  <source src="samjhawan.mp3" type="audio/mpeg">
</audio>

<div class="container" id="box">
  <div class="envelope">
    <div class="flap"></div>
    <div class="tap"> tap and swipe🤍</div>
  </div>

  <div class="letter">
<b>ওহে প্রিয়,</b><br><br>

মানুষ ইদানিং বড়ই ফালতু, জানো?<br><br>
তারা বলে ভ্যালেন্টাইন নাকি শুধু প্রেমিক–প্রেমিকাদের জন্য হয়।<br>
ভ্যালেন্টাইন মানে তো ভালোবাসা, তাই না?<br>
ভালোবাসার জন্য কি আবার স্পেসিফিক মানুষ লাগে?<br>
ভালো তো সবাইকেই বাসা যায়—মা, বাবা, বোন, ভাই, বন্ধু।<br><br>
আর ভ্যালেন্টাইনস ডে তো নেহাতই ভালোবাসা বহিঃপ্রকাশ করার একটা দিন।  
আমার কাছে ভালোবাসা মানে—আমরা যার একটু বেশি ভালো চাই, তার একটু ভালো থাকার জন্য চেষ্টা করা।<br><br>

বোধহয় অত কিছু তোমার জন্য করতে পারিনি সমাজের চোখে,  
কিন্তু আমি জানি—আমার দোয়া।<br><br>

কারণ ভালো আমরা যাকে বাসি, তাকে তো সারা বছরই বাসি—তাই না?<br><br>

আমিও তেমনই একজন,  
তাই আজকেই অগ্রিম বলে রাখলাম—  
ভালো, আমি তোমাকে অনেক বাসি।<br><br>

ইতি,<br>
ইলমা 🤍
  </div>
</div>

<script>
const box = document.getElementById("box");
const music = document.getElementById("music");

box.addEventListener("click", ()=>{
  box.classList.toggle("open");
  music.play();
});

let startY=0;
box.addEventListener("touchstart", e=>{
  startY = e.touches[0].clientY;
});

box.addEventListener("touchend", e=>{
  let endY = e.changedTouches[0].clientY;
  if(startY - endY > 40){
    box.classList.add("open");
    music.play();
  }
});

/* HEARTS */
function createHeart(){
  const heart=document.createElement("div");
  heart.className="heart";
  heart.innerHTML="🤍";
  heart.style.left=Math.random()*100+"vw";
  heart.style.animationDuration=3+Math.random()*5+"s";
  document.body.appendChild(heart);
  setTimeout(()=>heart.remove(),8000);
}
setInterval(createHeart,300);

/* STARS */
for(let i=0;i<120;i++){
  const star=document.createElement("div");
  star.className="star";
  star.style.left=Math.random()*100+"vw";
  star.style.top=Math.random()*100+"vh";
  star.style.animationDuration=3+Math.random()*5+"s";
  document.body.appendChild(star);
}
</script>

</body>
</html>
