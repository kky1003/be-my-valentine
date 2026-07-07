<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>For You</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans TC", sans-serif;
            background-color: #faf9f6; /* 極簡奶油白 */
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            overflow: hidden;
            letter-spacing: 0.08em;
        }

        /* INS 風極簡純白卡片 */
        .container {
            background-color: #ffffff;
            padding: 55px 40px;
            border-radius: 12px; /* 捨棄大圓角，改用俐落的小圓角 */
            border: 1px solid #eef0ec;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.03); /* 極淡的陰影 */
            text-align: center;
            max-width: 460px;
            width: 90%;
            position: relative;
            transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);
        }

        /* 頂部小點綴 */
        .top-deco {
            font-size: 14px;
            color: #a3b19b; /* 莫蘭迪綠 */
            margin-bottom: 25px;
            text-transform: uppercase;
            font-weight: 300;
        }

        /* 告白內文排版 */
        .letter-content {
            color: #333333;
            font-size: 16px;
            line-height: 2;
            margin-bottom: 40px;
            text-align: justify; /* 讓文字像排版書一樣整齊 */
            text-justify: inter-ideograph;
        }

        .letter-content p {
            margin-bottom: 16px;
        }

        .question-text {
            color: #111111;
            font-size: 18px;
            font-weight: 600;
            margin-top: 30px;
            border-top: 1px dashed #e5e5e5;
            padding-top: 25px;
        }

        /* 按鈕區域 */
        .btn-group {
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 25px;
            height: 60px;
            position: relative;
            margin-top: 20px;
        }

        .btn {
            padding: 12px 35px;
            font-size: 15px;
            border: none;
            border-radius: 4px; /* 方正中帶點微圓角，更有設計感 */
            cursor: pointer;
            font-weight: 500;
            transition: all 0.3s ease;
            outline: none;
        }

        /* 願意按鈕：墨黑色調 */
        #yes-btn {
            background-color: #2b2b2b;
            color: #ffffff;
        }

        #yes-btn:hover {
            background-color: #4a4a4a;
            transform: translateY(-2px);
        }

        /* 不願意按鈕：極淡灰 */
        #no-btn {
            background-color: #f5f5f5;
            color: #888888;
            position: absolute;
            transition: left 0.1s ease-out, top 0.1s ease-out;
        }

        /* 成功後的驚喜畫面 */
        .success-message {
            display: none;
            padding: 20px 0;
        }

        .success-message h2 {
            color: #2b2b2b;
            font-size: 24px;
            font-weight: 600;
            margin-bottom: 20px;
        }

        .success-message p {
            color: #666666;
            font-size: 15px;
            line-height: 2;
        }

        /* 特效：改為優雅的簡約細線愛心 */
        .floating-heart {
            position: absolute;
            color: #e5989b;
            font-size: 16px;
            pointer-events: none;
            animation: floatUp 3s cubic-bezier(0.25, 1, 0.5, 1) forwards;
        }

        @keyframes floatUp {
            0% {
                transform: translateY(100vh) scale(0.8);
                opacity: 0;
            }
            20% { opacity: 0.6; }
            100% {
                transform: translateY(-10vh) scale(1.2);
                opacity: 0;
            }
        }
    </style>
</head>
<body>

    <div class="container" id="card">
        <!-- 告白主畫面 -->
        <div class="confession-view" id="confession-view">
            <div class="top-deco">— Special Letter —</div>
            
            <!-- 告白內文區：這裡的中文字都可以自由修改、增加段落 -->
            <div class="letter-content">
                <p>您好兵先生 其實這個告白對我來說有點彆扭，有一點害羞有一點不知所措，希望你不要嫌棄這個笨拙的告白哈哈哈哈
