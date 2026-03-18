<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Pocket Crane Game</title>
    <style>
        :root {
            --bg-color: #f0f2f5;
            --machine-color: #ff4757;
            --accent-color: #1e90ff;
            --gold: #ffda79;
        }

        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: var(--bg-color);
            font-family: 'Helvetica Neue', Arial, sans-serif;
            overflow: hidden;
            user-select: none;
        }

        /* ゲームコンテナ */
        #game-container {
            width: 350px;
            height: 600px;
            background: linear-gradient(180deg, #333, #111);
            border: 8px solid #444;
            border-radius: 20px;
            position: relative;
            box-shadow: 0 20px 50px rgba(0,0,0,0.5);
            display: flex;
            flex-direction: column;
        }

        /* 景品エリア（景品を表示する場所） */
        #display-area {
            flex: 1;
            position: relative;
            overflow: hidden;
            background: linear-gradient(180deg, #1a1a2e 0%, #16213e 100%);
            margin: 10px;
            border-radius: 10px;
        }

        /* クレーン（アーム） */
        #crane-rail {
            position: absolute;
            top: 0;
            left: 50px;
            width: 60px;
            height: 10px;
            background: #888;
            transition: left 0.1s linear;
            z-index: 10;
        }

        #arm-wire {
            position: absolute;
            top: 10px;
            left: 50%;
            width: 4px;
            height: 20px;
            background: #ccc;
            transform: translateX(-50%);
            transition: height 0.5s ease-in-out;
        }

        #claw {
            position: absolute;
            bottom: -20px;
            left: 50%;
            width: 40px;
            height: 20px;
            transform: translateX(-50%);
            display: flex;
            justify-content: space-between;
        }

        .claw-finger {
            width: 8px;
            height: 25px;
            background: #eee;
            border-radius: 5px;
            transition: transform 0.3s;
        }

        .claw-left { transform: rotate(20deg); }
        .claw-right { transform: rotate(-20deg); }

        .claw-closed .claw-left { transform: rotate(-20deg); }
        .claw-closed .claw-right { transform: rotate(20deg); }

        /* 景品 */
        .prize {
            position: absolute;
            bottom: 10px;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 20px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.3);
        }

        /* 操作パネル */
        #control-panel {
            height: 180px;
            background: #222;
            border-top: 4px solid #444;
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            padding: 20px;
            gap: 10px;
            border-bottom-left-radius: 12px;
            border-bottom-right-radius: 12px;
        }

        .btn {
            background: var(--machine-color);
            border: none;
            border-bottom: 5px solid #b33939;
            border-radius: 50%;
            color: white;
            font-weight: bold;
            cursor: pointer;
            display: flex;
            justify-content: center;
            align-items: center;
            transition: 0.1s;
            font-size: 14px;
        }

        .btn:active {
            transform: translateY(3px);
            border-bottom: 2px solid #b33939;
        }

        .btn-push {
            background: var(--accent-color);
            border-bottom: 5px solid #0984e3;
        }

        #score-board {
            position: absolute;
            top: 20px;
            right: 20px;
            color: var(--gold);
            font-size: 18px;
            font-weight: bold;
            text-shadow: 0 0 10px rgba(255, 218, 121, 0.5);
        }

        /* ゲット時のメッセージ */
        #message {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: #fff;
            font-size: 32px;
            font-weight: bold;
            display: none;
            pointer-events: none;
            text-shadow: 0 0 20px var(--gold);
            z-index: 100;
        }
    </style>
</head>
<body>

<div id="game-container">
    <div id="score-board">SCORE: <span id="score">0</span></div>
    
    <div id="display-area">
        <div id="message">GET!!</div>
        <div id="crane-rail">
            <div id="arm-wire">
                <div id="claw" id="claw-body">
                    <div class="claw-finger claw-left"></div>
                    <div class="claw-finger claw-right"></div>
                </div>
            </div>
        </div>
        </div>

    <div id="control-panel">
        <button class="btn" id="move-left">LEFT</button>
        <button class="btn btn-push" id="action-btn">PUSH</button>
        <button class="btn" id="move-right">RIGHT</button>
    </div>
