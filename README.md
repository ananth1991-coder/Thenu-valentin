# Thenu-valentin
For my love to make her special
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Thenu 💜</title>

<style>
body {
  margin: 0;
  height: 100vh;
  background: linear-gradient(135deg, #fde2ff, #e0c3fc);
  font-family: 'Comic Sans MS', cursive, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
}

.container {
  text-align: center;
  padding: 20px;
}

h1 {
  color: #4a148c;
  font-size: 2.3rem;
}

p {
  font-size: 1.2rem;
}

img {
  width: 230px;
  max-width: 85%;
  border-radius: 16px;
}

button {
  padding: 12px 30px;
  border: none;
  border-radius: 16px;
  font-size: 1.2rem;
  cursor: pointer;
  margin: 10px;
}

#yesBtn {
  background: #9c27b0;
  color: white;
  font-size: 1.4rem;
  box-shadow: 0 8px 20px rgba(0,0,0,0.2);
}

#noBtn {
  background: #eee;
  color: #333;
  position: absolute;
  font-size: 0.9rem;
}

.hidden {
  display: none;
}

/* Hearts */
.heart {
  position: fixed;
  font-size: 22px;
  animation: float 4s linear forwards;
}

@keyframes float {
  from { transform: translateY(0); opacity: 1; }
  to { transform: translateY(-100vh); opacity: 0; }
}

/* Confetti */
.confetti {
  position: fixed;
  width: 10px;
  height: 10px;
  background: pink;
  animation: fall 3s linear forwards;
}

@keyframes fall {
  to {
    transform: translateY(100vh) rotate(360deg);
    opacity: 0;
  }
}
</style>
</head>

<body>

<!-- Romantic music -->
<audio autoplay loop>
  <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_50c56c51a1.mp3" type="audio/mpeg">
</audio>

<div class="container" id="main">
  <h1>Thenu 💜 will u be my Valentine?</h1>

  <https://chatgpt.com/s/m_6982c1e84cd0819196e32bd0f6bc39a1>
  <img src="https://i.imgur.com/Jb9ZQnY.png" alt="Ghibli capybara">

  <div style="margin-top:20px;">
    <button id="yesBtn">YES 💜</button>
    <button id="noBtn">no</button>
  </div>
</div>

<div class="container hidden" id="final">
  <h1>YAAAYYYY 😭💜</h1>
  <p>You just made my heart the happiest place.</p>

  <img src="https://i.imgur.com/7yUvePI.png" alt="relief meme">

  <h2 style="margin-top:20px;">
    From this moment on,<br>
    every Valentine is yours 🌸
  </h2>

  <p style="margin-top:20px;">
    💌 With all my heart,<br>
    yours.
  </p>

  <!-- QR code -->
  <img
    src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&data=https://example.com/thenu-valentine"
    alt="QR code">
  <p style="font-size:0.9rem;">Scan to relive this moment 💜</p>
</div>

<script>
const noBtn = document.getElementById("noBtn");
const yesBtn = document.getElementById("yesBtn");
const main = document.getElementById("main");
const final = document.getElementById("final");

// NO runs away 😈
function escape() {
  noBtn.style.left = Math.random() * (window.innerWidth - 100) + "px";
  noBtn.style.top = Math.random() * (window.innerHeight - 100) + "px";
}
noBtn.addEventListener("mouseover", escape);
noBtn.addEventListener("touchstart", escape);

// YES magic ✨
yesBtn.onclick = () => {
  main.classList.add("hidden");
  final.classList.remove("hidden");
  hearts();
  confetti();
};

// Hearts
function hearts() {
  setInterval(() => {
    const h = document.createElement("div");
    h.className = "heart";
    h.innerHTML = "💜";
    h.style.left = Math.random() * window.innerWidth + "px";
    h.style.bottom = "0px";
    document.body.appendChild(h);
    setTimeout(() => h.remove(), 4000);
  }, 250);
}

// Confetti
function confetti() {
  for (let i = 0; i < 120; i++) {
    const c = document.createElement("div");
    c.className = "confetti";
    c.style.left = Math.random() * window.innerWidth + "px";
    c.style.top = "-10px";
    c.style.background = ["#ff4d6d","#9c27b0","#ffd6ff"][Math.floor(Math.random()*3)];
    document.body.appendChild(c);
    setTimeout(() => c.remove(), 3000);
  }
}
</script>

</body>
</html>
