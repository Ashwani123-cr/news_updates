# 📡 SIGNAL — Hacker News Reader

> A fast, beautiful, zero-dependency news reader — works offline with seeded data, upgrades to live when online.

![HTML](https://img.shields.io/badge/HTML-single%20file-ff6b2b?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla%20ES6-ffaa00?style=flat-square&logo=javascript&logoColor=black)
![API](https://img.shields.io/badge/API-HN%20Algolia-ff6b2b?style=flat-square)
![No Key](https://img.shields.io/badge/API%20Key-not%20required-00c896?style=flat-square)
![Offline](https://img.shields.io/badge/Offline-seeded%20data-blue?style=flat-square)

---

## 🧠 What Is This?

**SIGNAL** is a single-file HTML news reader that fetches real-time articles from [Hacker News](https://news.ycombinator.com) using the free [Algolia HN API](https://hn.algolia.com/api).

- ✅ **No API key** needed — completely free
- ✅ **No installation** — just open the HTML file
- ✅ **Works offline** — seeded articles load instantly with no internet
- ✅ **Live upgrade** — automatically replaces seeded data with fresh API results when online
- ✅ Filter by topic: AI, War, JS, CSS, Startup, Science, Tech
- ✅ **Search any custom topic** using the search bar

---

## 🚀 Quick Start

```bash
# Clone the repo
git clone https://github.com/your-username/signal-news.git

# Open in browser — done! No server needed.
open news-app.html
```

Or just **download `news-app.html`** and double-click it.

---

## ⚡ How the Seeded + Live System Works

This app uses a two-step loading strategy so it **never shows a blank page**:

```
User opens page / clicks a topic
         ↓
📦 Seeded data renders INSTANTLY
   (no loading spinner, no waiting)
         ↓
🌐 Live API fetches in the background
         ↓
   Got results? → Replaces cards with live data  →  shows 🟢 Live
   No internet? → Keeps seeded data silently      →  shows 📦 Seeded
```

The **result count badge** always tells you which mode you're in:
- `🟢 Live` — fresh data from Hacker News API
- `📦 Seeded` — offline fallback data built into the app

---

## 📦 Seeded Data Included

6 realistic articles are pre-loaded for each topic:

| Topic | Articles |
|-------|----------|
| Technology | SQLite, Linux kernel, Cloudflare Workers, Git… |
| AI | GPT-5, AlphaFold 3, Mistral vs LLaMA, RAG… |
| War | Ukraine drones, satellite warfare, Gaza ceasefire… |
| JavaScript | Bun 1.2, TypeScript 5.5, Node.js 22 LTS… |
| CSS | Subgrid, `@scope`, CSS anchor positioning… |
| Startup | YC W25, Stripe engineering, Paul Graham essays… |
| Science | Artemis III, CRISPR, James Webb, room-temp superconductor… |

---

## 🐛 Bugs Fixed From Original Code

| Bug | Original | Fixed |
|-----|----------|-------|
| Variable name mismatch | `newsContainer` (undefined) | Renamed consistently to `grid` |
| No URL encoding | `fetch(url + topic)` | `encodeURIComponent(topic)` |
| No loading state | `innerHTML = "Loading..."` | Skeleton shimmer animation |
| No empty state | Silent empty render | "No results" message |
| No HTTP error check | Only caught `fetch` errors | Checks `res.ok` before parsing |
| Blank on no internet | Hard error shown | Falls back to seeded data silently |

---

## ✨ Features

| Feature | Details |
|---------|---------|
| 📦 Seeded Data | 42 built-in articles across 7 topics — works offline |
| 🟢 Live Upgrade | Auto-replaces seeded with fresh API data when online |
| 🗂 Topic Buttons | One-click filters for 7 categories |
| 🔍 Custom Search | Type any query + press Enter |
| ⚡ Skeleton Loading | Shimmer cards for topics with no seeded data |
| 📰 Article Cards | Domain, date, author, upvote count, read link |
| 🎨 Dark UI | Editorial dark theme with orange accent |
| 📱 Responsive | Mobile, tablet, and desktop ready |

---

## 🗂 File Structure

```
signal-news/
├── news-app.html    ← Entire app (HTML + CSS + JS in one file)
└── README.md        ← This file
```

No frameworks. No `node_modules`. No build step. Just one file.

---

## 🛠 How It Works

### The Fetch Function

```js
async function fetchNews(topic) {
  // Step 1: show seeded data IMMEDIATELY
  const seedKey = Object.keys(SEEDED).find(
    k => k.toLowerCase() === topic.toLowerCase()
  );
  if (seedKey) {
    renderNews(SEEDED[seedKey], true);   // instant, no wait
  } else {
    showSkeletons(6);                    // show shimmer if no seed
  }

  // Step 2: fetch live data in the background
  try {
    const res = await fetch(`https://hn.algolia.com/api/v1/search?query=${topic}`);
    if (!res.ok) throw new Error();
    const data = await res.json();
    if (data.hits.length > 0) renderNews(data.hits, false);  // upgrade to live
  } catch {
    // silently keep seeded data if network fails
  }
}
```

### The Seeded Data Object

```js
const SEEDED = {
  Technology: [
    { title: "Why SQLite is Taking Over the World", url: "https://sqlite.org/...", author: "drhipp", points: 1520, created_at: "2024-10-18T..." },
    // ... 5 more articles
  ],
  AI: [ /* 6 articles */ ],
  // ... 5 more topics
};
```

Each seeded article has the same shape as a real HN API response — so the same `renderNews()` function handles both.

### Why Two Fields? (`title` vs `story_title`)

```js
const title = article.title || article.story_title;
const url   = article.url   || article.story_url;
```

HN has different post types:
- **Regular stories** → use `title` and `url`
- **Ask HN / Show HN** → use `story_title` and `story_url`

We check both fields so no article is missed.

---

## 🎨 Customization

### Add a New Topic Button
```html
<!-- In the .topic-bar section of the HTML -->
<button class="topic-btn" data-topic="Climate">Climate</button>
```

### Add Seeded Data for Your Topic
```js
// In the SEEDED object in the <script>
Climate: [
  { title: "Arctic Ice Hits Record Low", url: "https://noaa.gov/...", author: "noaa", points: 1200, created_at: "2024-10-01T00:00:00Z" },
  // add more...
]
```

### Change the Default Topic
```js
fetchNews("Technology");   // ← bottom of <script>, change this
```

### Change Colors
```css
:root {
  --accent:  #ff6b2b;   /* orange — buttons, hover, links */
  --accent2: #ffaa00;   /* gold — upvote count */
  --bg:      #0a0a0a;   /* page background */
}
```

---

## 🔧 Troubleshooting

| Problem | Fix |
|---------|-----|
| Blank page | Make sure you opened `news-app.html`, not the old broken file |
| Still seeing `newsContainer` error | You opened the original code, not this fixed version |
| Stuck on `📦 Seeded` badge | No internet — seeded data is showing as fallback (this is correct behavior) |
| Custom search shows no results | Try a broader term — the HN API searches titles only |
| Layout broken | Use a modern browser: Chrome, Firefox, or Edge |

---

## 📚 API Reference

**Base URL:** `https://hn.algolia.com/api/v1`

| Endpoint | Description |
|----------|-------------|
| `GET /search?query=AI` | Search by keyword |
| `GET /search?query=AI&hitsPerPage=50` | Control result count (max 1000) |
| `GET /search?query=AI&tags=story` | Stories only |

Full docs: [hn.algolia.com/api](https://hn.algolia.com/api) — free, no auth required.

---

## 🧱 Tech Stack

| Technology | Purpose |
|-----------|---------|
| HTML5 | Structure |
| CSS3 (variables, grid, keyframes) | Dark theme, skeleton shimmer, card grid |
| Vanilla JavaScript ES6+ | Fetch, DOM, events, seeded data |
| HN Algolia API | Free real-time Hacker News data |
| Google Fonts (Bebas Neue + DM Sans) | Typography |

---

## 📄 License

MIT — free to use, modify, and share.

---

<p align="center">📡 SIGNAL — Built for speed. Works offline. No key. No install.</p>
