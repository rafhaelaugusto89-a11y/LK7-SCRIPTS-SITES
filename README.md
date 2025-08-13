# LK7-SCRIPTS-SITES




<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>LK7 Scripts</title>
<style>
    body {
        margin: 0;
        font-family: Arial, sans-serif;
        color: white;
        text-align: center;
        overflow: hidden;
        background-color: black; /* Fundo preto */
    }
    canvas {
        position: fixed;
        top: 0;
        left: 0;
        z-index: -1;
    }
    .container {
        position: relative;
        top: 40vh;
    }
    button {
        padding: 15px 30px;
        font-size: 20px;
        background: #222;
        color: white;
        border: none;
        border-radius: 8px;
        cursor: pointer;
        transition: background 0.3s;
    }
    button:disabled {
        background: gray;
        cursor: not-allowed;
    }
    button:hover:enabled {
        background: #444;
    }
    #scriptBox {
        display: none;
        margin-top: 20px;
        background: #111;
        padding: 15px;
        border-radius: 8px;
        width: 80%;
        margin-left: auto;
        margin-right: auto;
        font-family: monospace;
    }
</style>
</head>
<body>

<canvas id="stars"></canvas>

<div class="container" id="page1">
    <button onclick="goToPage2()">LK7 SCRIPTS</button>
</div>

<div class="container" id="page2" style="display:none;">
    <button id="countBtn" disabled>GET ACCESS 00:10</button>
    <div id="scriptBox">
        <p id="scriptText">loadstring(game:HttpGet("https://pastebin.com/raw/rf4N6ZLn"))()</p>
        <button onclick="copyScript()">Copiar Script</button>
    </div>
</div>

<script>
    // Fundo animado de estrelas
    const canvas = document.getElementById("stars");
    const ctx = canvas.getContext("2d");
    let stars = [];

    function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        createStars();
    }

    function createStars() {
        stars = [];
        for (let i = 0; i < 200; i++) {
            stars.push({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                size: Math.random() * 2,
                speed: Math.random() * 0.5
            });
        }
    }

    function drawStars() {
        ctx.fillStyle = "black";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = "white";
        stars.forEach(star => {
            ctx.beginPath();
            ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
            ctx.fill();
        });
    }

    function moveStars() {
        stars.forEach(star => {
            star.y += star.speed;
            if (star.y > canvas.height) {
                star.x = Math.random() * canvas.width;
                star.y = 0;
            }
        });
    }

    function animateStars() {
        drawStars();
        moveStars();
        requestAnimationFrame(animateStars);
    }

    window.addEventListener("resize", resizeCanvas);
    resizeCanvas();
    animateStars();

    // Sistema de páginas
    function goToPage2() {
        document.getElementById("page1").style.display = "none";
        document.getElementById("page2").style.display = "block";
        startCountdown();
    }

    // Contagem regressiva
    function startCountdown() {
        let time = 10;
        const btn = document.getElementById("countBtn");
        btn.disabled = true;
        btn.innerText = `GET ACCESS 00:${time < 10 ? '0' + time : time}`;
        
        const timer = setInterval(() => {
            time--;
            btn.innerText = `GET ACCESS 00:${time < 10 ? '0' + time : time}`;
            if (time <= 0) {
                clearInterval(timer);
                btn.disabled = false;
                btn.innerText = "GET ACCESS";
                btn.onclick = () => {
                    document.getElementById("scriptBox").style.display = "block";
                };
            }
        }, 1000);
    }

    // Copiar script
    function copyScript() {
        const scriptText = document.getElementById("scriptText").innerText;
        navigator.clipboard.writeText(scriptText).then(() => {
            alert("Script copiado!");
        });
    }
</script>

</body>
</html>
