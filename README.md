<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Petualangan Menjaga Lingkungan Sekolah</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            min-height: 100vh;
            background: linear-gradient(145deg, #1a5f2a 0%, #0e3a1a 100%);
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Poppins', 'Segoe UI', system-ui, -apple-system, sans-serif;
            padding: 20px;
            margin: 0;
        }

        /* Container utama */
        .game-container {
            background: rgba(46, 34, 21, 0.25);
            border-radius: 64px;
            padding: 20px;
            backdrop-filter: blur(4px);
            box-shadow: 0 25px 40px rgba(0, 0, 0, 0.3), inset 0 1px 2px rgba(255, 255, 255, 0.2);
        }

        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 32px;
            box-shadow: 0 20px 35px rgba(0, 0, 0, 0.4), inset 0 0 0 2px rgba(255, 255, 255, 0.2);
            cursor: pointer;
            background: #d9f0c5;
            width: 100%;
            height: auto;
        }

        /* Panel informasi modern */
        .info-panel {
            display: flex;
            justify-content: space-between;
            align-items: center;
            background: rgba(0, 0, 0, 0.65);
            backdrop-filter: blur(12px);
            border-radius: 60px;
            padding: 12px 24px;
            margin-bottom: 20px;
            color: white;
            font-weight: bold;
            gap: 20px;
            flex-wrap: wrap;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
            border: 1px solid rgba(255, 215, 150, 0.4);
        }

        .stat {
            background: #2c2e3a;
            padding: 6px 20px;
            border-radius: 40px;
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.2rem;
            letter-spacing: 1px;
            box-shadow: inset 0 1px 3px rgba(0,0,0,0.3), 0 2px 4px rgba(255,255,200,0.1);
        }

        .stat span:first-child {
            font-weight: 400;
            opacity: 0.8;
        }

        .stat span:last-child {
            font-weight: 800;
            font-size: 1.5rem;
            color: #ffd966;
        }

        .score-box { background: #1f3b2c; }
        .lives-box { background: #5e2a2a; }
        .level-box { background: #2a4b6e; }

        /* Tombol gaya modern */
        .button-group {
            display: flex;
            gap: 16px;
            justify-content: center;
            margin-top: 20px;
            flex-wrap: wrap;
        }

        .btn {
            background: linear-gradient(135deg, #ffd966, #ffb347);
            border: none;
            padding: 12px 28px;
            font-size: 1rem;
            font-weight: bold;
            font-family: inherit;
            border-radius: 50px;
            color: #2c3e2f;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 6px 0 #a45d1a;
            letter-spacing: 1px;
        }

        .btn:active {
            transform: translateY(2px);
            box-shadow: 0 3px 0 #a45d1a;
        }

        .btn-restart {
            background: linear-gradient(135deg, #70e0b0, #3ba86a);
            box-shadow: 0 6px 0 #1b5e3a;
            color: white;
        }

        /* layar menu / overlay */
        .overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.75);
            backdrop-filter: blur(8px);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
            transition: all 0.3s ease;
        }

        .menu-card {
            background: #fef7e0;
            max-width: 420px;
            width: 85%;
            border-radius: 60px;
            padding: 30px 20px;
            text-align: center;
            box-shadow: 0 30px 40px rgba(0, 0, 0, 0.4);
            border: 2px solid #ffd966;
            animation: fadeUp 0.4s cubic-bezier(0.2, 0.9, 0.4, 1.1);
        }

        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .menu-card h1 {
            color: #2b6e3c;
            font-size: 2rem;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .menu-card p {
            color: #2c3e2f;
            background: #e9f5e3;
            padding: 15px;
            border-radius: 40px;
            margin: 15px 0;
            text-align: left;
            font-weight: 500;
        }

        .instruction {
            background: #fff3cf;
            font-size: 0.9rem;
        }

        button {
            background: #ffb74d;
            border: none;
            padding: 12px 20px;
            border-radius: 40px;
            font-weight: bold;
            font-size: 1.1rem;
            margin: 5px 8px;
            cursor: pointer;
            transition: 0.2s;
            font-family: inherit;
        }

        button:hover {
            background: #ffa01e;
            transform: scale(0.97);
        }

        /* Responsive */
        @media (max-width: 650px) {
            .info-panel { padding: 8px 18px; }
            .stat { padding: 4px 12px; font-size: 0.9rem; }
            .stat span:last-child { font-size: 1.2rem; }
            .btn { padding: 8px 20px; font-size: 0.9rem; }
        }
    </style>
</head>
<body>
<div class="game-container">
    <div class="info-panel">
        <div class="stat score-box"><span>🗑️ POIN</span><span id="scoreValue">0</span></div>
        <div class="stat lives-box"><span>❤️ NYAWA</span><span id="livesValue">3</span></div>
        <div class="stat level-box"><span>⭐ LEVEL</span><span id="levelValue">1</span></div>
    </div>
    <canvas id="gameCanvas" width="900" height="550" style="width:100%; height:auto; max-width:900px; aspect-ratio:900/550"></canvas>
    <div class="button-group">
        <button class="btn" id="restartButton">🔄 RESTART</button>
        <button class="btn btn-restart" id="menuButton">🏠 MENU UTAMA</button>
    </div>
</div>

<!-- Overlay Menu Awal & Game Over dll -->
<div id="menuOverlay" class="overlay">
    <div class="menu-card">
        <h1>🌿 PETUALANGAN LINGKUNGAN SEKOLAH 🏫</h1>
        <p>Kumpulkan sampah organik & anorganik 🗑️, hindari bola kotor & tumpahan lem ✋!<br>
        ⭐ SETIAP LEVEL: kecepatan bertambah & rintangan lebih padat.<br>
        🎮 Gunakan <strong>← →</strong> atau <strong>Geser Kiri/Kanan</strong> (mobile) untuk menggerakkan pahlawan.</p>
        <div class="instruction">
            🧹 +10 poin per sampah &nbsp;&nbsp;|&nbsp;&nbsp; 💔 Rintangan = -1 nyawa <br>
            🏆 Skor 150 poin = Menang! &nbsp;|&nbsp; Nyawa habis = Game Over.
        </div>
        <div style="margin-top: 25px;">
            <button id="startGameBtn">🚀 MULAI PETUALANGAN 🚀</button>
        </div>
    </div>
</div>

<script>
    (function(){
        // ---------- DOM Elements ----------
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const scoreSpan = document.getElementById('scoreValue');
        const livesSpan = document.getElementById('livesValue');
        const levelSpan = document.getElementById('levelValue');
        const restartBtn = document.getElementById('restartButton');
        const menuBtn = document.getElementById('menuButton');
        const menuOverlay = document.getElementById('menuOverlay');
        const startGameBtn = document.getElementById('startGameBtn');
        
        // ---------- Game Constants & Variables ----------
        let gameRunning = false;
        let animationId = null;
        let gameLoopPaused = false;
        
        // Player
        const PLAYER_WIDTH = 48;
        const PLAYER_HEIGHT = 48;
        let player = {
            x: canvas.width/2 - PLAYER_WIDTH/2,
            y: canvas.height - 80,
            width: PLAYER_WIDTH,
            height: PLAYER_HEIGHT,
            speed: 7
        };
        
        // Dynamic game state
        let score = 0;
        let lives = 3;
        let currentLevel = 1;
        
        // Objects pools
        let trashItems = [];     // sampah (positif)
        let obstacles = [];      // rintangan (negatif)
        
        // Level difficulty parameters
        let baseTrashSpeed = 2.2;
        let baseObstacleSpeed = 2.5;
        let trashSpawnRate = 45;    // frames antara spawn sampah
        let obstacleSpawnRate = 55;  // frames antara spawn rintangan
        let frameCounter = 0;
        
        // Max values untuk scaling (spawn makin cepat)
        let levelUpTrigger = false; // untuk efek visual
        
        // Win condition: target skor 150
        const WIN_SCORE = 150;
        
        // --- Efek suara (dengan Web Audio API tanpa file eksternal) ---
        let audioCtx = null;
        function initAudio() {
            if(audioCtx) return;
            try {
                audioCtx = new (window.AudioContext || window.webkitAudioContext)();
            } catch(e) { console.log("Web Audio tidak didukung"); }
        }
        
        function playBeep(type) {
            if(!audioCtx) initAudio();
            if(!audioCtx) return;
            // resume jika suspended (kebijakan browser)
            if(audioCtx.state === 'suspended') {
                audioCtx.resume().then(() => { playSoundEffect(type); });
            } else {
                playSoundEffect(type);
            }
        }
        
        function playSoundEffect(type) {
            if(!audioCtx) return;
            const now = audioCtx.currentTime;
            const oscillator = audioCtx.createOscillator();
            const gain = audioCtx.createGain();
            oscillator.connect(gain);
            gain.connect(audioCtx.destination);
            oscillator.type = 'sine';
            gain.gain.setValueAtTime(0.2, now);
            gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.4);
            if(type === 'collect') {
                oscillator.frequency.setValueAtTime(880, now);
                oscillator.frequency.exponentialRampToValueAtTime(600, now + 0.2);
            } else if(type === 'hurt') {
                oscillator.frequency.setValueAtTime(320, now);
                oscillator.frequency.exponentialRampToValueAtTime(200, now + 0.3);
                gain.gain.setValueAtTime(0.35, now);
            } else if(type === 'levelup') {
                oscillator.frequency.setValueAtTime(523.25, now);
                oscillator.frequency.exponentialRampToValueAtTime(783.99, now + 0.2);
                gain.gain.setValueAtTime(0.25, now);
            } else if(type === 'win') {
                oscillator.frequency.setValueAtTime(659.25, now);
                oscillator.frequency.setValueAtTime(880, now+0.15);
                oscillator.frequency.setValueAtTime(1046.5, now+0.3);
                gain.gain.setValueAtTime(0.3, now);
            } else if(type === 'gameover') {
                oscillator.frequency.setValueAtTime(220, now);
                oscillator.frequency.exponentialRampToValueAtTime(110, now+0.5);
                gain.gain.setValueAtTime(0.4, now);
            }
            oscillator.start();
            oscillator.stop(now + 0.45);
        }
        
        // ----- Fungsi reset game -----
        function resetGameState() {
            score = 0;
            lives = 3;
            currentLevel = 1;
            trashItems = [];
            obstacles = [];
            frameCounter = 0;
            updateUI();
            // set base difficulty level 1
            applyLevelDifficulty(1);
            // reset player posisi
            player.x = canvas.width/2 - PLAYER_WIDTH/2;
            player.y = canvas.height - 80;
            // jaga batas
            clampPlayer();
            gameRunning = true;
            gameLoopPaused = false;
            if(animationId) cancelAnimationFrame(animationId);
            animationId = requestAnimationFrame(gameUpdate);
        }
        
        // Terapkan parameter sesuai level (kecepatan + spawn rate)
        function applyLevelDifficulty(level) {
            // Semakin tinggi level, makin cepat spawn & kecepatan
            let speedMulti = 1 + (level-1) * 0.35;
            let spawnFaster = Math.max(18, 45 - (level-1)*5);
            let obstacleFaster = Math.max(25, 55 - (level-1)*6);
            baseTrashSpeed = 2.0 + (level-1)*0.7;
            baseObstacleSpeed = 2.3 + (level-1)*0.8;
            trashSpawnRate = Math.floor(spawnFaster);
            obstacleSpawnRate = Math.floor(obstacleFaster);
            // batas minimal kecepatan tidak gila
            if(baseTrashSpeed > 6.5) baseTrashSpeed = 6.5;
            if(baseObstacleSpeed > 7) baseObstacleSpeed = 7;
            if(trashSpawnRate < 18) trashSpawnRate = 18;
            if(obstacleSpawnRate < 22) obstacleSpawnRate = 22;
        }
        
        // Naik level berdasarkan skor ( setiap 40 poin? fleksibel )
        function checkLevelUpByScore() {
            let newLevel = 1;
            if(score >= 120) newLevel = 4;
            else if(score >= 80) newLevel = 3;
            else if(score >= 40) newLevel = 2;
            else newLevel = 1;
            if(newLevel !== currentLevel) {
                currentLevel = newLevel;
                applyLevelDifficulty(currentLevel);
                updateUI();
                playBeep('levelup');
                // efek kilat visual (sedikit getaran canvas)
                canvas.style.transform = 'scale(0.99)';
                setTimeout(() => { canvas.style.transform = ''; }, 150);
            }
        }
        
        function updateUI() {
            scoreSpan.innerText = score;
            livesSpan.innerText = lives;
            levelSpan.innerText = currentLevel;
        }
        
        function clampPlayer() {
            if(player.x < 5) player.x = 5;
            if(player.x + PLAYER_WIDTH > canvas.width - 5) player.x = canvas.width - PLAYER_WIDTH - 5;
        }
        
        // Spawn item
        function spawnTrash() {
            let jenis = Math.random() > 0.5 ? '🍌' : '🥤';  // sampah organik & anorganik
            trashItems.push({
                x: 20 + Math.random() * (canvas.width - 60),
                y: -30,
                width: 32,
                height: 32,
                type: 'trash',
                icon: jenis,
                speed: baseTrashSpeed + Math.random() * 1.2
            });
        }
        
        function spawnObstacle() {
            let obsType = Math.random() > 0.6 ? '💣' : '🧪';
            obstacles.push({
                x: 15 + Math.random() * (canvas.width - 50),
                y: -35,
                width: 36,
                height: 36,
                type: 'obstacle',
                icon: obsType,
                speed: baseObstacleSpeed + Math.random() * 1.0
            });
        }
        
        // update posisi dan collision detection
        function updateObjects() {
            // Update sampah
            for(let i=0; i<trashItems.length; i++) {
                let t = trashItems[i];
                t.y += t.speed;
                // collision dengan player
                if(t.y + t.height > player.y && t.y < player.y+PLAYER_HEIGHT &&
                   t.x + t.width > player.x && t.x < player.x+PLAYER_WIDTH) {
                    // collect sampah
                    score += 10;
                    updateUI();
                    playBeep('collect');
                    trashItems.splice(i,1);
                    i--;
                    // cek kemenangan
                    if(score >= WIN_SCORE && gameRunning) {
                        gameWin();
                    }
                    checkLevelUpByScore();
                    continue;
                }
                // batas bawah hapus
                if(t.y > canvas.height + 100) {
                    trashItems.splice(i,1);
                    i--;
                }
            }
            
            // Update rintangan
            for(let i=0; i<obstacles.length; i++) {
                let obs = obstacles[i];
                obs.y += obs.speed;
                if(obs.y + obs.height > player.y && obs.y < player.y+PLAYER_HEIGHT &&
                   obs.x + obs.width > player.x && obs.x < player.x+PLAYER_WIDTH) {
                    // kena rintangan
                    lives--;
                    updateUI();
                    playBeep('hurt');
                    obstacles.splice(i,1);
                    i--;
                    if(lives <= 0) {
                        gameOver();
                        return false;
                    }
                    // efek knockback kecil (opsional)
                    continue;
                }
                if(obs.y > canvas.height + 100) {
                    obstacles.splice(i,1);
                    i--;
                }
            }
            return true;
        }
        
        // Spawner berdasarkan frameCounter
        function handleSpawning() {
            frameCounter++;
            if(frameCounter % trashSpawnRate === 0) {
                spawnTrash();
                // kadang spawn 2 sampah serempak (ramah)
                if(currentLevel >= 3 && Math.random()<0.3) spawnTrash();
            }
            if(frameCounter % obstacleSpawnRate === 0) {
                spawnObstacle();
                if(currentLevel >= 2 && Math.random()<0.25) spawnObstacle();
            }
        }
        
        // ----- GAME OVER & WIN HANDLER -----
        function gameOver() {
            if(!gameRunning) return;
            gameRunning = false;
            cancelAnimationFrame(animationId);
            showMessageOverlay("GAME OVER", "💀 Sayang sekali, sekolah butuh pahlawan! 💀", "Coba Lagi");
        }
        
        function gameWin() {
            if(!gameRunning) return;
            gameRunning = false;
            cancelAnimationFrame(animationId);
            playBeep('win');
            showMessageOverlay("SELAMAT ANDA MENANG!", "🏆 Sekolah bersih & hijau! Skor akhir: "+score+" 🎉", "Main Lagi");
        }
        
        function showMessageOverlay(title, message, buttonText) {
            // gunakan overlay yang sama namun ubah konten dinamis
            const card = menuOverlay.querySelector('.menu-card');
            card.innerHTML = `
                <h1>${title} 🌟</h1>
                <p style="font-size:1.2rem; text-align:center;">${message}</p>
                <div class="instruction" style="margin:10px 0;">Skor: ${score}  |  Level: ${currentLevel}</div>
                <div style="margin-top:20px;">
                    <button id="restartGameOverBtn">${buttonText}</button>
                    <button id="backMenuGameOverBtn">🏠 Menu Utama</button>
                </div>
            `;
            const restartGameBtn = document.getElementById('restartGameOverBtn');
            const backMenuBtn = document.getElementById('backMenuGameOverBtn');
            const newRestart = () => { hideMenuOverlay(); resetGameState(); };
            const newBack = () => { hideMenuOverlay(); showStartMenu(); };
            if(restartGameBtn) restartGameBtn.onclick = () => { newRestart(); };
            if(backMenuBtn) backMenuBtn.onclick = () => { newBack(); };
            menuOverlay.style.display = 'flex';
        }
        
        function hideMenuOverlay() {
            menuOverlay.style.display = 'none';
        }
        
        function showStartMenu() {
            if(animationId) cancelAnimationFrame(animationId);
            gameRunning = false;
            const card = menuOverlay.querySelector('.menu-card');
            card.innerHTML = `
                <h1>🌿 PETUALANGAN LINGKUNGAN SEKOLAH 🏫</h1>
                <p>Kumpulkan sampah 🗑️, hindari rintangan!<br>
                ⭐ Setiap level kecepatan & rintangan naik.<br>
                🎮 ← → atau geser (mobile) untuk bergerak.</p>
                <div class="instruction">
                    🧹 +10 poin &nbsp;| 💔 Rintangan -1 nyawa<br>
                    🏆 150 poin = MENANG!
                </div>
                <div style="margin-top: 25px;">
                    <button id="startGameBtn">🚀 MULAI PETUALANGAN 🚀</button>
                </div>
            `;
            const newStartBtn = card.querySelector('#startGameBtn');
            newStartBtn.onclick = () => {
                hideMenuOverlay();
                resetGameState();
            };
            menuOverlay.style.display = 'flex';
        }
        
        // ----- Gambar semua elemen dengan Canvas (modern & menarik) -----
        function draw() {
            if(!ctx) return;
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            // Background sekolah yang cerah
            const grad = ctx.createLinearGradient(0,0,0,canvas.height);
            grad.addColorStop(0, "#bde5a8");
            grad.addColorStop(1, "#9fd07a");
            ctx.fillStyle = grad;
            ctx.fillRect(0,0,canvas.width,canvas.height);
            // rumput & lapangan
            ctx.fillStyle = "#86bf4c";
            for(let i=0;i<12;i++) {
                ctx.beginPath();
                ctx.moveTo(i*80, canvas.height-60);
                ctx.lineTo(i*80+40, canvas.height-90);
                ctx.lineTo(i*80+80, canvas.height-60);
                ctx.fill();
            }
            ctx.fillStyle = "#c9a87b";
            ctx.fillRect(0, canvas.height-42, canvas.width, 42);
            ctx.fillStyle = "#d4b48c";
            for(let i=0;i<20;i++) {
                ctx.fillRect(i*50, canvas.height-48, 25, 8);
            }
            
            // gambar sampah
            for(let t of trashItems) {
                ctx.font = `${t.width}px "Segoe UI Emoji"`;
                ctx.fillStyle = "#5a3e1f";
                ctx.shadowBlur = 4;
                ctx.fillText(t.icon, t.x, t.y + t.height-8);
                ctx.fillStyle = "#fff3cf";
                ctx.font = "bold 12px monospace";
                ctx.fillText("+10", t.x+4, t.y-2);
            }
            // rintangan
            for(let o of obstacles) {
                ctx.font = `${o.width}px "Segoe UI Emoji"`;
                ctx.fillStyle = "#a1220a";
                ctx.fillText(o.icon, o.x, o.y+o.height-6);
                ctx.fillStyle = "#ff8855";
                ctx.font = "bold 10px monospace";
                ctx.fillText("!", o.x+12, o.y-2);
            }
            // Player (pahlawan kebersihan)
            ctx.shadowBlur = 8;
            ctx.fillStyle = "#3b9eff";
            ctx.beginPath();
            ctx.roundRect(player.x, player.y, PLAYER_WIDTH, PLAYER_HEIGHT, 16);
            ctx.fill();
            ctx.fillStyle = "#ffdb7e";
            ctx.beginPath();
            ctx.arc(player.x+PLAYER_WIDTH/2, player.y+12, 14, 0, Math.PI*2);
            ctx.fill();
            ctx.fillStyle = "#2d2b2a";
            ctx.font = "32px 'Segoe UI Emoji'";
            ctx.fillText("🧹", player.x+8, player.y+38);
            ctx.fillStyle = "white";
            ctx.font = "bold 14px Poppins";
            ctx.fillText("Eco", player.x+12, player.y+22);
            ctx.shadowBlur = 0;
            // efek level naik indicator
            if(levelUpTrigger) { }
            ctx.fillStyle = "#ffffffcc";
            ctx.font = "bold 20px Poppins";
            ctx.shadowBlur = 0;
        }
        
        // helper roundRect
        if (!CanvasRenderingContext2D.prototype.roundRect) {
            CanvasRenderingContext2D.prototype.roundRect = function(x, y, w, h, r) {
                if (w < 2 * r) r = w / 2;
                if (h < 2 * r) r = h / 2;
                this.moveTo(x+r, y);
                this.lineTo(x+w-r, y);
                this.quadraticCurveTo(x+w, y, x+w, y+r);
                this.lineTo(x+w, y+h-r);
                this.quadraticCurveTo(x+w, y+h, x+w-r, y+h);
                this.lineTo(x+r, y+h);
                this.quadraticCurveTo(x, y+h, x, y+h-r);
                this.lineTo(x, y+r);
                this.quadraticCurveTo(x, y, x+r, y);
                return this;
            };
        }
        
        // Kontrol gerak (keyboard + touch untuk mobile)
        let leftPressed = false, rightPressed = false;
        function handleInput() {
            if(!gameRunning) return;
            let move = 0;
            if(leftPressed) move = -1;
            if(rightPressed) move = 1;
            player.x += move * player.speed;
            clampPlayer();
        }
        
        // Event listener
        function initControls() {
            window.addEventListener('keydown', (e) => {
                if(e.key === 'ArrowLeft') { leftPressed = true; e.preventDefault(); }
                if(e.key === 'ArrowRight') { rightPressed = true; e.preventDefault(); }
            });
            window.addEventListener('keyup', (e) => {
                if(e.key === 'ArrowLeft') leftPressed = false;
                if(e.key === 'ArrowRight') rightPressed = false;
            });
            // Touch / mouse drag untuk mobile
            let touchStartX = null;
            canvas.addEventListener('touchstart', (e) => {
                e.preventDefault();
                touchStartX = e.touches[0].clientX;
            });
            canvas.addEventListener('touchmove', (e) => {
                if(touchStartX !== null && gameRunning) {
                    let deltaX = e.touches[0].clientX - touchStartX;
                    player.x += deltaX * 0.8;
                    clampPlayer();
                    touchStartX = e.touches[0].clientX;
                }
                e.preventDefault();
            });
            canvas.addEventListener('touchend', () => { touchStartX = null; });
            // mouse move untuk desktop
            canvas.addEventListener('mousemove', (e) => {
                if(gameRunning && e.buttons === 1) {
                    let rect = canvas.getBoundingClientRect();
                    let scaleX = canvas.width / rect.width;
                    let mouseX = (e.clientX - rect.left) * scaleX;
                    player.x = mouseX - PLAYER_WIDTH/2;
                    clampPlayer();
                }
            });
        }
        
        // Game loop utama
        function gameUpdate() {
            if(!gameRunning) return;
            handleInput();
            let continueGame = updateObjects();
            if(!continueGame || !gameRunning) {
                if(!gameRunning) return;
            }
            handleSpawning();
            draw();
            animationId = requestAnimationFrame(gameUpdate);
        }
        
        // restart & menu action
        restartBtn.onclick = () => {
            if(animationId) cancelAnimationFrame(animationId);
            resetGameState();
            hideMenuOverlay();
        };
        menuBtn.onclick = () => {
            if(animationId) cancelAnimationFrame(animationId);
            gameRunning = false;
            showStartMenu();
        };
        startGameBtn.onclick = () => {
            hideMenuOverlay();
            resetGameState();
        };
        
        // inisialisasi
        initControls();
        // tampilkan menu awal
        showStartMenu();
        // siapkan canvas ukuran
        function resizeCanvasLogic() {}
        window.addEventListener('resize', () => {});
        // Preload audio init diam
        document.body.addEventListener('click', () => { if(audioCtx && audioCtx.state === 'suspended') audioCtx.resume(); });
    })();
</script>
</body>
</html>
