<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Be My Valentine 💖</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Lato:wght@300;400&display=swap" rel="stylesheet">
<style>
:root {
--rose: #e8476a;
--blush: #f9c8d6;
--deep: #7b1535;
--cream: #fdf0f3;
}

```
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html, body {
width: 100%;
height: 100%;
overflow: hidden;
}

body {
background: linear-gradient(145deg, #fff0f4 0%, #fde8ee 50%, #fff5f0 100%);
font-family: 'Lato', sans-serif;
display: flex;
justify-content: center;
align-items: center;
}

/* ── Petal rain ── */
.petal {
position: fixed;
top: -40px;
pointer-events: none;
opacity: 0;
animation: petalFall linear infinite;
z-index: 0;
user-select: none;
}
@keyframes petalFall {
0% { transform: translateY(0) rotate(0deg) scale(.8); opacity: 0; }
8% { opacity: 1; }
90% { opacity: .6; }
100% { transform: translateY(110vh) rotate(400deg) scale(1.1); opacity: 0; }
}

/* ── Main content (full-screen centred) ── */
#askScreen {
position: relative;
z-index: 10;
text-align: center;
padding: 24px;
}

.envelope {
font-size: 72px;
display: block;
margin-bottom: 24px;
animation: wobble 3s ease-in-out infinite;
}
@keyframes wobble {
0%, 100% { transform: rotate(-5deg) scale(1); }
50% { transform: rotate(5deg) scale(1.06); }
}

h1 {
font-family: 'Playfair Display', serif;
font-size: clamp(1.8rem, 5vw, 3rem);
color: var(--deep);
line-height: 1.3;
margin-bottom: 6px;
}

.subtitle {
font-size: .85rem;
color: #c9a;
letter-spacing: .1em;
text-transform: uppercase;
margin-bottom: 44px;
}

/* ── Yes button (stays in flow) ── */
#yesBtn {
padding: 16px 48px;
font-size: 18px;
font-family: 'Lato', sans-serif;
border: none;
border-radius: 50px;
cursor: pointer;
background: linear-gradient(135deg, #e8476a, #c0305a);
color: white;
box-shadow: 0 8px 24px rgba(232,71,106,.45);
transition: transform .15s, box-shadow .15s;
outline: none;
letter-spacing: .04em;
}
#yesBtn:hover { transform: translateY(-3px) scale(1.05); box-shadow: 0 12px 32px rgba(232,71,106,.55); }
#yesBtn:active { transform: scale(.97); }

/* ── No button (always fixed, JS positions it) ── */
#noBtn {
padding: 14px 36px;
font-size: 16px;
font-family: 'Lato', sans-serif;
border: 2px solid var(--blush);
border-radius: 50px;
cursor: pointer;
background: white;
color: var(--rose);
outline: none;
white-space: nowrap;
position: fixed;
z-index: 50;
/* transition only kicks in after first escape (class added by JS) */
}
#noBtn.animate {
transition: left .3s cubic-bezier(.34,1.56,.64,1),
top .3s cubic-bezier(.34,1.56,.64,1);
}

/* ── Taunt message ── */
#taunt {
position: fixed;
bottom: 28px;
left: 50%;
transform: translateX(-50%);
font-size: 1.4rem;
color: #d4899a;
font-style: italic;
z-index: 60;
pointer-events: none;
opacity: 0;
transition: opacity .3s;
white-space: nowrap;
}
#taunt.show { opacity: 1; }

/* ── Yes screen ── */
#yesScreen {
display: none;
position: relative;
z-index: 10;
text-align: center;
padding: 24px;
}
#yesScreen.show {
display: block;
animation: popIn .7s cubic-bezier(.34,1.56,.64,1) both;
}
@keyframes popIn {
from { opacity: 0; transform: scale(.6) translateY(30px); }
to { opacity: 1; transform: scale(1) translateY(0); }
}

.big-hearts {
font-size: clamp(60px, 15vw, 100px);
display: flex;
justify-content: center;
gap: 8px;
margin-bottom: 20px;
}

.yes-title {
font-family: 'Playfair Display', serif;
font-size: clamp(2rem, 6vw, 3.2rem);
color: var(--deep);
margin-bottom: 12px;
}

.yes-sub {
font-size: clamp(.95rem, 2.5vw, 1.2rem);
color: #c080a0;
font-style: italic;
}

/* ── Confetti canvas ── */
#confettiCanvas {
position: fixed;
inset: 0;
pointer-events: none;
z-index: 100;
}
</style>
```

</head>
<body>

```
<div id="askScreen">
<span class="envelope">💌</span>
<h1>Will you be my Valentine?</h1>
<p class="subtitle">A very important question</p>
<button id="yesBtn" onclick="sayYes()">Yes! 💖</button>
</div>

<div id="yesScreen">
<div class="big-hearts">💗💗💗</div>
<h1 class="yes-title">Yay!! 🥳</h1>
<p class="yes-sub">Best decision of your life 💘</p>
</div>

<button id="noBtn">No 😢</button>
<p id="taunt"></p>
<canvas id="confettiCanvas"></canvas>
```

