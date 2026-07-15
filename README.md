<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday</title>

<style>
body {
  margin: 0;
  font-family: 'Segoe UI', sans-serif;
  background: linear-gradient(to top, #f8fff8, #ffffff);
  overflow: hidden;
  text-align: center;
}

/* Judul */
h1 {
  margin-top: 70px;
  color: #4caf50;
  animation: fadeIn 2s forwards;
}

h2 {
  color: #2e7d32;
  animation: fadeIn 3s forwards;
}

/* Tombol */
button {
  padding: 12px 25px;
  margin-top: 20px;
  border-radius: 25px;
  border: none;
  background: #81c784;
  color: white;
  cursor: pointer;
}

/* Surat */
.letter {
  width: 80%;
  max-width: 320px;
  margin: 20px auto;
  padding: 20px;
  background: white;
  border-radius: 15px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
  transform: scale(0);
  transition: 0.6s;
}

.letter.show {
  transform: scale(1);
}

/* Kelopak bunga */
.petal {
  position: absolute;
  width: 15px;
  height: 20px;
  background: radial-gradient(circle at 30% 30%, #ffffff, #c8e6c9);
  border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
  opacity: 0.7;
  filter: blur(0.5px);
  animation: fall linear infinite;
}

@keyframes fall {
  0% {
    transform: translateY(-10vh) translateX(0) rotate(0deg);
  }
  50% {
    transform: translateY(50vh) translateX(30px) rotate(180deg);
  }
  100% {
    transform: translateY(110vh) translateX(-30px) rotate(360deg);
  }
}

/* Confetti */
.confetti {
  position: absolute;
  width: 8px;
  height: 8px;
  animation: fallConf 3s linear forwards;
}

@keyframes fallConf {
  to {
    transform: translateY(100vh) rotate(360deg);
    opacity: 0;
  }
}

@keyframes fadeIn {
  from {opacity:0}
  to {opacity:1}
}
</style>
</head>

<body>

<audio autoplay loop>
  <source src="https://www.bensound.com/bensound-music/bensound-sunny.mp3">
</audio>

<h1>🌸 Selamat Ulang Tahun 🌸</h1>
<h2>Sabtuanauli Sihombing 💖</h2>

<p>Seperti bunga lily yang jatuh perlahan, semoga bahagiamu tak pernah habis 🌷</p>

<button onclick="openLetter()">💌 Buka Surat</button>

<div class="letter" id="letter">
  💖 Semoga kamu selalu bahagia, sehat,  
  dan semua impianmu tercapai.  
  Terima kasih sudah jadi teman terbaik! 💖
</div>

<script>
function openLetter() {
  document.getElementById("letter").classList.add("show");
  confettiBurst();
}

/* Petal generator */
for (let i = 0; i < 50; i++) {
  let petal = document.createElement("div");
  petal.className = "petal";
  petal.style.left = Math.random() * 100 + "vw";
  petal.style.animationDuration = (6 + Math.random() * 6) + "s";
  petal.style.opacity = Math.random();
  document.body.appendChild(petal);
}

/* Confetti */
function confettiBurst() {
  for (let i = 0; i < 100; i++) {
    let c = document.createElement("div");
    c.className = "confetti";
    c.style.left = Math.random() * 100 + "vw";
    c.style.background = ["#81c784","#a5d6a7","#c8e6c9","#ffffff"][Math.floor(Math.random()*4)];
    document.body.appendChild(c);
    setTimeout(()=>c.remove(),3000);
  }
}
</script>

</body>
</html>