</div>

<script>
    const rail = document.getElementById('crane-rail');
    const wire = document.getElementById('arm-wire');
    const claw = document.getElementById('claw');
    const displayArea = document.getElementById('display-area');
    const scoreElement = document.getElementById('score');
    const message = document.getElementById('message');

    let posX = 50;
    let score = 0;
    let isAction = false;
    const prizes = [];
    const prizeEmojis = ['🎁', '🧸', '💎', '🎨', '🎮', '🐱', '⭐'];

    // 景品の初期配置
    function createPrizes() {
        for (let i = 0; i < 6; i++) {
            const prize = document.createElement('div');
            prize.className = 'prize';
            prize.innerHTML = prizeEmojis[Math.floor(Math.random() * prizeEmojis.length)];
            prize.style.left = (40 + i * 50) + 'px';
            prize.style.backgroundColor = `hsl(${Math.random() * 360}, 70%, 60%)`;
            displayArea.appendChild(prize);
            prizes.push(prize);
        }
    }

    // アーム移動
    function move(dir) {
        if (isAction) return;
        posX += dir * 5;
        if (posX < 0) posX = 0;
        if (posX > 270) posX = 270;
        rail.style.left = posX + 'px';
    }

    // キャッチアクション
    async function startCatch() {
        if (isAction) return;
        isAction = true;

        // 1. 降下
        wire.style.height = '400px';
        
        await new Promise(r => setTimeout(r, 600));

        // 2. 掴む
        claw.classList.add('claw-closed');
        const caughtPrize = checkCollision();
        
        await new Promise(r => setTimeout(r, 300));

        // 3. 上昇
        if (caughtPrize) {
            caughtPrize.style.transition = 'bottom 0.5s ease-in-out';
            caughtPrize.style.bottom = '400px'; // 適当な高さへ連れて行く
        }
        wire.style.height = '20px';

        await new Promise(r => setTimeout(r, 600));

        // 4. 判定
        if (caughtPrize) {
            showGetEffect(caughtPrize);
        }

        // 5. リセット
        claw.classList.remove('claw-closed');
        isAction = false;
    }

    function checkCollision() {
        const clawRect = claw.getBoundingClientRect();
        for (let i = 0; i < prizes.length; i++) {
            const p = prizes[i];
            const pRect = p.getBoundingClientRect();
            
            // 簡易的な当たり判定
            if (Math.abs(clawRect.left - pRect.left) < 25) {
                const target = prizes.splice(i, 1)[0];
                return target;
            }
        }
        return null;
    }

    function showGetEffect(prize) {
        score += 100;
        scoreElement.innerText = score;
        message.style.display = 'block';
        prize.remove();

        setTimeout(() => {
            message.style.display = 'none';
            // 景品が減ったら補充
            if (prizes.length < 3) createPrizes();
        }, 1000);
    }

    // イベントリスナー
    document.getElementById('move-left').addEventListener('touchstart', (e) => { e.preventDefault(); moveInterval = setInterval(() => move(-1), 50); });
    document.getElementById('move-right').addEventListener('touchstart', (e) => { e.preventDefault(); moveInterval = setInterval(() => move(1), 50); });
    document.addEventListener('touchend', () => clearInterval(moveInterval));

    // PCマウス用
    let moveInterval;
    document.getElementById('move-left').onmousedown = () => moveInterval = setInterval(() => move(-1), 50);
    document.getElementById('move-right').onmousedown = () => moveInterval = setInterval(() => move(1), 50);
    window.onmouseup = () => clearInterval(moveInterval);

    document.getElementById('action-btn').onclick = startCatch;

    // 初期化
    createPrizes();
</script>

</body>
</html>
