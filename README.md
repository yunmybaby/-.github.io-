<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>云桌聊天 · 仿手机桌面</title>
    <!-- Font Awesome 5 (图标库) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- 预设默认样式，完全移动优先 -->
    <style id="全局美化样式">
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: #1a1e2c; /* 深色背景，模拟手机夜间模式 */
            display: flex;
            justify-content: center;
            align-items: flex-start;
            min-height: 100vh;
            padding: 16px 12px;
        }

        /* 移动设备卡片——仿手机机身 */
        .phone-frame {
            max-width: 420px;
            width: 100%;
            background: #f8faff; /* 默认背景，会通过美化覆盖 */
            border-radius: 36px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.25);
            overflow: hidden;
            padding: 20px 16px 16px;
            position: relative;
            backdrop-filter: blur(10px);
            transition: background-image 0.2s, background-color 0.2s;
        }

        /* 整体背景图动态加载——美化部分会插入style覆盖 */
        .phone-frame {
            background-color: #e8f0fe;
            background-size: cover;
            background-position: center;
        }

        /* ----- 顶部云朵底板 + 真实信息栏 ----- */
        .top-cloud-block {
            background: rgba(255, 255, 255, 0.5);
            backdrop-filter: blur(8px);
            border-radius: 40px 40px 30px 30px;
            padding: 16px 18px;
            margin-bottom: 20px;
            border: 1px solid rgba(255,255,255,0.4);
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
            /* 云朵质感通过背景径向渐变模拟 */
            background-image: radial-gradient(circle at 20% 40%, rgba(255,255,255,0.9) 8%, transparent 25%),
                              radial-gradient(circle at 80% 70%, rgba(255,255,255,0.8) 12%, transparent 35%),
                              radial-gradient(circle at 40% 80%, rgba(255,245,255,0.8) 10%, transparent 30%),
                              linear-gradient(145deg, rgba(240,249,255,0.7), rgba(225,240,255,0.9));
            background-blend-mode: overlay;
        }

        .info-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-weight: 500;
            color: #1e2b3c;
            text-shadow: 0 1px 2px white;
        }

        .time-date {
            display: flex;
            flex-direction: column;
        }

        .time {
            font-size: 26px;
            font-weight: 700;
            line-height: 1.1;
            letter-spacing: 1px;
        }

        .date {
            font-size: 14px;
            opacity: 0.9;
            margin-top: 4px;
        }

        .weather-location {
            display: flex;
            flex-direction: column;
            align-items: flex-end;
        }

        .weather {
            font-size: 20px;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .location {
            font-size: 14px;
            display: flex;
            align-items: center;
            gap: 4px;
            margin-top: 4px;
            background: rgba(255,255,255,0.3);
            padding: 4px 10px;
            border-radius: 40px;
        }

        .location i {
            font-size: 12px;
        }

        /* 私聊图标 — 位于板块下面，整个卡片区域 */
        .private-chat-trigger {
            display: flex;
            align-items: center;
            margin: 8px 0 16px 6px;
            color: #2c3e50;
            font-weight: 600;
            font-size: 16px;
        }
        .private-chat-trigger i {
            background: #5e72e4;
            color: white;
            padding: 10px;
            border-radius: 50%;
            margin-right: 10px;
            box-shadow: 0 6px 12px rgba(94,114,228,0.2);
        }

        /* 仿微信对话界面 — 私聊面板 */
        .chat-panel {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(20px);
            border-radius: 28px;
            padding: 16px 12px;
            margin-bottom: 20px;
            box-shadow: inset 0 0 0 1px rgba(255,255,255,0.6);
            display: none; /* 默认隐藏，点击私聊图标显示 */
            flex-direction: column;
        }
        .chat-panel.active {
            display: flex;
        }

        /* 消息历史区域 */
        .chat-messages {
            min-height: 240px;
            max-height: 360px;
            overflow-y: auto;
            display: flex;
            flex-direction: column;
            gap: 12px;
            padding: 6px 4px;
            scrollbar-width: thin;
        }

        .message {
            display: flex;
            width: 100%;
        }
        .message.user {
            justify-content: flex-end;
        }
        .message.bot {
            justify-content: flex-start;
        }

        .bubble {
            max-width: 75%;
            padding: 12px 16px;
            border-radius: 20px;
            font-size: 15px;
            word-break: break-word;
            background: white;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
            line-height: 1.4;
            color: #1e2b3c;
        }
        .message.user .bubble {
            background: #5e72e4;
            color: white;
            border-bottom-right-radius: 4px;
        }
        .message.bot .bubble {
            background: #f2f6ff;
            border-bottom-left-radius: 4px;
            border: 1px solid rgba(255,255,255,0.8);
        }

        /* 输入区 */
        .chat-input-area {
            display: flex;
            margin-top: 16px;
            gap: 8px;
            align-items: center;
            background: white;
            padding: 6px 12px;
            border-radius: 50px;
            border: 1px solid rgba(0,0,0,0.04);
        }
        .chat-input-area input {
            flex: 1;
            border: none;
            outline: none;
            padding: 12px 0;
            font-size: 16px;
            background: transparent;
        }
        .chat-input-area button {
            background: transparent;
            border: none;
            color: #5e72e4;
            font-size: 24px;
            padding: 4px;
            cursor: pointer;
        }
        .send-btn {
            background: #5e72e4 !important;
            color: white !important;
            border-radius: 30px;
            padding: 10px 18px !important;
            font-size: 15px !important;
            display: flex;
            align-items: center;
            gap: 4px;
        }

        /* 底部导航图标：设置、美化、预设 */
        .bottom-nav {
            display: flex;
            justify-content: space-around;
            padding: 12px 8px;
            margin-top: 8px;
            background: rgba(255,255,255,0.5);
            backdrop-filter: blur(10px);
            border-radius: 40px;
            border: 1px solid rgba(255,255,255,0.6);
        }
        .nav-item {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 6px;
            color: #334e68;
            font-size: 12px;
            transition: 0.2s;
            cursor: pointer;
        }
        .nav-item i {
            font-size: 26px;
            color: #2c3e50;
        }

        /* 抽屉面板 设置/美化/预设 */
        .drawer-panel {
            background: rgba(255,255,255,0.8);
            backdrop-filter: blur(30px);
            border-radius: 28px;
            margin-top: 16px;
            padding: 20px;
            display: none;
            flex-direction: column;
            border: 1px solid white;
        }
        .drawer-panel.active {
            display: flex;
        }
        .drawer-panel h3 {
            margin-bottom: 16px;
            display: flex;
            gap: 8px;
            align-items: center;
        }
        .drawer-panel input, .drawer-panel textarea {
            background: white;
            border: 1px solid #ddd;
            border-radius: 30px;
            padding: 12px 18px;
            margin-bottom: 12px;
            font-size: 15px;
            width: 100%;
            outline: none;
        }
        .drawer-panel button {
            background: #5e72e4;
            border: none;
            color: white;
            padding: 14px;
            border-radius: 40px;
            font-weight: 600;
            font-size: 16px;
            margin-top: 4px;
            cursor: pointer;
        }

        .small-note {
            color: gray;
            font-size: 12px;
            margin-bottom: 8px;
        }
        .reset-location-btn {
            background: transparent !important;
            color: #5e72e4 !important;
            border: 1px solid #5e72e4 !important;
            margin-top: 0 !important;
        }
        /* 隐藏样式 */
        .hidden {
            display: none;
        }
    </style>
    <!-- 用于动态插入美化css的自定义style块 -->
    <style id="dynamic-beauty-style"></style>
    <style id="dynamic-preset-style"></style>
</head>
<body>
    <div class="phone-frame" id="phoneFrame">
        <!-- 顶部云朵时间信息块 -->
        <div class="top-cloud-block" id="topCloud">
            <div class="info-row">
                <div class="time-date">
                    <span class="time" id="timeDisplay">--:--</span>
                    <span class="date" id="dateDisplay">----.--.--</span>
                </div>
                <div class="weather-location">
                    <span class="weather" id="weatherDisplay"><i class="fas fa-sun"></i> 22°C</span>
                    <span class="location" id="locationDisplay"><i class="fas fa-map-marker-alt"></i> 北京</span>
                </div>
            </div>
        </div>

        <!-- 私聊图标 + 入口 -->
        <div class="private-chat-trigger" id="privateChatIcon">
            <i class="fas fa-comment-dots"></i> <span>私聊 · 小云</span>
        </div>

        <!-- 仿微信聊天界面 (默认隐藏) -->
        <div class="chat-panel" id="chatPanel">
            <div class="chat-messages" id="chatMessages">
                <!-- 动态消息 -->
                <div class="message bot">
                    <div class="bubble">嗨，今天过得怎么样？</div>
                </div>
            </div>
            <!-- 输入框与生成按钮 -->
            <div class="chat-input-area">
                <input type="text" id="userMessageInput" placeholder="输入消息..." autocomplete="off">
                <button id="sendMessageBtn"><i class="fas fa-paper-plane"></i></button>
                <button id="generateReplyBtn" class="send-btn"><i class="fas fa-magic"></i> 生成</button>
            </div>
        </div>

        <!-- 底部导航：设置 / 美化 / 预设 -->
        <div class="bottom-nav">
            <div class="nav-item" id="navSetting">
                <i class="fas fa-cog"></i>
                <span>设置</span>
            </div>
            <div class="nav-item" id="navBeauty">
                <i class="fas fa-palette"></i>
                <span>美化</span>
            </div>
            <div class="nav-item" id="navPreset">
                <i class="fas fa-code"></i>
                <span>预设</span>
            </div>
        </div>

        <!-- 设置抽屉 (API配置) -->
        <div class="drawer-panel" id="settingDrawer">
            <h3><i class="fas fa-sliders-h"></i> OpenAI 设置</h3>
            <input type="text" id="apiBaseUrl" placeholder="Base URL (如 https://api.openai.com/v1)">
            <input type="text" id="apiKey" placeholder="API Key">
            <input type="text" id="modelName" placeholder="Model (如 gpt-3.5-turbo)">
            <button id="saveApiSettings">保存并生效</button>
            <div class="small-note">当前参数调用API，将在生成回复时使用</div>
        </div>

        <!-- 美化抽屉 (CSS自定义) -->
        <div class="drawer-panel" id="beautyDrawer">
            <h3><i class="fas fa-paint-brush"></i> 美化 · CSS代码</h3>
            <textarea id="beautyCssInput" rows="5" placeholder="/* 修改图标、背景图等 */\n.phone-frame { background-image: url('https://example.com/bg.jpg'); }\n.nav-item i { color: #ff7b9c; }\n.top-cloud-block { background: pink; }" style="border-radius:20px;"></textarea>
            <button id="applyBeautyCss">应用美化</button>
            <button id="resetBeautyCss" class="reset-location-btn">重置默认</button>
        </div>

        <!-- 预设抽屉 (文风/规则/限制词) 也通过CSS规则实现，这里会注入<style>或附加类 -->
        <div class="drawer-panel" id="presetDrawer">
            <h3><i class="fas fa-robot"></i> 预设 · 回复规则</h3>
            <textarea id="presetCssInput" rows="6" placeholder="/* CSS 规则定义回复风格 */\n/* 例如：强制每条回复≤20字，语气活泼 */\n.bot .bubble {\n  max-width: 70%;\n  font-style: italic;\n  color: #155724;\n  background: #d4edda;\n}\n/* 你也可以注入限制词过滤，但此处用prompt实现语义限制，css作为视觉预设 */" style="border-radius:20px;"></textarea>
            <button id="applyPresetCss">应用预设风格</button>
            <button id="resetPresetBtn">重置预设</button>
            <div class="small-note">CSS会改变机器人气泡样式。回复活人感由Prompt保证。</div>
        </div>
    </div>

    <script>
        (function(){
            "use strict";

            // ---------- 全局状态 ----------
            // 真实时间日期（自动更新）
            function updateTime() {
                const now = new Date();
                const hours = now.getHours().toString().padStart(2,'0');
                const mins = now.getMinutes().toString().padStart(2,'0');
                document.getElementById('timeDisplay').innerText = `${hours}:${mins}`;
                const year = now.getFullYear();
                const month = (now.getMonth()+1).toString().padStart(2,'0');
                const day = now.getDate().toString().padStart(2,'0');
                const weekdays = ['周日','周一','周二','周三','周四','周五','周六'];
                const weekday = weekdays[now.getDay()];
                document.getElementById('dateDisplay').innerHTML = `${year}.${month}.${day} ${weekday}`;
            }
            updateTime();
            setInterval(updateTime, 1000);

            // 天气&城市 — 用户可设置（通过美化/设置？实际上我们提供简单内置修改，为了demo通过双击地点修改）
            let currentWeather = '晴 24°C';
            let currentCity = '上海';
            const weatherEl = document.getElementById('weatherDisplay');
            const locationEl = document.getElementById('locationDisplay');

            // 允许用户点击地点/天气进行简易设置 (模拟自主设置)
            locationEl.addEventListener('click', function(){
                let newCity = prompt('输入所在城市', currentCity);
                if (newCity) { currentCity = newCity; locationEl.innerHTML = `<i class="fas fa-map-marker-alt"></i> ${currentCity}`; }
            });
            weatherEl.addEventListener('click', function(){
                let newWeather = prompt('输入天气和温度，例如 多云 19°C', currentWeather);
                if (newWeather) { currentWeather = newWeather; weatherEl.innerHTML = `<i class="fas fa-cloud"></i> ${currentWeather}`; }
            });

            // 初始化天气图标简单变化
            weatherEl.innerHTML = `<i class="fas fa-sun"></i> ${currentWeather}`;
            locationEl.innerHTML = `<i class="fas fa-map-marker-alt"></i> ${currentCity}`;

            // ---------- API 配置参数 (OpenAI格式) ----------
            let config = {
                baseUrl: 'https://api.openai.com/v1',
                apiKey: '',
                model: 'gpt-3.5-turbo'
            };

            // 读取保存
            document.getElementById('saveApiSettings').addEventListener('click', function(){
                config.baseUrl = document.getElementById('apiBaseUrl').value.trim() || config.baseUrl;
                config.apiKey = document.getElementById('apiKey').value.trim();
                config.model = document.getElementById('modelName').value.trim() || config.model;
                alert('API设置已保存。生成回复时将使用当前配置。');
            });

            // ---------- 聊天状态 ----------
            const chatMessagesDiv = document.getElementById('chatMessages');
            const userInput = document.getElementById('userMessageInput');
            const sendBtn = document.getElementById('sendMessageBtn');
            const generateBtn = document.getElementById('generateReplyBtn');

            // 对话历史存储（最多10条，用于API）
            let conversationHistory = [];

            // 初始化一条bot消息
            function addMessage(role, text) {
                const msgDiv = document.createElement('div');
                msgDiv.classList.add('message', role);
                msgDiv.innerHTML = `<div class="bubble">${text.replace(/\n/g, '<br>')}</div>`;
                chatMessagesDiv.appendChild(msgDiv);
                chatMessagesDiv.scrollTop = chatMessagesDiv.scrollHeight;
                // 存储历史 (限前五轮对话)
                conversationHistory.push({ role: role === 'user' ? 'user' : 'assistant', content: text });
                if (conversationHistory.length > 10) conversationHistory.shift();
            }

            // 发送用户消息
            sendBtn.addEventListener('click', function(){
                const text = userInput.value.trim();
                if (text === '') return;
                addMessage('user', text);
                userInput.value = '';
            });

            // 回车发送
            userInput.addEventListener('keypress', function(e){
                if(e.key === 'Enter') {
                    sendBtn.click();
                }
            });

            // ---------- 生成回复 (调用API，带前五次对话) ----------
            async function fetchAIReply() {
                // 获取最近5条对话 (取最后10条里的user/assistant交替，但为了真实感，取最后5条)
                const recent = conversationHistory.slice(-6); // 可能包含当前刚刚输入？但生成时取前五轮
                // 构建 messages
                let messages = [];

                // 加入预设活人感Prompt——极为重要的“扮演真人，不暴露AI”
                messages.push({
                    role: 'system',
                    content: '你是一个真实的人类朋友，正在微信上和我聊天。请用自然的口语、简短的话回复（每条最多20字），像真人一样有语气词、偶尔打错字、不用太完美。千万不要说“作为AI”、“我不懂”等，也不要列表。根据上文连贯回应。可能有多条回复，但每条≤20字，整体感觉是活泼真实的年轻人。'
                });

                // 加入前5条对话（如果不足5条则全部加上）
                const historyForApi = conversationHistory.slice(-5);
                messages = messages.concat(historyForApi.map(m => ({ role: m.role, content: m.content })));

                // 如果最后一条是user，直接作为上下文，否则添加一条用户催促 (但正常生成按钮按下前用户刚发消息)
                if (conversationHistory.length === 0 || conversationHistory[conversationHistory.length-1].role !== 'user') {
                    // 兜底
                    messages.push({ role: 'user', content: '继续说呀' });
                }

                // 获取配置
                const { baseUrl, apiKey, model } = config;
                if (!apiKey) {
                    alert('请先在“设置”中填写API Key');
                    return;
                }

                try {
                    const response = await fetch(baseUrl + '/chat/completions', {
                        method: 'POST',
                        headers: {
                            'Content-Type': 'application/json',
                            'Authorization': `Bearer ${apiKey}`
                        },
                        body: JSON.stringify({
                            model: model,
                            messages: messages,
                            max_tokens: 150,
                            temperature: 0.9,
                            top_p: 0.9
                        })
                    });

                    if (!response.ok) {
                        throw new Error(`API error ${response.status}`);
                    }
                    const data = await response.json();
                    const replyContent = data.choices[0].message.content;
                    // 拆分成多条回复(真人感)，以句子分割, 控制在20字以内。若本身有换行等
                    let sentences = replyContent.split(/[。！？；\n]/).filter(s => s.trim().length > 0).map(s => s.trim().substring(0,20));
                    if (sentences.length === 0) sentences = ['嗯嗯好的'];
                    // 最多显示3条回复，避免刷屏
                    sentences.slice(0,3).forEach(s => {
                        if (s.length > 20) s = s.substring(0,20)+'…';
                        addMessage('bot', s);
                    });
                } catch (e) {
                    console.error(e);
                    alert('调用API失败，使用模拟回复。请检查配置与网络。');
                    // 降级：模拟真人回复
                    const mockReplies = ['哈哈真的吗', '我今天也超累', '对呀对呀', '笑死', '那后来呢？'];
                    addMessage('bot', mockReplies[Math.floor(Math.random() * mockReplies.length)]);
                }
            }

            generateBtn.addEventListener('click', fetchAIReply);

            // ---------- 私聊图标显示/隐藏聊天面板 ----------
            const chatPanel = document.getElementById('chatPanel');
            const privateIcon = document.getElementById('privateChatIcon');
            privateIcon.addEventListener('click', function(e){
                e.stopPropagation();
                chatPanel.classList.toggle('active');
            });

            // ---------- 抽屉导航: 设置 / 美化 / 预设 显示切换 ----------
            const settingDrawer = document.getElementById('settingDrawer');
            const beautyDrawer = document.getElementById('beautyDrawer');
            const presetDrawer = document.getElementById('presetDrawer');

            document.getElementById('navSetting').addEventListener('click', function(){
                settingDrawer.classList.toggle('active');
                beautyDrawer.classList.remove('active');
                presetDrawer.classList.remove('active');
            });
            document.getElementById('navBeauty').addEventListener('click', function(){
                beautyDrawer.classList.toggle('active');
                settingDrawer.classList.remove('active');
                presetDrawer.classList.remove('active');
            });
            document.getElementById('navPreset').addEventListener('click', function(){
                presetDrawer.classList.toggle('active');
                settingDrawer.classList.remove('active');
                beautyDrawer.classList.remove('active');
            });

            // ---------- 美化：动态插入CSS ----------
            const beautyStyleTag = document.getElementById('dynamic-beauty-style');
            const beautyInput = document.getElementById('beautyCssInput');
            document.getElementById('applyBeautyCss').addEventListener('click', function(){
                const css = beautyInput.value;
                beautyStyleTag.innerHTML = css;
            });
            document.getElementById('resetBeautyCss').addEventListener('click', function(){
                beautyStyleTag.innerHTML = '';
                beautyInput.value = '';
            });

            // ---------- 预设：CSS代码控制机器人风格（可自定义视觉以及隐含规则，同时内置prompt已经做了回复限制）--------
            const presetStyleTag = document.getElementById('dynamic-preset-style');
            const presetInput = document.getElementById('presetCssInput');
            document.getElementById('applyPresetCss').addEventListener('click', function(){
                const css = presetInput.value;
                presetStyleTag.innerHTML = css;
            });
            document.getElementById('resetPresetBtn').addEventListener('click', function(){
                presetStyleTag.innerHTML = '';
                presetInput.value = '';
            });

            // ---------- 演示样例：美化默认填入一些好看背景 ----------
            beautyInput.value = `/* 示例：云朵背景与图标粉色调 */\n.phone-frame {\n  background-image: radial-gradient(circle at 10% 30%, #ffe5f0, #e0f2fe);\n}\n.nav-item i {\n  color: #b983ff;\n}\n.top-cloud-block {\n  background: rgba(255,235,245,0.8);\n  border: 2px solid white;\n}`;
            presetInput.value = `/* 回复风格: 活泼可爱，绿色气泡 */\n.message.bot .bubble {\n  background: #e6f7e6;\n  color: #1f513f;\n  font-size: 15px;\n  border-radius: 20px 20px 20px 4px;\n  max-width: 70%;\n  font-style: normal;\n}\n/* 每条消息限制20字左右，由prompt保证，css加个max-length提示（非强制） */`;

            // 默认给一条历史消息示范
            addMessage('bot', '今天天气真好呀');
        })();
    </script>
    <!-- 针对大模型调用的专用prompt (作为注释提供，上文system message已包含，此为文档) -->
    <!-- 
        *************** 
        适合大模型的prompt（完整指令）：
        “你是一个真实的人类朋友，正在微信上和我聊天。请用自然的口语、简短的话回复（每条最多20字），
         像真人一样有语气词、偶尔打错字、不用太完美。千万不要说“作为AI”、“我不懂”等，也不要列表。
         根据上文连贯回应。可能有多条回复，但每条≤20字，整体感觉是活泼真实的年轻人。”
        在API调用时作为system message注入，此prompt可确保活人感。
        ***************
    -->
</body>
</html>
