# Al.VIPZEXNE<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Al.VIPZEXNET - چت هوش مصنوعی</title>
<style>
  body {
    margin: 0;
    font-family: "Segoe UI", sans-serif;
    background: linear-gradient(135deg, #0d1117, #1a1f29);
    color: #fff;
    display: flex;
    flex-direction: column;
    height: 100vh;
  }
  header {
    background: #161b22cc;
    backdrop-filter: blur(8px);
    padding: 12px 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 1px solid #30363d;
  }
  header h1 {
    margin: 0;
    font-size: 18px;
    color: #58a6ff;
  }
  #modelSelect {
    background: #0d1117;
    color: #fff;
    border: 1px solid #30363d;
    padding: 6px 8px;
    border-radius: 6px;
  }
  #chatWindow {
    flex: 1;
    overflow-y: auto;
    padding: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
    scrollbar-width: thin;
  }
  .message-wrapper {
    display: flex;
    align-items: flex-end;
    gap: 8px;
  }
  .avatar {
    width: 34px;
    height: 34px;
    border-radius: 50%;
    flex-shrink: 0;
    background-size: cover;
    background-position: center;
  }
  .message {
    max-width: 70%;
    padding: 12px 16px;
    border-radius: 16px;
    line-height: 1.5;
    animation: fadeIn 0.3s ease-in-out;
    white-space: pre-wrap;
    box-shadow: 0 4px 10px rgba(0,0,0,0.3);
    word-break: break-word;
  }
  .user {
    background: #238636;
    color: #fff;
    border-bottom-right-radius: 4px;
    margin-left: auto;
  }
  .bot {
    background: #21262d;
    color: #fff;
    border-bottom-left-radius: 4px;
    margin-right: auto;
  }
  #inputArea {
    display: flex;
    padding: 12px;
    border-top: 1px solid #30363d;
    background: #161b22cc;
    backdrop-filter: blur(6px);
  }
  #userInput {
    flex: 1;
    padding: 10px 12px;
    border: none;
    border-radius: 10px;
    background: #0d1117;
    color: #fff;
    font-size: 15px;
    resize: none;
    max-height: 120px;
    line-height: 1.4;
  }
  #sendBtn {
    padding: 10px 18px;
    margin-left: 10px;
    background: #58a6ff;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    color: #fff;
    font-size: 15px;
    transition: background 0.2s ease;
  }
  #sendBtn:hover {
    background: #1f6feb;
  }
  @keyframes fadeIn {
    from {opacity: 0; transform: translateY(5px);}
    to {opacity: 1; transform: translateY(0);}
  }
  @media (max-width: 768px) {
    header h1 { font-size: 16px; }
    #chatWindow { padding: 12px; gap: 10px; }
    .message { max-width: 85%; font-size: 14px; padding: 10px 14px; }
    #userInput { font-size: 14px; }
    #sendBtn { font-size: 14px; padding: 8px 14px; }
  }
  @media (max-width: 480px) {
    header { flex-direction: column; align-items: flex-start; gap: 8px; }
    #modelSelect { width: 100%; }
    .message { max-width: 90%; }
    #inputArea { flex-direction: column; gap: 8px; }
    #sendBtn { width: 100%; margin-left: 0; }
  }
</style>
</head>
<body>
<header>
<h1>🤖 Al.VIPZEXNET</h1>
<select id="modelSelect">
  <option value="openai">OpenAI</option>
  <option value="deepseek">DeepSeek</option>
  <option value="mistral">Mistral</option>
  <option value="openai-large">OpenAI Large (GPT-4)</option>
</select>
</header>

<div id="chatWindow"></div>

<div id="inputArea">
<textarea id="userInput" placeholder="پیام خود را به Al.VIPZEXNET بنویسید..." rows="1"
onkeydown="if(event.key==='Enter' && !event.shiftKey){event.preventDefault();sendMessage()}"></textarea>
<button id="sendBtn" onclick="sendMessage()">ارسال</button>
</div>

<script>
let selectedModel = "openai";
const chatHistory = [];

document.getElementById("modelSelect").addEventListener("change", function () {
  selectedModel = this.value;
});