剛開始認識你的時候完全沒想過會跟你發展到這個階段，對我來說你是超可愛的男生，很純情很悶騷哈哈哈，完全沒辦法想像跟這麼可愛的男生踏入戀情，感覺我在暴殄天物😅
你是很閃亮的人，對於未來有所規劃，善於做自己，勇於拒絕內耗你的人事物，溫柔而堅韌……感覺你擁有的一切特質都是我追求很久卻沒辦法達到的，所以對我來說你有點遙不可及，你是一個特別好的人。
跟你相處的這段時間，我覺得我已經開始慢慢地依賴你相信你，開始會想像有你的未來，我覺得我深陷在你的溫柔裡，開始貪心的想要更多，想要和你相處的更久，想更深入的了解你，想要你的偏愛😭
我很笨而且脾氣很差，可以說是滿身缺點的人，但有時候也意外的蠻可靠的ㄛ！我可以幫你打蟑螂！你心情不好的時候我可以靜靜的陪你，你想訴苦的時候我可以聽你說話，如果你覺得很寂寞的話我也可以用我的聒噪填滿你的空白，我不只想和你談情說愛，想要陪你面對荊棘。希望我們能成為彼此最好的摯友，是彼此認定的家人，是相知相惜的伴侶。不知道我有沒有那個榮幸能夠站在你的身邊，跟你擁有漫長、平凡、幸福的生活。
小兵 我喜歡你 你願意跟我在一起咪</p>
              
                
                <div class="question-text" id="question">所以，你願意當我的另一半嗎？</div>
            </div>

            <div class="btn-group">
                <button class="btn" id="yes-btn">我願意</button>
                <button class="btn" id="no-btn">不願意</button>
            </div>
        </div>

        <!-- 答應後的驚喜畫面 -->
        <div class="success-message" id="success-view">
            <div style="font-size: 40px; margin-bottom: 25px; color: #e5989b;">🤍</div>
            <h2>謝謝你 ── </h2>
            <p>這是我收到過最好的答案。<br>往後的日子，我們一起慢慢走。<br><br>請多指教。🌿</p>
        </div>
    </div>

    <script>
        const noBtn = document.getElementById('no-btn');
        const yesBtn = document.getElementById('yes-btn');
        const confessionView = document.getElementById('confession-view');
        const successView = document.getElementById('success-view');
        const card = document.getElementById('card');

        // 初始化「不願意」按鈕的定位（對齊右側）
        noBtn.style.left = '235px';
        noBtn.style.top = '14px';

        function flyAway() {
            const padding = 60;
            const maxX = window.innerWidth - noBtn.offsetWidth - padding;
            const maxY = window.innerHeight - noBtn.offsetHeight - padding;

            const randomX = Math.max(padding, Math.floor(Math.random() * maxX));
            const randomY = Math.max(padding, Math.floor(Math.random() * maxY));

            noBtn.style.position = 'fixed';
            noBtn.style.left = randomX + 'px';
            noBtn.style.top = randomY + 'px';
        }

        noBtn.addEventListener('mouseenter', flyAway);
        noBtn.addEventListener('touchstart', function(e) {
            e.preventDefault();
            flyAway();
        });

        yesBtn.addEventListener('click', () => {
            confessionView.style.display = 'none';
            successView.style.display = 'block';
            createHearts();
        });

        function createHearts() {
            // 使用淡粉與純白的愛心，契合 INS 極簡風
            const heartSymbols = ['🤍', '♡', '🌸', '✨'];
            for (let i = 0; i < 45; i++) {
                setTimeout(() => {
                    const heart = document.createElement('div');
                    heart.classList.add('floating-heart');
                    heart.innerText = heartSymbols[Math.floor(Math.random() * heartSymbols.length)];
                    
                    heart.style.left = Math.random() * 100 + 'vw';
                    heart.style.animationDuration = (Math.random() * 2 + 2) + 's';
                    heart.style.fontSize = (Math.random() * 10 + 16) + 'px';
                    
                    document.body.appendChild(heart);

                    heart.addEventListener('animationend', () => {
                        heart.remove();
                    });
                }, i * 100);
            }
        }
    </script>
</body>
</html>
