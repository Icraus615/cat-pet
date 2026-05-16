<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>我的小猫助手</title>
    <meta name="viewport" content="width=device-width, initial-scale=1, user-scalable=no">
    <style>
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        body {
            margin: 0;
            min-height: 100vh;
            background: linear-gradient(145deg, #FFF3E0 0%, #FFE0B5 100%);
            font-family: system-ui, 'Segoe UI', 'Helvetica Neue', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        .card {
            max-width: 400px;
            width: 100%;
            background: rgba(255, 248, 235, 0.96);
            backdrop-filter: blur(2px);
            border-radius: 64px 64px 56px 56px;
            box-shadow: 0 25px 45px rgba(0,0,0,0.2), 0 0 0 1px rgba(255,215,170,0.5);
            overflow: hidden;
            padding: 24px 20px 32px;
            text-align: center;
            transition: all 0.2s ease;
        }
        .cat-area {
            position: relative;
            margin-bottom: 8px;
        }
        .cat-emoji {
            font-size: 130px;
            filter: drop-shadow(8px 12px 18px rgba(0,0,0,0.2));
            display: inline-block;
            transition: transform 0.2s cubic-bezier(0.34, 1.2, 0.64, 1);
            cursor: pointer;
        }
        .cat-emoji:active { transform: scale(0.96); }
        .bubble {
            background: white;
            border-radius: 28px;
            padding: 12px 20px;
            margin: 12px auto 0;
            display: inline-block;
            max-width: 85%;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
            border: 1px solid #FFD89C;
        }
        .bubble span {
            font-size: 17px;
            font-weight: 500;
            color: #B45F2A;
        }
        .stats-panel {
            background: #FFF3E6;
            border-radius: 48px;
            padding: 14px 18px;
            margin: 20px 0;
            display: flex;
            justify-content: space-between;
            gap: 15px;
            box-shadow: inset 0 0 0 1px #FFE1B9, 0 6px 12px rgba(0,0,0,0.05);
        }
        .stat {
            flex: 1;
            text-align: center;
        }
        .stat-label {
            font-size: 13px;
            font-weight: 600;
            color: #C67C3E;
            letter-spacing: 0.5px;
            margin-bottom: 6px;
        }
        .progress-bar-bg {
            background: #FFD9B0;
            border-radius: 30px;
            height: 10px;
            overflow: hidden;
            width: 100%;
            margin: 6px 0;
        }
        .progress-fill {
            width: 70%;
            height: 100%;
            background: #FFA559;
            border-radius: 30px;
            transition: width 0.2s;
        }
        .stat-value {
            font-size: 14px;
            font-weight: bold;
            color: #A55217;
        }
        .button-group {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
            margin: 24px 0 16px;
        }
        .btn {
            border: none;
            background: #FFE3C2;
            padding: 12px 20px;
            border-radius: 60px;
            font-weight: 600;
            font-size: 16px;
            color: #AA5E29;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.08);
            transition: 0.1s linear;
            cursor: pointer;
        }
        .btn:active { transform: scale(0.96); background: #FFD9B0; }
        .btn-primary { background: #FFA559; color: white; box-shadow: 0 4px 10px #FFA55960; }
        .footer-tip {
            font-size: 12px;
            color: #BB7A42;
            background: #FFEFDF;
            border-radius: 40px;
            padding: 8px;
            margin-top: 12px;
        }
        @keyframes bounceOnce {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-12px); }
            100% { transform: translateY(0px); }
        }
        .bounce-animation { animation: bounceOnce 0.4s ease; }
    </style>
</head>
<body>
<div class="card" id="app">
    <div class="cat-area">
        <div class="cat-emoji" id="catEmoji">🐱</div>
        <div class="bubble" id="speechBubble"><span id="messageText">喵～ 摸摸我呀 ✨</span></div>
    </div>
    <div class="stats-panel">
        <div class="stat"><div class="stat-label">🍗 饱腹</div><div class="progress-bar-bg"><div class="progress-fill" id="hungerFill" style="width: 50%"></div></div><div class="stat-value" id="hungerVal">50</div></div>
        <div class="stat"><div class="stat-label">🎉 快乐</div><div class="progress-bar-bg"><div class="progress-fill" id="happyFill" style="width: 70%"></div></div><div class="stat-value" id="happyVal">70</div></div>
    </div>
    <div claclass="progress-bar-bg"><div class="progress-fill" id="happyFill" style="width: 70%"></div></div><div class="stat-value" id="happyVal">70</div></div>
    </div>
    <div class="button-group">
        <button class="btn" id="feedBtn">🍣 喂食</button>
        <button class="btn" id="playBtn">🎈 玩耍</button>
        <button class="btn" id="sleepBtn">😴 睡觉</button>
    </div>
    <div class="button-group">
        <button class="btn" id="wechatBtn">💬 打开微信</button>
        <button class="btn" id="smsBtn">📨 快捷短信</button>
    </div>
    <div class="footer-tip">✨ 点一点小猫会说话～ 数值会随时间变化</div>
</div>

<script>
    (function(){
        // ---------- 宠物数据 ----------
        let hunger = 50;     // 0~100 越高越饿
        let happiness = 70;
        let isSleeping = false;
        let lastSave = Date.now();

        // DOM 元素
        const catEmoji = document.getElementById('catEmoji');
        const msgSpan = document.getElementById('messageText');
        const hungerFill = document.getElementById('hungerFill');
        const hungerVal = document.getElementById('hungerVal');
        const happyFill = document.getElementById('happyFill');
        const happyVal = document.getElementById('happyVal');
        const feedBtn = document.getElementById('feedBtn');
        const playBtn = document.getElementById('playBtn');
        const sleepBtn = document.getElementById('sleepBtn');
        const wechatBtn = document.getElementById('wechatBtn');
        const smsBtn = document.getElementById('smsBtn');

        // 辅助函数
        function setMessage(msg, isTemp = false) {
            msgSpan.innerText = msg;
            if (isTemp) {
                setTimeout(() => {
                    if (msgSpan.innerText === msg) msgSpan.innerText = "喵～ 要和我玩吗 🐾";
                }, 2200);
            }
        }

        function updateUI() {
            let hungerPercent = Math.min(100, Math.max(0, hunger));
            let happyPercent = Math.min(100, Math.max(0, happiness));
            hungerFill.style.width = hungerPercent + '%';
            happyFill.style.width = happyPercent + '%';
            hungerVal.innerText = Math.floor(hungerPercent);
            happyVal.innerText = Math.floor(happyPercent);
            
            if (isSleeping) catEmoji.innerText = '😴';
            else if (hungerPercent > 75) catEmoji.innerText = '😿';
            else if (happyPercent < 30) catEmoji.innerText = '🙀';
            else catEmoji.innerText = '🐱';
            
            localStorage.setItem('cat_hunger', hunger);
            localStorage.setItem('cat_happy', happiness);
            localStorage.setItem('cat_sleep', isSleeping ? '1' : '0');
        }

        function autoTick() {
            if (!isSleeping) {
                hunger = Math.min(100, hunger + 1.2);
                happiness = Math.max(0, happiness - 0.7);
            } else {
                hunger = Math.min(100, hunger + 0.4);
                if (Math.random() < 0.2) happiness = Math.min(100, happiness + 0.8);
            }
            if (hunger > 90 && !isSleeping && Math.random() < 0.08) setMessage("呜… 好饿呀 🥺", true);
            if (happiness < 20 && !isSleeping && Math.random() < 0.1) setMessage("陪我玩一下嘛 🎀", true);
            updateUI();
        }

        function feed() {
            if (isSleeping) { setMessage("我在睡觉觉 Zzz 😴", true); return; }
            hunger = Math.max(0, hunger - 28);
            happiness = Math.min(100, happiness + 6);
            setMessage("喵呜～ 好次！谢谢主人 🍣", true);
            updateUI();
            animateCat();
        }

        function play() {
            if (isSleeping) { setMessage("呼…… 别吵醒我嘛 💤", true); return; }
            happiness = Math.min(100, happiness + 26);
            hunger = Math.min(100, hunger + 5);
            setMessage("呼噜呼噜～ 太开心啦！🎉", true);
            updateUI();
            animateCat();
        }

        function toggleSleep() {
            if (isSleeping) {
                isSleeping = false;
                setMessage("喵～ 我醒啦！活力满满 ✨", true);
                catEmoji.innerText = '🐱';
            } else {
                isSleeping = true;
                setMessage("晚安…… 困困 😪 Zzz", true);
                catEmoji.innerText = '😴';
            }
            updateUI();
        }

        function animateCat() {
            catEmoji.classList.add('bounce-animation');
            setTimeout(() => catEmoji.classList.remove('bounce-animation'), 400);
        }

        // 手机功能 – 打开微信 / 发短信（仅拉起系统界面）
        function openWeChat() {
            // 尝试微信 URL Scheme，失败则跳转应用市场
            const wechatScheme = 'weixin://';
            window.location.href = wechatScheme;
            setTimeout(() => {
                window.location.href = 'market://details?id=com.tencent.mm';
            }, 800);
            setMessage("正在帮你打开微信 📱", true);
        }
        
        function sendQuickSMS() {
            const smsUrl = 'sms:10086?body=🐱 小猫想你啦！记得休息哟～';
            window.location.href = smsUrl;
            setMessage("打开短信界面啦 💬", true);
        }

        // 加载保存数据
        try {
            let savedHunger = localStorage.getItem('cat_hunger');
            let savedHappy = localStorage.getItem('cat_happy');
            let savedSleep = localStorage.getItem('cat_sleep');
            if (savedHunger !== null) hunger = parseFloat(savedHunger);
            if (savedHappy !== null) happiness = parseFloat(savedHappy);
            if (savedSleep === '1') isSleeping = true;
            if (hunger > 100) hunger = 70;
            if (happiness > 100) happiness = 70;
        } catch(e) { console.log("读取存档失败"); }

        updateUI();

        // 定时器
        setInterval(() => { autoTick(); }, 30000);
        setInterval(() => {
            if (!isSleeping && Math.random() < 0.4) {
                let msgs = ["摸摸我的头吧～", "喵喵？在看什么呀", "主人理理我 🐾", "今天心情超好 🌞"];
                setMessage(msgs[Math.floor(Math.random() * msgs.length)], true);
                animateCat();
            }
        }, 55000);

        // 绑定事件
        feedBtn.addEventListener('click', feed);
        playBtn.addEventListener('click', play);
        sleepBtn.addEventListener('click', toggleSleep);
        wechatBtn.addEventListener('click', openWeChat);
        smsBtn.addEventListener('click', sendQuickSMS);
        catEmoji.addEventListener('click', () => {
            if (!isSleeping) setMessage("喵～ 摸头杀！❤️", true);
            else setMessage("zzZ… 别闹～", true);
            animateCat();
        });
    })();
</script>
</body>
</html># cat-pet