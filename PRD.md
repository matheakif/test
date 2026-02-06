# 贪吃蛇游戏增强版 - 完整代码实现

以下是基于PRD文档的完整HTML文件代码：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>贪吃蛇游戏增强版</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: #fff;
            padding: 20px;
            overflow-x: hidden;
        }
        
        .header {
            text-align: center;
            margin-bottom: 20px;
            width: 100%;
            max-width: 1000px;
        }
        
        h1 {
            font-size: 3rem;
            margin-bottom: 10px;
            background: linear-gradient(to right, #00b4db, #0083b0);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        }
        
        .subtitle {
            color: #a0a0c0;
            font-size: 1.1rem;
            margin-bottom: 20px;
        }
        
        .game-container {
            display: grid;
            grid-template-columns: 1fr;
            gap: 20px;
            width: 100%;
            max-width: 1000px;
        }
        
        @media (min-width: 1024px) {
            .game-container {
                grid-template-columns: 350px 1fr;
                grid-template-rows: auto auto;
            }
            
            .game-canvas-container {
                grid-row: span 2;
            }
        }
        
        @media (min-width: 768px) and (max-width: 1023px) {
            .game-container {
                grid-template-columns: 1fr;
            }
        }
        
        .game-info {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 20px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        }
        
        .score-container {
            display: flex;
            justify-content: space-between;
            margin-bottom: 15px;
        }
        
        .score-box {
            text-align: center;
            flex: 1;
            padding: 10px;
        }
        
        .score-title {
            font-size: 1rem;
            color: #a0a0c0;
            margin-bottom: 5px;
        }
        
        .score-value {
            font-size: 2.5rem;
            font-weight: bold;
            color: #4dffea;
        }
        
        .game-controls {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 10px;
            margin-top: 15px;
        }
        
        .control-btn {
            background: linear-gradient(to right, #00b4db, #0083b0);
            border: none;
            border-radius: 10px;
            color: white;
            padding: 12px 15px;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .control-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 180, 219, 0.4);
        }
        
        .control-btn:active {
            transform: translateY(0);
        }
        
        #pauseBtn {
            background: linear-gradient(to right, #ff9a00, #ff6a00);
        }
        
        #restartBtn {
            background: linear-gradient(to right, #00db7f, #00b36b);
        }
        
        #settingsBtn {
            background: linear-gradient(to right, #9d4edd, #7b2cbf);
        }
        
        .game-canvas-container {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 15px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            display: flex;
            justify-content: center;
            align-items: center;
        }
        
        #gameCanvas {
            border-radius: 10px;
            background-color: #0f3460;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            display: block;
            max-width: 100%;
        }
        
        .mobile-controls-container {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 20px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
        }
        
        .mobile-controls {
            display: none;
            grid-template-columns: 1fr 1fr 1fr;
            grid-template-rows: 1fr 1fr;
            gap: 15px;
            margin-top: 10px;
        }
        
        @media (max-width: 767px) {
            .mobile-controls {
                display: grid;
            }
            
            h1 {
                font-size: 2.2rem;
            }
            
            .game-controls {
                grid-template-columns: repeat(2, 1fr);
            }
        }
        
        @media (min-width: 768px) and (orientation: landscape) {
            .mobile-controls {
                display: grid;
            }
        }
        
        .wasd-btn {
            background: rgba(255, 255, 255, 0.15);
            border: 2px solid rgba(255, 255, 255, 0.3);
            border-radius: 12px;
            color: white;
            font-size: 1.8rem;
            font-weight: bold;
            height: 70px;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s;
            user-select: none;
        }
        
        .wasd-btn:active {
            background: rgba(0, 180, 219, 0.5);
            transform: scale(0.95);
        }
        
        .wasd-btn.w {
            grid-column: 2;
            grid-row: 1;
        }
        
        .wasd-btn.s {
            grid-column: 2;
            grid-row: 2;
        }
        
        .wasd-btn.a {
            grid-column: 1;
            grid-row: 2;
        }
        
        .wasd-btn.d {
            grid-column: 3;
            grid-row: 2;
        }
        
        .settings-panel {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 15px;
            padding: 20px;
            backdrop-filter: blur(10px);
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
            margin-top: 20px;
            display: none;
        }
        
        .settings-panel.active {
            display: block;
        }
        
        .settings-section {
            margin-bottom: 20px;
        }
        
        .settings-title {
            color: #4dffea;
            font-size: 1.3rem;
            margin-bottom: 10px;
            padding-bottom: 5px;
            border-bottom: 2px solid rgba(255, 255, 255, 0.1);
        }
        
        .settings-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 15px;
        }
        
        .setting-item {
            display: flex;
            flex-direction: column;
            gap: 8px;
        }
        
        .setting-label {
            color: #d0d0f0;
            font-size: 0.95rem;
        }
        
        .skin-selector {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }
        
        .skin-option {
            width: 60px;
            height: 60px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            border: 3px solid transparent;
            overflow: hidden;
            position: relative;
        }
        
        .skin-option:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }
        
        .skin-option.active {
            border-color: #4dffea;
            box-shadow: 0 0 15px rgba(77, 255, 234, 0.5);
        }
        
        .skin-preview {
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }
        
        .game-status {
            font-size: 1.2rem;
            text-align: center;
            margin-top: 10px;
            min-height: 30px;
            color: #ff9a00;
            font-weight: bold;
            padding: 10px;
            border-radius: 8px;
            background: rgba(255, 255, 255, 0.05);
        }
        
        .keyboard-hint {
            display: flex;
            justify-content: center;
            gap: 10px;
            margin-top: 15px;
            flex-wrap: wrap;
        }
        
        .key-hint {
            display: flex;
            align-items: center;
            gap: 5px;
            color: #d0d0f0;
            font-size: 0.9rem;
        }
        
        .key {
            display: inline-block;
            background: rgba(255, 255, 255, 0.2);
            padding: 3px 10px;
            border-radius: 6px;
            font-family: monospace;
            font-weight: bold;
            min-width: 40px;
            text-align: center;
        }
        
        .footer {
            margin-top: 30px;
            text-align: center;
            color: #a0a0c0;
            font-size: 0.9rem;
            width: 100%;
            max-width: 1000px;
        }
        
        .stats-container {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-top: 15px;
        }
        
        .stat-item {
            text-align: center;
            padding: 10px;
            background: rgba(255, 255, 255, 0.05);
            border-radius: 8px;
        }
        
        .stat-value {
            font-size: 1.5rem;
            font-weight: bold;
            color: #4dffea;
        }
        
        .stat-label {
            font-size: 0.8rem;
            color: #a0a0c0;
        }
        
        .slider-container {
            display: flex;
            align-items: center;
            gap: 10px;
        }
        
        .slider-value {
            min-width: 40px;
            text-align: center;
            color: #4dffea;
            font-weight: bold;
        }
        
        input[type="range"] {
            flex: 1;
            height: 8px;
            -webkit-appearance: none;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 4px;
            outline: none;
        }
        
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: #00b4db;
            cursor: pointer;
        }
        
        select {
            background: rgba(255, 255, 255, 0.1);
            border: 1px solid rgba(255, 255, 255, 0.3);
            border-radius: 8px;
            color: white;
            padding: 8px 12px;
            font-size: 1rem;
            outline: none;
            cursor: pointer;
        }
        
        select option {
            background: #1a1a2e;
            color: white;
        }
        
        .touch-hint {
            text-align: center;
            color: #a0a0c0;
            font-size: 0.9rem;
            margin-top: 10px;
            padding: 10px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }
        
        .swipe-icon {
            display: inline-block;
            margin: 0 5px;
            font-size: 1.2rem;
            animation: swipeHint 2s infinite;
        }
        
        @keyframes swipeHint {
            0%, 100% { opacity: 0.5; transform: translateX(0); }
            50% { opacity: 1; transform: translateX(5px); }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1><i class="fas fa-gamepad"></i> 贪吃蛇游戏增强版</h1>
        <p class="subtitle">WASD/方向键控制 | 移动触控优化 | 多种主题皮肤</p>
    </div>
    
    <div class="game-container">
        <!-- 左侧控制面板 -->
        <div class="game-info">
            <div class="score-container">
                <div class="score-box">
                    <div class="score-title">当前得分</div>
                    <div id="score" class="score-value">0</div>
                </div>
                <div class="score-box">
                    <div class="score-title">最高分</div>
                    <div id="highScore" class="score-value">0</div>
                </div>
            </div>
            
            <div class="stats-container">
                <div class="stat-item">
                    <div class="stat-label">游戏次数</div>
                    <div id="gameCount" class="stat-value">0</div>
                </div>
                <div class="stat-item">
                    <div class="stat-label">总食物数</div>
                    <div id="totalFood" class="stat-value">0</div>
                </div>
                <div class="stat-item">
                    <div class="stat-label">存活时间</div>
                    <div id="survivalTime" class="stat-value">0s</div>
                </div>
                <div class="stat-item">
                    <div class="stat-label">控制方式</div>
                    <div id="controlType" class="stat-value">键盘</div>
                </div>
            </div>
            
            <div class="game-status" id="gameStatus">点击开始游戏</div>
            
            <div class="game-controls">
                <button id="startBtn" class="control-btn">
                    <i class="fas fa-play"></i> 开始
                </button>
                <button id="pauseBtn" class="control-btn">
                    <i class="fas fa-pause"></i> 暂停
                </button>
                <button id="restartBtn" class="control-btn">
                    <i class="fas fa-redo"></i> 重开
                </button>
                <button id="settingsBtn" class="control-btn">
                    <i class="fas fa-cog"></i> 设置
                </button>
                <button id="helpBtn" class="control-btn">
                    <i class="fas fa-question-circle"></i> 帮助
                </button>
                <button id="soundBtn" class="control-btn">
                    <i class="fas fa-volume-up"></i> 音效
                </button>
            </div>
            
            <div class="keyboard-hint">
                <div class="key-hint">
                    <span class="key">W</span> / <span class="key">↑</span> 向上
                </div>
                <div class="key-hint">
                    <span class="key">S</span> / <span class="key">↓</span> 向下
                </div>
                <div class="key-hint">
                    <span class="key">A</span> / <span class="key">←</span> 向左
                </div>
                <div class="key-hint">
                    <span class="key">D</span> / <span class="key">→</span> 向右
                </div>
            </div>
        </div>
        
        <!-- 游戏画布区域 -->
        <div class="game-canvas-container">
            <canvas id="gameCanvas" width="600" height="600"></canvas>
        </div>
        
        <!-- 移动设备WASD控制 -->
        <div class="mobile-controls-container">
            <div class="touch-hint">
                <i class="fas fa-hand-point-up swipe-icon"></i>
                滑动屏幕控制方向
                <i class="fas fa-hand-point-up swipe-icon"></i>
            </div>
            
            <div class="mobile-controls">
                <div class="wasd-btn w" id="wBtn">W</div>
                <div class="wasd-btn s" id="sBtn">S</div>
                <div class="wasd-btn a" id="aBtn">A</div>
                <div class="wasd-btn d" id="dBtn">D</div>
            </div>
        </div>
        
        <!-- 设置面板 -->
        <div class="settings-panel" id="settingsPanel">
            <div class="settings-section">
                <div class="settings-title">游戏设置</div>
                <div class="settings-grid">
                    <div class="setting-item">
                        <label class="setting-label">难度等级</label>
                        <select id="difficultySelect">
                            <option value="easy">简单 (新手)</option>
                            <option value="normal" selected>普通 (标准)</option>
                            <option value="hard">困难 (挑战)</option>
                            <option value="expert">专家 (大师)</option>
                        </select>
                    </div>
                    <div class="setting-item">
                        <label class="setting-label">游戏速度</label>
                        <div class="slider-container">
                            <input type="range" id="speedSlider" min="50" max="300" value="150">
                            <div id="speedValue" class="slider-value">150ms</div>
                        </div>
                    </div>
                    <div class="setting-item">
                        <label class="setting-label">音量大小</label>
                        <div class="slider-container">
                            <input type="range" id="volumeSlider" min="0" max="100" value="50">
                            <div id="volumeValue" class="slider-value">50%</div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="settings-section">
                <div class="settings-title">皮肤主题</div>
                <div class="skin-selector">
                    <div class="skin-option active" data-skin="classic">
                        <div class="skin-preview" style="background: linear-gradient(to right, #2af598, #009efd);">
                            <i class="fas fa-snake"></i>
                        </div>
                    </div>
                    <div class="skin-option" data-skin="frost">
                        <div class="skin-preview" style="background: linear-gradient(to right, #00d2ff, #3a7bd5);">
                            <i class="fas fa-snowflake"></i>
                        </div>
                    </div>
                    <div class="skin-option" data-skin="fire">
                        <div class="skin-preview" style="background: linear-gradient(to right, #ff416c, #ff4b2b);">
                            <i class="fas fa-fire"></i>
                        </div>
                    </div>
                    <div class="skin-option" data-skin="neon">
                        <div class="skin-preview" style="background: linear-gradient(to right, #834d9b, #d04ed6);">
                            <i class="fas fa-star"></i>
                        </div>
                    </div>
                    <div class="skin-option" data-skin="dark">
                        <div class="skin-preview" style="background: linear-gradient(to right, #8e2de2, #4a00e0);">
                            <i class="fas fa-moon"></i>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="settings-section">
                <div class="settings-title">语言设置</div>
                <div class="settings-grid">
                    <div class="setting-item">
                        <select id="languageSelect">
                            <option value="zh-CN" selected>简体中文</option>
                            <option value="zh-TW">繁體中文</option>
                            <option value="en">English</option>
                            <option value="ja">日本語</option>
                            <option value="ko">한국어</option>
                        </select>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <div class="footer">
        <p>© 2023 贪吃蛇游戏增强版 | WASD + 触控优化 | 支持离线游玩</p>
        <p style="font-size: 0.8rem; margin-top: 5px;">按 F5 刷新页面重新开始 | 所有数据保存在本地</p>
    </div>

    <script>
        // 游戏核心变量
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        
        let snake = [];
        let food = {};
        let direction = 'right';
        let nextDirection = 'right';
        let gameSpeed = 150;
        let gameInterval;
        let score = 0;
        let highScore = localStorage.getItem('snakeHighScore') || 0;
        let gameCount = localStorage.getItem('snakeGameCount') || 0;
        let totalFood = localStorage.getItem('snakeTotalFood') || 0;
        let survivalTime = 0;
        let gameTimeInterval;
        let isPaused = false;
        let isGameOver = false;
        let isGameStarted = false;
        let currentSkin = 'classic';
        let isSoundEnabled = true;
        let volume = 0.5;
        let controlType = 'keyboard'; // keyboard, touch, swipe
        let difficulty = 'normal';
        let language = 'zh-CN';
        
        // 皮肤配置
        const skins = {
            classic: {
                snakeHead: '#4dffea',
                snakeBody: ['#2af598', '#009efd'],
                food: '#ff4757',
                background: '#0f3460',
                gridColor: 'rgba(255, 255, 255, 0.05)'
            },
            frost: {
                snakeHead: '#00d2ff',
                snakeBody: ['#00d2ff', '#3a7bd5'],
                food: '#4cc9f0',
                background: '#1e3c72',
                gridColor: 'rgba(255, 255, 255, 0.1)'
            },
            fire: {
                snakeHead: '#ff416c',
                snakeBody: ['#ff416c', '#ff4b2b'],
                food: '#ff9a00',
                background: '#2c3e50',
                gridColor: 'rgba(255, 0, 0, 0.1)'
            },
            neon: {
                snakeHead: '#834d9b',
                snakeBody: ['#834d9b', '#d04ed6'],
                food: '#f6d365',
                background: '#141e30',
                gridColor: 'rgba(131, 77, 155, 0.2)'
            },
            dark: {
                snakeHead: '#8e2de2',
                snakeBody: ['#8e2de2', '#4a00e0'],
                food: '#9d4edd',
                background: '#000000',
                gridColor: 'rgba(142, 45, 226, 0.2)'
            }
        };
        
        // 难度配置
        const difficulties = {
            easy: { speed: 200, foodInterval: 1, obstacles: 0 },
            normal: { speed: 150, foodInterval: 1, obstacles: 0 },
            hard: { speed: 100, foodInterval: 2, obstacles: 0 },
            expert: { speed: 80, foodInterval: 3, obstacles: 5 }
        };
        
        // 多语言文本
        const translations = {
            'zh-CN': {
                title: '贪吃蛇游戏增强版',
                subtitle: 'WASD/方向键控制 | 移动触控优化 | 多种主题皮肤',
                startGame: '开始游戏',
                pauseGame: '暂停游戏',
                resumeGame: '继续游戏',
                restartGame: '重新开始',
                currentScore: '当前得分',
                highScore: '最高分',
                gameCount: '游戏次数',
                totalFood: '总食物数',
                survivalTime: '存活时间',
                controlType: '控制方式',
                gameReady: '点击开始游戏',
                gameRunning: '游戏进行中',
                gamePaused: '游戏已暂停',
                gameOver: '游戏结束',
                newRecord: '新纪录：',
                score: '得分：',
                speedUp: '速度提升！',
                keyboard: '键盘',
                touch: '触控',
                swipe: '滑动',
                swipeHint: '滑动屏幕控制方向',
                footer: '© 2023 贪吃蛇游戏增强版 | WASD + 触控优化 | 支持离线游玩'
            },
            'en': {
                title: 'Snake Game Enhanced',
                subtitle: 'WASD/Arrow Keys | Mobile Touch Optimized | Multiple Themes',
                startGame: 'Start Game',
                pauseGame: 'Pause Game',
                resumeGame: 'Resume Game',
                restartGame: 'Restart Game',
                currentScore: 'Current Score',
                highScore: 'High Score',
                gameCount: 'Games Played',
                totalFood: 'Total Food',
                survivalTime: 'Survival Time',
                controlType: 'Control Type',
                gameReady: 'Click to Start',
                gameRunning: 'Game Running',
                gamePaused: 'Game Paused',
                gameOver: 'Game Over',
                newRecord: 'New Record: ',
                score: 'Score: ',
                speedUp: 'Speed Up!',
                keyboard: 'Keyboard',
                touch: 'Touch',
                swipe: 'Swipe',
                swipeHint: 'Swipe to control direction',
                footer: '© 2023 Snake Game Enhanced | WASD + Touch Optimized | Offline Supported'
            },
            // 其他语言可以继续添加...
        };
        
        // DOM元素
        const scoreElement = document.getElementById('score');
        const highScoreElement = document.getElementById('highScore');
        const gameCountElement = document.getElementById('gameCount');
        const totalFoodElement = document.getElementById('totalFood');
        const survivalTimeElement = document.getElementById('survivalTime');
        const controlTypeElement = document.getElementById('controlType');
        const gameStatusElement = document.getElementById('gameStatus');
        const startBtn = document.getElementById('startBtn');
        const pauseBtn = document.getElementById('pauseBtn');
        const restartBtn = document.getElementById('restartBtn');
        const settingsBtn = document.getElementById('settingsBtn');
        const helpBtn = document.getElementById('helpBtn');
        const soundBtn = document.getElementById('soundBtn');
        const settingsPanel = document.getElementById('settingsPanel');
        const difficultySelect = document.getElementById('difficultySelect');
        const speedSlider = document.getElementById('speedSlider');
        const speedValue = document.getElementById('speedValue');
        const volumeSlider = document.getElementById('volumeSlider');
        const volumeValue = document.getElementById('volumeValue');
        const languageSelect = document.getElementById('languageSelect');
        
        // 移动控制按钮
        const wBtn = document.getElementById('wBtn');
        const sBtn = document.getElementById('sBtn');
        const aBtn = document.getElementById('aBtn');
        const dBtn = document.getElementById('dBtn');
        
        // 皮肤选择器
        const skinOptions = document.querySelectorAll('.skin-option');
        
        // 游戏常量
        const gridSize = 20;
        const gridWidth = canvas.width / gridSize;
        const gridHeight = canvas.height / gridSize;
        
        // 初始化游戏
        function initGame() {
            // 初始化蛇
            snake = [
                {x: 10, y: 10},
                {x: 9, y: 10},
                {x: 8, y: 10},
                {x: 7, y: 10}
            ];
            
            // 生成食物
            generateFood();
            
            // 重置状态
            direction = 'right';
            nextDirection = 'right';
            score = 0;
            survivalTime = 0;
            gameSpeed = difficulties[difficulty].speed;
            isGameOver = false;
            isPaused = false;
            controlType = 'keyboard';
            
            // 更新UI
            updateScore();
            updateStats();
            gameStatusElement.textContent = translations[language].gameReady;
            
            // 绘制初始状态
            draw();
            
            // 更新速度显示
            speedSlider.value = gameSpeed;
            speedValue.textContent = `${gameSpeed}ms`;
        }
        
        // 生成食物
        function generateFood() {
            let foodOnSnake;
            do {
                foodOnSnake = false;
                food = {
                    x: Math.floor(Math.random() * gridWidth),
                    y: Math.floor(Math.random() * gridHeight)
                };
                
                for (let segment of snake) {
                    if (segment.x === food.x && segment.y === food.y) {
                        foodOnSnake = true;
                        break;
                    }
                }
            } while (foodOnSnake);
        }
        
        // 绘制游戏
        function draw() {
            const skin = skins[currentSkin];
            
            // 清除画布
            ctx.fillStyle = skin.background;
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // 绘制网格
            drawGrid(skin.gridColor);
            
            // 绘制蛇
            drawSnake(skin);
            
            // 绘制食物
            drawFood(skin);
        }
        
        // 绘制网格
        function drawGrid(color) {
            ctx.strokeStyle = color;
            ctx.lineWidth = 1;
            
            // 垂直线
            for (let x = 0; x <= canvas.width; x += gridSize) {
                ctx.beginPath();
                ctx.moveTo(x, 0);
                ctx.lineTo(x, canvas.height);
                ctx.stroke();
            }
            
            // 水平线
            for (let y = 0; y <= canvas.height; y += gridSize) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(canvas.width, y);
                ctx.stroke();
            }
        }
        
        // 绘制蛇
        function drawSnake(skin) {
            for (let i = 0; i < snake.length; i++) {
                const segment = snake[i];
                
                // 蛇头
                if (i === 0) {
                    ctx.fillStyle = skin.snakeHead;
                    ctx.fillRect(segment.x * gridSize, segment.y * gridSize, gridSize, gridSize);
                    
                    // 眼睛
                    ctx.fillStyle = '#000';
                    const eyeSize = gridSize / 5;
                    
                    let leftEyeX, leftEyeY, rightEyeX, rightEyeY;
                    
                    switch(direction) {
                        case 'right':
                            leftEyeX = segment.x * gridSize + gridSize - eyeSize * 2;
                            leftEyeY = segment.y * gridSize + eyeSize * 2;
                            rightEyeX = segment.x * gridSize + gridSize - eyeSize * 2;
                            rightEyeY = segment.y * gridSize + gridSize - eyeSize * 3;
                            break;
                        case 'left':
                            leftEyeX = segment.x * gridSize + eyeSize;
                            leftEyeY = segment.y * gridSize + eyeSize * 2;
                            rightEyeX = segment.x * gridSize + eyeSize;
                            rightEyeY = segment.y * gridSize + gridSize - eyeSize * 3;
                            break;
                        case 'up':
                            leftEyeX = segment.x * gridSize + eyeSize * 2;
                            leftEyeY = segment.y * gridSize + eyeSize;
                            rightEyeX = segment.x * gridSize + gridSize - eyeSize * 3;
                            rightEyeY = segment.y * gridSize + eyeSize;
                            break;
                        case 'down':
                            leftEyeX = segment.x * gridSize + eyeSize * 2;
                            leftEyeY = segment.y * gridSize + gridSize - eyeSize * 2;
                            rightEyeX = segment.x * gridSize + gridSize - eyeSize * 3;
                            rightEyeY = segment.y * gridSize + gridSize - eyeSize * 2;
                            break;
                    }
                    
                    ctx.beginPath();
                    ctx.arc(leftEyeX, leftEyeY, eyeSize, 0, Math.PI * 2);
                    ctx.fill();
                    
                    ctx.beginPath();
                    ctx.arc(rightEyeX, rightEyeY, eyeSize, 0, Math.PI * 2);
                    ctx.fill();
                } 
                // 蛇身
                else {
                    const gradient = ctx.createLinearGradient(
                        segment.x * gridSize, 
                        segment.y * gridSize,
                        segment.x * gridSize + gridSize,
                        segment.y * gridSize + gridSize
                    );
                    
                    gradient.addColorStop(0, skin.snakeBody[0]);
                    gradient.addColorStop(1, skin.snakeBody[1]);
                    
                    ctx.fillStyle = gradient;
                    ctx.fillRect(segment.x * gridSize, segment.y * gridSize, gridSize, gridSize);
                    
                    ctx.strokeStyle = skin.background;
                    ctx.lineWidth = 2;
                    ctx.strokeRect(segment.x * gridSize, segment.y * gridSize, gridSize, gridSize);
                }
            }
        }
        
        // 绘制食物
        function drawFood(skin) {
            const x = food.x * gridSize;
            const y = food.y * gridSize;
            
            // 食物主体
            ctx.fillStyle = skin.food;
            ctx.beginPath();
            ctx.arc(x + gridSize/2, y + gridSize/2, gridSize/2 - 2, 0, Math.PI * 2);
            ctx.fill();
            
            // 高光
            ctx.fillStyle = 'rgba(255, 255, 255, 0.3)';
            ctx.beginPath();
            ctx.arc(x + gridSize/3, y + gridSize/3, gridSize/6, 0, Math.PI * 2);
            ctx.fill();
        }
        
        // 更新游戏状态
        function update() {
            direction = nextDirection;
            const head = {...snake[0]};
            
            switch(direction) {
                case 'up': head.y -= 1; break;
                case 'down': head.y += 1; break;
                case 'left': head.x -= 1; break;
                case 'right': head.x += 1; break;
            }
            
            // 撞墙检测
            if (head.x < 0 || head.x >= gridWidth || head.y < 0 || head.y >= gridHeight) {
                gameOver();
                return;
            }
            
            // 撞自己检测
            for (let segment of