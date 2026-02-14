# Klmnefion.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Shristi</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: black;
    color: white;
    font-family: 'Segoe UI', sans-serif;
    overflow: hidden;
    text-align: center;
}

.intro {
    position: fixed;
    width: 100%;
    height: 100%;
    background: black;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 2em;
    letter-spacing: 3px;
    animation: fadeOut 3s forwards;
    animation-delay: 3s;
}

@keyframes fadeOut {
    to { opacity: 0; visibility: hidden; }
}

.container {
    padding: 80px 20px;
    opacity: 0;
    animation: fadeIn 2s forwards;
    animation-delay: 3.5s;
}

@keyframes fadeIn {
    to { opacity: 1; }
}

h1 {
    font-size: 4em;
    background: linear-gradient(90deg, #ff0066, #ff66cc);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    animation: glow 2s infinite alternate;
}

@keyframes glow {
    from { text-shadow: 0 0 15px #ff0066; }
    to { text-shadow: 0 0 40px #ff66cc; }
}

#typewriter {
    font-size: 1.5em;
    margin-top: 30px;
    max-width: 700px;
    margin-left: auto;
    margin-right: auto;
    min-height: 100px;
}

button {
    margin-top: 50px;
    padding: 18px 40px;
    font-size: 18px;
    border: none;
    border-radius: 50px;
    background: linear-gradient(45deg, #ff0066, #ff3399);
    color: white;
    cursor: pointer;
    transition: 0.4s;
}

button:hover {
    transform: scale(1.15);
    box-shadow: 0 0 30px #ff3399;
}

.secret {
    margin-top: 30px;
    opacity: 0;
    transition: 1s;
}

.heart {
    position: fixed;
    color: red;
    animation: float 6s linear infinite;
}

@keyframes float {
    0% { transform: translateY(100vh); opacity:1; }
    100% { transform: translateY(-10vh); opacity:0; }
}

.firework {
    position: fixed;
    width: 6px;
    height: 6px;
    background: #ff66cc;
    border-radius: 50%;
    animation: explode 1s ease-out forwards;
}

@keyframes explode {
    from { transform: scale(1); opacity: 1; }
    to { transform: scale(25); opacity: 0; }
}
</style>
</head>

<body>

<div class="intro">
    Loading something special...
</div>

<div class="container">
    <h1>Shristi ❤️</h1>
    <div id="typewriter"></div>

    <button onclick="celebrate()">Will You Stay With Me?</button>

    <div class="secret" id="secretMessage">
        <p>Forever feels short with you.</p>
        <p>- From Koustav ❤️</p>
    </div>
</div>

<!-- Background Music -->
<iframe width="0" height="0"
src="https://www.youtube.com/embed/DF3XjEhJ40Y?autoplay=1&loop=1&playlist=DF3XjEhJ40Y"
frameborder="0" allow="autoplay">
</iframe>

<script>
const text = "In a chaotic world, you are my peace. In crowded rooms, you are the only one I see. This page exists for one reason — you exist.";
let i = 0;
function typeWriter() {
    if (i < text.length) {
        document.getElementById("typewriter").innerHTML += text.charAt(i);
        i++;
        setTimeout(typeWriter, 40);
    }
}
setTimeout(typeWriter, 3500);

function createHeart() {
    const heart = document.createElement("div");
    heart.className = "heart";
    heart.innerHTML = "❤️";
    heart.style.left = Math.random() * 100 + "vw";
    heart.style.fontSize = Math.random() * 20 + 15 + "px";
    document.body.appendChild(heart);
    setTimeout(() => { heart.remove(); }, 6000);
}
setInterval(createHeart, 500);

function celebrate() {
    document.getElementById("secretMessage").style.opacity = "1";
    for (let j = 0; j < 30; j++) {
        const firework = document.createElement("div");
        firework.className = "firework";
        firework.style.left = Math.random() * 100 + "vw";
        firework.style.top = Math.random() * 100 + "vh";
        document.body.appendChild(firework);
        setTimeout(() => { firework.remove(); }, 1000);
    }
}
</script>

</body>
</html>