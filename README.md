# ⚡ APEX Intelligence — Market Command Center

> **AI-powered real-time market news intelligence platform for professional traders.**  
> Built with Claude AI · Deployable to GitHub Pages in 5 minutes · Zero backend required

![APEX Intelligence](https://img.shields.io/badge/APEX-Intelligence-c9a84c?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIj48cmVjdCB3aWR0aD0iMTAwIiBoZWlnaHQ9IjEwMCIgcng9IjE2IiBmaWxsPSIjYzlhODRjIi8+PC9zdmc+)
![Claude](https://img.shields.io/badge/Powered%20by-Claude%20AI-orange?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-blue?style=for-the-badge)

---

## 🚀 Deploy in 5 Minutes

### Step 1 — Fork or Create the Repository

**Option A: Fork this repo**
1. Click the **Fork** button at the top right of this page
2. Name it anything you want (e.g. `apex-intelligence`)

**Option B: Create a new repo from scratch**
1. Go to [github.com/new](https://github.com/new)
2. Name your repo (e.g. `apex-intelligence`)
3. Set it to **Public** *(GitHub Pages requires public repos on the free plan)*
4. Click **Create repository**
5. Upload the `index.html` file from this project

---

### Step 2 — Enable GitHub Pages

1. Go to your repo → **Settings** tab
2. In the left sidebar, click **Pages**
3. Under **Source**, select **GitHub Actions**
4. Click **Save**

That's it! GitHub Pages is now configured to auto-deploy every time you push to `main`.

---

### Step 3 — Push the Files

If you created a new repo, upload these files:
```
apex-intelligence/
├── index.html                          ← Main application
├── README.md                           ← This file
└── .github/
    └── workflows/
        └── deploy.yml                  ← Auto-deploy workflow
```

**Via GitHub web interface:**
- Go to your repo → **Add file** → **Upload files**
- Drag and drop the files
- Commit to `main`

**Via Git CLI:**
```bash
git clone https://github.com/YOUR_USERNAME/apex-intelligence
cd apex-intelligence
# copy your files here
git add .
git commit -m "🚀 Initial deploy — APEX Intelligence"
git push origin main
```

---

### Step 4 — Watch It Deploy

1. Go to your repo → **Actions** tab
2. You'll see the **Deploy APEX Intelligence to GitHub Pages** workflow running
3. In ~60 seconds, it turns green ✅

---

### Step 5 — Open Your Live Site

Your site will be live at:
```
https://YOUR_USERNAME.github.io/REPO_NAME/
```

Example: `https://johndoe.github.io/apex-intelligence/`

---

## 🔑 Getting Your Anthropic API Key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up or log in
3. Navigate to **Settings → API Keys**
4. Click **Create Key**
5. Copy the key (starts with `sk-ant-api03-...`)
6. Paste it into APEX Intelligence when prompted

**Your API key is stored only in your browser's localStorage** — it never leaves your device or gets sent to any third-party server.

---

## ✨ Features

| Feature | Description |
|---|---|
| 📡 **Live AI News Feed** | 10 market stories generated and analyzed by Claude AI |
| 🔴 **Breaking Alerts** | High-impact stories flagged with urgency scoring |
| 📊 **Sentiment Analysis** | Bullish/Bearish/Neutral scoring per story |
| 💬 **APEX AI Chat** | Ask any market question, get instant AI analysis |
| 📈 **Sector Heatmap** | Real-time sector performance overview |
| ⚡ **Market Sentiment Gauge** | Aggregated sentiment index from all stories |
| 🔍 **Search & Filter** | Filter by category, sort by impact, search headlines |
| ⏱ **Auto-Refresh** | Feed refreshes every 3 minutes automatically |
| 🎯 **Executive Briefing** | AI-synthesized 3-sentence market summary |
| 📱 **Responsive Design** | Works on desktop, tablet, and mobile |

---

## 🏗 Architecture

```
Browser → Anthropic API (Claude Sonnet)
              ↕
         Your API Key (stored in localStorage)
              ↕
         GitHub Pages (static hosting — FREE)
```

**Zero backend. Zero server. Zero cost to host.**  
You only pay for the Anthropic API calls you make.

---

## 💰 Estimated API Costs

| Usage | Estimated Cost |
|---|---|
| One news refresh (10 stories + briefing) | ~$0.008 |
| 10 refreshes/day | ~$0.08/day |
| One AI chat question | ~$0.002 |
| Heavy use (50 refreshes + 20 questions/day) | ~$0.45/day |

*Based on Claude Sonnet pricing. Very affordable for professional use.*

---

## 🔧 Customization

### Change the watchlist
Edit the `watchlist` array in `index.html`:
```javascript
const watchlist = [
  {sym:'AAPL', name:'Apple Inc.', price:'213.47', chg:'+2.11%', up:true},
  // Add your own tickers here
];
```

### Change auto-refresh interval
```javascript
setInterval(loadNews, 180000); // 180000ms = 3 minutes
```

### Change news categories or prompts
Edit the `prompt` variable inside the `loadNews()` function.

### Add custom alerts
Edit the `staticAlerts` array:
```javascript
const staticAlerts = [
  {type:'danger', icon:'⚡', text:'Your custom alert here', time:'Now'},
];
```

---

## 🔒 Security Notes

- Your API key is stored in **browser localStorage only**
- The key is never sent to any server other than `api.anthropic.com`
- Each user enters their own key — you don't need to share yours
- To clear your key, click the **🔑 KEY** button in the header
- Use the **Anthropic Console** to set usage limits and rate limits on your key

---

## 📄 License

MIT License — free to use, modify, and deploy commercially.

---

## 🤝 Contributing

Pull requests welcome! Ideas for improvement:
- Real-time price data integration (via free APIs like Yahoo Finance)
- Portfolio tracking
- Email/Slack alerts for breaking news
- Custom watchlist editor UI
- Dark/light mode toggle
- News archiving with localStorage

---

Built with ❤️ using [Claude AI](https://anthropic.com) · Hosted free on [GitHub Pages](https://pages.github.com)
