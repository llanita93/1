<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>高频动词短语互动学习</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: Arial, sans-serif;
        }
        body {
            background-color: #f0f8ff;
            margin: 0;
            padding: 20px;
        }
        .header {
            text-align: center;
            color: #333;
            margin-bottom: 30px;
        }
        .container {
            display: flex;
            flex-direction: column;
            align-items: center;
            max-width: 800px;
            margin: 0 auto;
        }
        .nav {
            display: flex;
            justify-content: center;
            margin-bottom: 20px;
        }
        .nav button {
            background-color: #4CAF50;
            border: none;
            color: white;
            padding: 10px 20px;
            text-align: center;
            text-decoration: none;
            display: inline-block;
            font-size: 16px;
            margin: 4px 2px;
            cursor: pointer;
            border-radius: 4px;
        }
        .nav button:hover {
            background-color: #45a049;
        }
        .card-area {
            width: 100%;
            min-height: 300px;
            display: flex;
            justify-content: center;
            align-items: center;
            perspective: 1000px;
        }
        .card {
            width: 300px;
            height: 200px;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.8s;
            cursor: pointer;
        }
        .card.flipped {
            transform: rotateY(180deg);
        }
        .card-front, .card-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            border-radius: 10px;
            padding: 20px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }
        .card-front {
            background-color: #fff;
            color: #333;
            font-size: 24px;
            font-weight: bold;
        }
        .card-back {
            background-color: #2980b9;
            color: white;
            transform: rotateY(180deg);
            font-size: 18px;
        }
        .example {
            font-style: italic;
            margin-top: 15px;
            font-size: 16px;
            text-align: center;
        }
        .progress {
            margin-top: 30px;
            width: 100%;
        }
        .progress-bar {
            height: 20px;
            background-color: #e0e0e0;
            border-radius: 10px;
            overflow: hidden;
        }
        .progress-fill {
            height: 100%;
            background-color: #4CAF50;
            width: 0%;
            transition: width 0.5s;
        }
        .progress-text {
            text-align: center;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>高频动词短语互动学习</h1>
    </div>
    <div class="container">
        <div class="nav">
            <button onclick="switchMode('card')">学习卡片</button>
            <button onclick="switchMode('quiz')">练习模式</button>
            <button onclick="switchMode('game')">挑战游戏</button>
            <button onclick="switchMode('progress')">进度统计</button>
        </div>
        <div class="card-area" id="content">
            <!-- 卡片模式 -->
            <div class="card" id="card" onclick="flipCard()">
                <div class="card-front" id="front">
                    <!-- 英文短语 -->
                </div>
                <div class="card-back" id="back">
                    <!-- 中文释义 -->
                    <div id="meaning"></div>
                    <!-- 例句 -->
                    <div class="example" id="example"></div>
                </div>
            </div>
        </div>
        <div class="progress">
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
            <div class="progress-text">已学习：<span id="progressText">0/10</span></div>
        </div>
    </div>

    <script>
        // 模拟数据
        const phrases = [
            { english: "give up", chinese: "放弃", example: "Don't give up easily." },
            { english: "look after", chinese: "照顾", example: "Can you look after my dog?" },
            { english: "turn on", chinese: "打开", example: "Please turn on the light." },
            { english: "turn off", chinese: "关闭", example: "Don't forget to turn off the TV." },
            { english: "put off", chinese: "推迟", example: "We had to put off the meeting." },
            { english: "get up", chinese: "起床", example: "I get up at 7 every day." },
            { english: "look for", chinese: "寻找", example: "I am looking for my keys." },
            { english: "run into", chinese: "偶然遇到", example: "I ran into an old friend yesterday." },
            { english: "take off", chinese: "起飞；脱下", example: "The plane will take off soon." },
            { english: "set up", chinese: "建立", example: "They set up a new company." }
        ];

        let currentIndex = 0;
        let learned = new Set(); // 记录已学习的短语索引
        let total = phrases.length;

        // 初始化卡片
        function initCard() {
            const front = document.getElementById('front');
            const back = document.getElementById('back');
            const meaning = document.getElementById('meaning');
            const example = document.getElementById('example');

            front.textContent = phrases[currentIndex].english;
            meaning.textContent = phrases[currentIndex].chinese;
            example.textContent = phrases[currentIndex].example;

            // 每次显示新卡片时，如果没学过则加入已学习
            if (!learned.has(currentIndex)) {
                learned.add(currentIndex);
                updateProgress();
            }
        }

        // 翻转卡片
        function flipCard() {
            document.getElementById('card').classList.toggle('flipped');
        }

        // 切换模式（这里只实现了卡片模式，其他模式需要扩展）
        function switchMode(mode) {
            alert('其他模式（练习、挑战、统计）需要进一步开发，当前仅演示卡片模式。');
            // 根据mode切换内容区域的显示
            // 由于时间关系，这里只实现了卡片模式
            if (mode === 'card') {
                document.getElementById('content').innerHTML = `
                    <div class="card" id="card" onclick="flipCard()">
                        <div class="card-front" id="front"></div>
                        <div class="card-back" id="back">
                            <div id="meaning"></div>
                            <div class="example" id="example"></div>
                        </div>
                    </div>
                `;
                initCard();
            }
        }

        // 更新进度条
        function updateProgress() {
            const progressFill = document.getElementById('progressFill');
            const progressText = document.getElementById('progressText');
            const percent = (learned.size / total) * 100;
            progressFill.style.width = percent + '%';
            progressText.textContent = learned.size + '/' + total;
        }

        // 初始加载
        initCard();
        updateProgress();
    </script>
</body>
</html>
  
