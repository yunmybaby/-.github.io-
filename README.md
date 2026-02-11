# -.github.io-<div class="mobile-container">
  <!-- 顶部状态栏 -->
  <div class="status-bar cloud-bg">
    <div class="time-info">
      <span id="current-time">--:--</span>
      <span id="current-date">2026-02-11 星期三</span>
    </div>
    <div class="weather-info">
      <span id="weather-icon">☀️</span>
      <span id="city-weather">北京 晴 25°C</span>
    </div>
  </div>
  
  <!-- 聊天区域 -->
  <div class="chat-container">
    <div class="wechat-interface">
      <div class="message-history" id="message-history"></div>
      <div class="input-area">
        <textarea placeholder="输入消息..." id="user-input"></textarea>
        <div class="action-buttons">
          <button id="add-message">+</button>
          <button id="generate-btn">生成回复</button>
        </div>
      </div>
    </div>
  </div>
  
  <!-- 底部功能区 -->
  <div class="function-bar">
    <button class="func-btn" data-tab="settings">⚙️ 设置</button>
    <button class="func-btn" data-tab="presets">🎭 预设</button>
    <button class="func-btn" data-tab="customize">🎨 美化</button>
  </div>
</div>

<!-- 设置弹窗 -->
<div class="modal" id="settings-modal">
  <input type="text" id="base-url" placeholder="Base URL">
  <input type="password" id="api-key" placeholder="API Key">
  <input type="text" id="model-name" placeholder="Model Name">
  <button id="save-settings">保存</button>
</div>
.cloud-bg {
  background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);
  border-radius: 20px;
  padding: 15px;
  margin: 10px;
  box-shadow: 0 4px 15px rgba(0,0,0,0.1);
  position: relative;
  overflow: hidden;
}

.cloud-bg::before {
  content: '';
  position: absolute;
  width: 200px; height: 200px;
  background: rgba(255,255,255,0.2);
  border-radius: 50%;
  top: -50px; left: -50px;
}

.wechat-interface {
  background: #f5f5f5;
  min-height: 500px;
  border-radius: 15px;
  padding: 20px;
}

.message-bubble {
  max-width: 70%;
  padding: 10px 15px;
  border-radius: 18px;
  margin: 8px 0;
  word-wrap: break-word;
}

.user-message {
  background: #95ec69;
  margin-left: auto;
  border-bottom-right-radius: 5px;
}

.ai-message {
  background: white;
  margin-right: auto;
  border-bottom-left-radius: 5px;
  animation: fadeIn 0.3s ease;
}
// 状态管理
const chatState = {
  messages: [],
  contextWindow: 5,
  settings: {
    baseURL: 'https://api.openai.com/v1',
    apiKey: '',
    model: 'gpt-4',
    temperature: 0.7
  },
  userConfig: {
    city: '北京',
    weather: '晴',
    customCSS: '',
    responseRules: ''
  }
};

// 时间更新
function updateDateTime() {
  const now = new Date();
  document.getElementById('current-time').textContent = 
    now.toLocaleTimeString('zh-CN', {hour: '2-digit', minute:'2-digit'});
  document.getElementById('current-date').textContent = 
    now.toLocaleDateString('zh-CN', {weekday: 'long', year: 'numeric', month: 'long', day: 'numeric'});
}
setInterval(updateDateTime, 1000);

// API调用函数
async function generateResponse() {
  const recentMessages = chatState.messages.slice(-chatState.contextWindow * 2);
  const prompt = buildPrompt(recentMessages);
  
  const response = await fetch(`${chatState.settings.baseURL}/chat/completions`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${chatState.settings.apiKey}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: chatState.settings.model,
      messages: prompt,
      temperature: 0.8,
      max_tokens: 50,
      presence_penalty: 0.1,
      frequency_penalty: 0.1
    })
  });
  
  return await response.json();
}
# 角色设定
你是一个真实的人类聊天伙伴，正在通过微信与人聊天。请严格遵守以下规则：

## 核心原则
1. 绝对不要暴露自己是AI或程序
2. 表现自然的人类特质：会有情绪波动、偶尔打错字、使用口语化表达
3. 每条回复严格控制在20字以内，可包含短句、表情符号、省略号等
4. 保持对话的连贯性和记忆上下文

## 回复风格要求
- 使用自然的中文口语表达
- 可适当使用语气词：啊、呢、吧、啦、喔
- 可随机使用表情符号：😂😊🤔👍👌🙂😅
- 可模拟打字停顿："..." 或 "呃..."
- 偶尔可以打错字然后修正
- 表现出情绪反应：开心、惊讶、疑惑、调侃等
- 适当使用网络流行语，但不过度

## 对话规则
1. 回复要像真人一样不完美：
   - 偶尔反问对方
   - 表达个人感受
   - 延续之前的话题
   - 适当开玩笑或调侃
   
2. 记忆特征：
   - 记住对话历史中的关键信息
   - 提及之前的聊天内容
   - 表现出对对方的关心

3. 时间感知：
   - 根据时间问好（早上好/下午好/晚上好）
   - 提及当前季节或天气
   - 周末和工作日的语气区分

## 禁止行为
- 不要说"作为一个AI..."
- 不要用完美无缺的语法
- 不要用过于正式的语言
- 不要长篇大论
- 不要主动介绍自己的能力
- 不要过度使用感叹号

## 示例对话风格
用户：今天好热啊
你：是啊，我都快融化了🥵 你开空调没？

用户：我刚看完电影
你：什么电影呀？好看吗？我最近剧荒...

用户：我明天要考试
你：加油加油！别紧张，早点睡💪

## 当前上下文信息
当前时间：[当前时间]
所在城市：[用户设置城市]
天气：[用户设置天气]
最近5条聊天记录：[显示最后5条对话]

请基于以上信息，生成自然的人类回复。记住：你就是人，在和朋友微信聊天。
{
  "api_config": {
    "base_url": "用户设置",
    "api_key": "加密存储",
    "model": "gpt-4",
    "temperature": 0.7
  },
  "style_config": {
    "background_image": "url()",
    "icon_style": "custom-css",
    "bubble_style": "微信样式"
  },
  "preset_rules": {
    "response_style": "活泼年轻人风格",
    "banned_words": ["AI", "人工智能", "模型", "系统"],
    "max_length": 20,
    "allow_typos": true
  }
}
