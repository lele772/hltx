<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TX生日快乐 - 8月26日</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Microsoft YaHei', sans-serif;
            background: linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%);
            color: #fff;
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            padding: 20px;
            text-align: center;
        }
        
        .container {
            width: 100%;
            max-width: 500px;
        }
        
        .header {
            margin: 20px 0;
            text-shadow: 0 2px 4px rgba(0,0,0,0.2);
        }
        
        h1 {
            font-size: 2.2rem;
            margin-bottom: 10px;
            color: #d44375;
        }
        
        .date {
            font-size: 1.4rem;
            font-weight: bold;
            color: #ff6b6b;
        }
        
        .name {
            font-size: 1.8rem;
            font-weight: bold;
            color: #b83280;
            text-shadow: 1px 1px 3px rgba(0,0,0,0.2);
            margin: 15px 0;
        }
        
        /* 爱心样式 */
        .heart-container {
            position: relative;
            width: 200px;
            height: 200px;
            margin: 20px auto;
        }
        
        .heart {
            position: absolute;
            width: 100%;
            height: 100%;
            animation: heartbeat 1.2s infinite;
        }
        
        .heart:before, .heart:after {
            content: "";
            position: absolute;
            width: 100px;
            height: 160px;
            background: #ff4d7e;
            border-radius: 100px 100px 0 0;
        }
        
        .heart:before {
            left: 50px;
            transform: rotate(-45deg);
            transform-origin: 0 100%;
            box-shadow: 0 0 20px rgba(255, 77, 126, 0.8);
        }
        
        .heart:after {
            left: 50px;
            transform: rotate(45deg);
            transform-origin: 100% 100%;
            box-shadow: 0 0 20px rgba(255, 77, 126, 0.8);
        }
        
        @keyframes heartbeat {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
        
        /* 祝福内容 */
        .wishes {
            background: rgba(255, 255, 255, 0.2);
            border-radius: 20px;
            padding: 20px;
            margin: 20px 0;
            box-shadow: 0 8px 32px rgba(31, 38, 135, 0.2);
            backdrop-filter: blur(4px);
        }
        
        .wish {
            margin: 15px 0;
            font-size: 1rem;
            line-height: 1.6;
            color: #333;
            padding: 10px;
            border-radius: 12px;
            background: rgba(255, 255, 255, 0.3);
        }
        
        .wish-title {
            font-weight: bold;
            color: #d44375;
            margin-bottom: 5px;
        }
        
        /* 音乐部分 */
        .music {
            margin-top: 20px;
            padding: 15px;
            background: rgba(255, 255, 255, 0.3);
            border-radius: 15px;
            width: 100%;
        }
        
        .music-title {
            font-size: 1.2rem;
            color: #d44375;
            margin-bottom: 10px;
        }
        
        .song {
            text-align: left;
            padding: 10px;
            border-bottom: 1px dashed #ff9e9e;
        }
        
        .footer {
            margin-top: 30px;
            font-size: 0.9rem;
            color: #666;
        }
        
        .instructions {
            background: rgba(255, 255, 255, 0.2);
            border-radius: 15px;
            padding: 15px;
            margin-top: 20px;
            text-align: left;
            font-size: 0.8rem;
            color: #555;
        }
        
        .instructions h3 {
            color: #d44375;
            margin-bottom: 10px;
            text-align: center;
        }
        
        .instructions ol {
            padding-left: 20px;
        }
        
        .instructions li {
            margin-bottom: 8px;
        }
        
        .important-note {
            background: #ff6b6b;
            color: white;
            padding: 15px;
            border-radius: 10px;
            margin: 20px 0;
            text-align: center;
            font-weight: bold;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="important-note">
            温馨提示：请在浏览器中打开此页面以获得最佳效果
        </div>
        
        <div class="header">
            <h1>生日快乐！</h1>
            <div class="date">8月26日 · 专属祝福</div>
            <div class="name">TO: TX</div>
        </div>
        
        <div class="heart-container">
            <div class="heart"></div>
        </div>
        
        <div class="wishes">
            <div class="wish">
                <div class="wish-title">诗词祝福</div>
                "愿君朝夕以丰润兮，夜光丽而扬荣。<br>
                愿君如松柏，天矫历千载。"
            </div>
            
            <div class="wish">
                <div class="wish-title">温馨祝福</div>
                "愿你的生命之路常伴花香，<br>
                愿你的每一天都充满阳光与欢笑。"
            </div>
            
            <div class="wish">
                <div class="wish-title">友情祝福</div>
                "在这个特别的日子里，<br>
                愿我们的友谊如美酒，愈久弥香。"
            </div>
        </div>
        
        <div class="music">
            <div class="music-title">生日祝福歌曲推荐</div>
            <div class="song">《生日快乐歌》- 经典版</div>
            <div class="song">《生日祝福歌》- 格格</div>
            <div class="song">《Celebration》- Kool & The Gang</div>
            <div class="song">《Happy》- Pharrell Williams</div>
            <div class="song">《生日》- 雷光夏</div>
        </div>
        
        <div class="instructions">
            <h3>使用说明</h3>
            <p>由于微信限制，HTML页面无法直接在微信中打开。请尝试以下方法：</p>
            <ol>
                <li>点击右上角"..."，选择"在浏览器中打开"</li>
                <li>或者将链接复制到手机浏览器中打开</li>
                <li>如需分享给朋友，可以截屏保存为长图片后发送</li>
            </ol>
        </div>
        
        <div class="footer">
            <p>专属定制祝福 · 2023年8月26日</p>
            <p>愿TX岁岁平安，年年欢喜！</p>
        </div>
    </div>

    <script>
        // 添加一些交互效果
        document.addEventListener('click', function() {
            // 背景色变化效果
            document.body.style.background = 'linear-gradient(135deg, #ff6a8d 0%, #ffc3a0 100%)';
            setTimeout(() => {
                document.body.style.background = 'linear-gradient(135deg, #ff9a9e 0%, #fad0c4 100%)';
            }, 500);
        });
        
        // 添加更多祝福语
        const wishes = [
            "愿你的每一个愿望都能实现，每一个梦想都能开花！",
            "在这特别的日子里，送上特别的祝福，给特别的你！",
            "愿你的生活像彩虹一样多彩，像阳光一样灿烂！",
            "生日快乐！愿你未来的每一天都比昨天更美好！",
            "愿岁月温柔待你，愿幸福永远伴你左右！",
            "祝福加祝福是很多个祝福，祝福乘祝福是无限个祝福！",
            "愿快乐幸福的光环缠绕你，告诉你我最真挚的祝福！"
        ];
        
        let wishIndex = 0;
        setInterval(() => {
            document.querySelector('.wishes').innerHTML = `
                <div class="wish">
                    <div class="wish-title">动态祝福 ${wishIndex+1}/${wishes.length}</div>
                    ${wishes[wishIndex]}
                </div>
            `;
            wishIndex = (wishIndex + 1) % wishes.length;
        }, 5000);
    </script>
</body>
</html>