function addMessage(text, sender, responseIndex = null) {
  const chatWindow = document.getElementById("chatWindow");
  const wrapper = document.createElement("div");
  wrapper.className = "message-wrapper " + sender;

  const avatar = document.createElement("div");
  avatar.className = "avatar";
  avatar.style.backgroundImage = sender === "user" 
    ? "url('https://i.imgur.com/0y0y0y0.png')" 
    : "url('https://i.imgur.com/q1bPzOZ.png')"; // آواتار Al.VIPZEXNET

  const msgDiv = document.createElement("div");
  msgDiv.className = "message " + sender;
  msgDiv.textContent = text;

  if (sender === "user") {
    msgDiv.style.cursor = "pointer";
    msgDiv.title = "برای ویرایش کلیک کنید";
    msgDiv.addEventListener("click", () => editMessage(msgDiv, responseIndex));
    wrapper.appendChild(msgDiv);
    wrapper.appendChild(avatar);
  } else {
    wrapper.appendChild(avatar);
    wrapper.appendChild(msgDiv);
  }

  chatWindow.appendChild(wrapper);
  chatWindow.scrollTop = chatWindow.scrollHeight;
}

function editMessage(msgDiv, responseIndex) {
  const originalText = msgDiv.textContent;
  const input = document.createElement("textarea");
  input.value = originalText;
  input.style.width = "100%";
  input.style.fontSize = "14px";
  input.style.borderRadius = "8px";
  input.style.padding = "6px";
  input.style.boxSizing = "border-box";

  msgDiv.replaceWith(input);
  input.focus();

  input.addEventListener("keydown", async (e) => {
    if (e.key === "Enter" && !e.shiftKey) {
      e.preventDefault();
      const newText = input.value;
      chatHistory[responseIndex].user = newText;

      const newMsg = document.createElement("div");
      newMsg.className = "message user";
      newMsg.textContent = newText;
      newMsg.style.cursor = "pointer";
      newMsg.title = "برای ویرایش کلیک کنید";
      newMsg.addEventListener("click", () => editMessage(newMsg, responseIndex));
      input.replaceWith(newMsg);

      await updateBotResponse(responseIndex);
    } else if (e.key === "Escape") {
      const originalMsg = document.createElement("div");
      originalMsg.className = "message user";
      originalMsg.textContent = originalText;
      originalMsg.style.cursor = "pointer";
      originalMsg.title = "برای ویرایش کلیک کنید";
      originalMsg.addEventListener("click", () => editMessage(originalMsg, responseIndex));
      input.replaceWith(originalMsg);
    }
  });
}

async function updateBotResponse(index) {
  const loadingMsg = document.createElement("div");
  loadingMsg.className = "message bot";
  loadingMsg.textContent = "⌛ بروزرسانی پاسخ Al.VIPZEXNET...";
  document.getElementById("chatWindow").appendChild(loadingMsg);

  try {
    const formData = new FormData();
    formData.append("userid", "user123");
    formData.append("prompt", chatHistory[index].user);
    formData.append("model", selectedModel);

    const res = await fetch("https://api2.api-code.ir/gpt-save-v2/", {
      method: "POST",
      body: formData
    });
    const data = await res.text();

    loadingMsg.remove();
    chatHistory[index].bot = data;

    const chatWindow = document.getElementById("chatWindow");
    const botMessageDiv = chatWindow.querySelectorAll(".message.bot")[index];
    if (botMessageDiv) botMessageDiv.parentElement.remove();

    addMessage(data, "bot", index);
  } catch (err) {
    loadingMsg.remove();
    addMessage("❌ خطا در بروزرسانی پاسخ Al.VIPZEXNET", "bot", index);
  }
}

async function sendMessage() {
  const input = document.getElementById("userInput");
  const text = input.value.trim();
  if (!text) return;

  const index = chatHistory.length;
  chatHistory.push({ user: text, bot: "" });

  addMessage(text, "user", index);
  input.value = "";
  input.style.height = "auto";

  const loadingMsg = document.createElement("div");
  loadingMsg.className = "message bot";
  loadingMsg.textContent = "⌛ در حال دریافت پاسخ از Al.VIPZEXNET...";
  document.getElementById("chatWindow").appendChild(loadingMsg);

  try {
    const formData = new FormData();
    formData.append("userid", "user123");
    formData.append("prompt", text);
    formData.append("model", selectedModel);

    const res = await fetch("https://api2.api-code.ir/gpt-save-v2/", {
      method: "POST",
      body: formData
    });
    const data = await res.text();

    loadingMsg.remove();
    chatHistory[index].bot = data;
    addMessage(data, "bot", index);
  } catch (err) {
    loadingMsg.remove();
    addMessage("❌ خطا در دریافت پاسخ از Al.VIPZEXNET", "bot", index);
  }
}
</script>
</body>
</html>
