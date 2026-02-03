<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Will You Be My Valentine?</title>
    <style>
        :root {
            --pink-bg: #ffe4e1;
            --main-red: #ff4d6d;
            --accent-pink: #ffb3c1;
        }

        body {
            font-family: 'Comic Sans MS', 'Arial', sans-serif;
            background-color: var(--pink-bg);
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
            text-align: center;
        }

        .card {
            background: white;
            padding: 2rem;
            border-radius: 20px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            max-width: 400px;
            width: 90%;
            border: 4px solid var(--accent-pink);
        }

        .hidden { display: none; }

        h1 { color: var(--main-red); }
        
        .btn-container {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin-top: 20px;
        }

        button {
            padding: 10px 25px;
            font-size: 1.1rem;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            transition: transform 0.2s;
        }

        #yesBtn { background-color: #4CAF50; color: white; }
        #noBtn { background-color: var(--main-red); color: white; }

        .gift-box {
            display: grid;
            grid-template-columns: 1fr 1fr 1fr;
            gap: 10px;
            margin-top: 20px;
        }

        .gift {
            background: var(--accent-pink);
            padding: 15px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
        }

        .gift:hover { background: var(--main-red); color: white; }
        
        .letter {
            background: #fffbe6;
            padding: 15px;
            border: 1px solid #ddd;
            font-style: italic;
            text-align: left;
        }
    </style>
</head>
<body>

    <div id="stage1" class="card">
        <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHpueG56Znd6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6Z3Z6JmVwPXYxX2ludGVybmFsX2dpZl9ieV9pZCZjdD1z/v6aOebdEG8wS83mw8u/giphy.gif" width="150">
        <h1>Hey there, Will you be my Valentine? 🌹</h1>
        <div class="btn-container">
            <button id="yesBtn" onclick="nextStage(2)">YES OF COURSE</button>
            <button id="noBtn" onmouseover="moveNoButton()">NO THANK YOU</button>
        </div>
    </div>

    <div id="stage2" class="card hidden">
        <h1>Yay, you said yes! ❤️</h1>
        <p>I made all these for you, babe:</p>
        <div class="gift-box">
            <div class="gift" onclick="showGift('rose')">Gift 1</div>
            <div class="gift" onclick="showGift('letter')">Gift 2</div>
            <div class="gift" onclick="showGift('song')">Gift 3</div>
        </div>
        <div id="giftDisplay" style="margin-top: 20px;"></div>
    </div>

    <script>
        function nextStage(stageNum) {
            document.getElementById('stage1').classList.add('hidden');
            document.getElementById('stage2').classList.remove('hidden');
        }

        // Fun interaction: Make the "No" button run away!
        function moveNoButton() {
            const btn = document.getElementById('noBtn');
            const x = Math.random() * (window.innerWidth - 100);
            const y = Math.random() * (window.innerHeight - 50);
            btn.style.position = 'absolute';
            btn.style.left = x + 'px';
            btn.style.top = y + 'px';
        }

        function showGift(type) {
            const display = document.getElementById('giftDisplay');
            if(type === 'rose') {
                display.innerHTML = "<h3>🌹 Your Rose Bouquet</h3><p>You'll forever be my only option.</p>";
            } else if(type === 'letter') {
                display.innerHTML = "<div class='letter'>To the love of my life... <br> You make every day brighter. I'm so lucky to have you. <br> Forever yours.</div>";
            } else if(type === 'song') {
                display.innerHTML = "<h3>🎵 A Song for You</h3><p>Check your Spotify! (Or insert QR code image here)</p>";
            }
        }
    </script>
</body>
</html>
