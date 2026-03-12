# ✦ NOVA AI Agent

A free, fast AI agent powered by Groq + Llama 3.3 70B. Works anywhere!

---

## 🚀 Run Locally (Your PC)

**Requirements:** Node.js installed → https://nodejs.org

```bash
# 1. Open terminal / command prompt in this folder
node server.js

# 2. Open browser and go to:
http://localhost:3000
```

Anyone on your same WiFi can access it at:
```
http://YOUR_IP_ADDRESS:3000
```
(Find your IP: run `ipconfig` on Windows or `ifconfig` on Mac/Linux)

---

## 🌍 Deploy Free Online (Anyone in the World Can Access)

### Option 1: Render.com (Recommended — Free Forever)
1. Go to https://render.com → Sign up free
2. Click **New → Web Service**
3. Upload this folder or connect GitHub
4. Set **Start Command** to: `node server.js`
5. Click Deploy → Get a public URL like `https://nova-xxx.onrender.com`

### Option 2: Railway.app
1. Go to https://railway.app → Sign up free
2. Click **New Project → Deploy from folder**
3. Upload this folder
4. Done — get a public URL instantly

### Option 3: Glitch.com (Easiest)
1. Go to https://glitch.com → New Project → Import from GitHub or upload
2. Upload server.js, index.html, package.json
3. Your app is live at `https://your-project.glitch.me`

---

## 📁 Files
- `server.js` — Node.js backend (proxy server, hides API key)
- `index.html` — Frontend UI
- `package.json` — Project config
