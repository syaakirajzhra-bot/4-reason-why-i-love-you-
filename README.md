<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>4 Reasons Why I Love You</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <!-- Background Music -->
    <audio id="bgMusic" src="assets/ilysb-lany.mp3" loop></audio>

    <!-- Music Button -->
    <button class="music-btn" onclick="toggleMusic()">🎵 Play Music</button>

    <div class="container">
        <h1>4 Reasons Why I Love You 💌</h1>

        <div class="card">
            <h2>1. You Make Me Feel Safe</h2>
            <p>Being with you feels calm, warm, and comforting — like home.</p>
        </div>

        <div class="card">
            <h2>2. You Understand Me</h2>
            <p>You listen to me, even when I can’t explain things properly.</p>
        </div>

        <div class="card">
            <h2>3. You Make Me Smile</h2>
            <p>No matter how bad my day is, you always make it better.</p>
        </div>

        <div class="card">
            <h2>4. Just Being You</h2>
            <p>I don’t love a perfect version of you, I love you as you are.</p>
        </div>

        <footer>
            <p>Made with love 💙</p>
        </footer>
    </div>

    <script src="script.js"></script>
</body>
</html>

body {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
    background: url("assets/background.jpg") no-repeat center center/cover;
    min-height: 100vh;
}

.container {
    background: rgba(0, 0, 0, 0.65);
    color: white;
    max-width: 600px;
    margin: 40px auto;
    padding: 30px;
    border-radius: 18px;
}

h1 {
    text-align: center;
    margin-bottom: 30px;
}

.card {
    background: rgba(255, 255, 255, 0.15);
    padding: 20px;
    border-radius: 14px;
    margin-bottom: 20px;
}

.card h2 {
    margin-top: 0;
    color: #ffd1e8;
}

footer {
    text-align: center;
    margin-top: 30px;
    font-size: 14px;
    opacity: 0.8;
}

/* Music Button */
.music-btn {
    position: fixed;
    bottom: 20px;
    right: 20px;
    padding: 12px 18px;
    border: none;
    border-radius: 30px;
    background-color: #ff8fb1;
    color: white;
    font-size: 14px;
    cursor: pointer;
    box-shadow: 0 4px 10px rgba(0,0,0,0.3);
}

.music-btn:hover {
    background-color: #ff5c8a;
}

const music = document.getElementById("bgMusic");
const btn = document.querySelector(".music-btn");

function toggleMusic() {
    if (music.paused) {
        music.play();
        btn.textContent = "⏸ Pause Music";
    } else {
        music.pause();
        btn.textContent = "🎵 Play Music";
    }
}

// Auto play after first click anywhere
document.addEventListener("click", () => {
    if (music.paused) {
        music.play();
        btn.textContent = "⏸ Pause Music";
    }
}, { once: true });

# 4 Reasons Why I Love You 💌

A simple romantic website with background music (ILYSB - LANY).

## Features
- 4 love reasons cards
- Aesthetic design
- Background music with play/pause button

## How to Use
1. Upload your own `ilysb-lany.mp3` into the assets folder
2. Open `index.html` in browser
3. Enjoy 💙

Made with love.