<script>
const noBtn = document.getElementById("noBtn");
const taunt = document.getElementById("taunt");
let noPresses = 0;
let initialised = false;

/* Clamp a value between min and max */
function clamp(val, min, max) { return Math.max(min, Math.min(max, val)); }

/* Set No button position, strictly within viewport */
function setNoBtnPos(x, y) {
const w = noBtn.offsetWidth;
const h = noBtn.offsetHeight;
const pad = 16;
noBtn.style.left = clamp(x, pad, window.innerWidth - w - pad) + "px";
noBtn.style.top = clamp(y, pad, window.innerHeight - h - pad) + "px";
}

/* On load: place No button right next to the Yes button */
function initNoBtn() {
const yr = document.getElementById("yesBtn").getBoundingClientRect();
const h = noBtn.offsetHeight;
// No animation on initial placement
setNoBtnPos(yr.right + 16, yr.top + (yr.height - h) / 2);
initialised = true;
}

window.addEventListener("load", initNoBtn);

/* Pick a random safe position anywhere on screen */
function randomPos() {
const pad = 16;
const w = noBtn.offsetWidth;
const h = noBtn.offsetHeight;
return {
x: pad + Math.random() * (window.innerWidth - w - pad * 2),
y: pad + Math.random() * (window.innerHeight - h - pad * 2),
};
}

const taunts = [
"Hmm… try again 😏",
"Are you sure? 🤔",
"That button is running! 😂",
"You keep missing 👀",
"It doesn't want to be clicked!",
"Maybe just say YES? 💖",
"Still no… literally literally literally literally 😆",
];

function escape() {
if (!initialised) return;
// Add smooth transition after the very first escape
noBtn.classList.add("animate");
const { x, y } = randomPos();
setNoBtnPos(x, y);
noPresses++;
taunt.textContent = taunts[Math.min(noPresses - 1, taunts.length - 1)];
taunt.classList.add("show");
}

noBtn.addEventListener("mouseover", escape);
noBtn.addEventListener("touchstart", (e) => { e.preventDefault(); escape(); }, { passive: false });

/* ── Yes ── */
function sayYes() {
document.getElementById("askScreen").style.display = "none";
noBtn.style.display = "none";
taunt.style.display = "none";
document.getElementById("yesScreen").classList.add("show");
launchConfetti();
}

/* ── Petal rain ── */
const petalEmoji = ["🌸","🌹","🌷","💮","❤️","💕","💗","✨","🩷"];
function spawnPetal() {
const el = document.createElement("div");
el.className = "petal";
el.textContent = petalEmoji[Math.floor(Math.random() * petalEmoji.length)];
el.style.left = Math.random() * 100 + "vw";
const dur = 7 + Math.random() * 7;
el.style.animationDuration = dur + "s";
el.style.animationDelay = -(Math.random() * dur) + "s";
el.style.fontSize = (11 + Math.random() * 14) + "px";
document.body.appendChild(el);
setTimeout(() => el.remove(), (dur + 2) * 1000);
}
for (let i = 0; i < 20; i++) setTimeout(spawnPetal, i * 250);
setInterval(spawnPetal, 700);

/* ── Confetti ── */
function launchConfetti() {
const canvas = document.getElementById("confettiCanvas");
const ctx = canvas.getContext("2d");
canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

const colors = ["#e8476a","#f9c8d6","#f4a03e","#a855f7","#34d399","#60a5fa","#fbbf24","#fb7185"];
const bits = Array.from({ length: 200 }, () => ({
x: Math.random() * canvas.width,
y: Math.random() * canvas.height - canvas.height,
r: 4 + Math.random() * 7,
vy: 1 + Math.random() * 2.5,
vx: (Math.random() - .5) * 1.5,
color: colors[Math.floor(Math.random() * colors.length)],
tilt: Math.random() * 10 - 5,
tiltSpeed: .05 + Math.random() * .15,
angle: Math.random() * Math.PI * 2,
}));

let frame = 0;
const maxFrames = 240;

(function draw() {
ctx.clearRect(0, 0, canvas.width, canvas.height);
const alpha = Math.max(0, 1 - frame / maxFrames);
bits.forEach(b => {
ctx.beginPath();
ctx.globalAlpha = alpha;
ctx.fillStyle = b.color;
ctx.ellipse(b.x, b.y, b.r, b.r * .42, b.tilt, 0, Math.PI * 2);
ctx.fill();
b.y += b.vy;
b.x += b.vx + Math.sin(b.angle) * .6;
b.tilt += b.tiltSpeed;
b.angle += .04;
if (b.y > canvas.height + 10) { b.y = -10; b.x = Math.random() * canvas.width; }
});
ctx.globalAlpha = 1;
frame++;
if (frame < maxFrames) requestAnimationFrame(draw);
else ctx.clearRect(0, 0, canvas.width, canvas.height);
})();
}

/* Re-anchor No button on resize */
window.addEventListener("resize", () => {
if (!initialised) return;
if (document.getElementById("askScreen").style.display !== "none") {
initNoBtn();
}
});
</script>

</body>
</html>
