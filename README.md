<div align="center">

# 🔎 DorkHelper

**Generate ready-to-run GitHub, Sourcegraph, Google and Bing dorks for any target.**
A single-file helper for bug bounty hunters and pentesters.

![HTML5](https://img.shields.io/badge/HTML5-single%20file-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub](https://img.shields.io/badge/GitHub-Code%20Search-181717?style=for-the-badge&logo=github&logoColor=white)
![Sourcegraph](https://img.shields.io/badge/Sourcegraph-supported-A112FF?style=for-the-badge&logo=sourcegraph&logoColor=white)
![Google](https://img.shields.io/badge/Google-dorks-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Bing](https://img.shields.io/badge/Bing-dorks-258FFA?style=for-the-badge)

<br>

<!-- Replace with a screenshot of the tool -->
<img src="assets/screenshot.png" alt="DorkHelper screenshot" width="760">

[How it works](#-how-it-works) · [Features](#-features) · [Usage](#-usage) · [Dork categories](#-dork-categories) · [Customize](#-customize) · [Responsible use](#%EF%B8%8F-responsible-use)

</div>

---

## 💡 What is it?

Recon means writing the same search queries over and over. **DorkHelper** builds them for you.

Type a target domain, pick a tab, and get a list of dorks for **GitHub Code Search**, **Sourcegraph**, **Google** or **Bing**. Every row opens the search in a new tab.

It only builds queries and links out. It doesn't scan anything, bypass rate limits or send requests on your behalf.

## ⚙️ How it works

```mermaid
flowchart LR
    A[🎯 Enter domain] --> B[🗂️ Pick a tab]
    B --> C[⚡ Dorks generated live]
    C --> D[🐙 GitHub and Sourcegraph]
    C --> E[🌐 Google or Bing]
    C --> F[📋 Copy queries]
```

## ✨ Features

| | |
|---|---|
| ⚡ **Live results** | The list updates as you type, switch tabs or toggle a category. |
| 🧭 **Three tabs** | **GitHub & Sourcegraph**, **Google** and **Bing**, all sharing the same domain field. |
| 🔗 **One-click search** | Every dork has a button that runs it on the matching engine. |
| 🔄 **Sourcegraph translation** | `org:` and `filename:` are converted to `repo:` and `file:`. Best effort, so double-check complex queries. |
| 🪄 **Bing translation** | `ext:` becomes `filetype:`, and alternatives are grouped as `site:domain (a OR b)` so results stay on the target. |
| 📋 **Copy one or all** | Copy a single query, or every query on the current tab. |
| 📦 **Single file** | One HTML file. No build step, no backend, no install. |

---

## 🚀 Usage

**Option 1: run locally**

1. Download `dorkhelper.html`
2. Open it in a modern browser

**Option 2: host it on GitHub Pages**

1. Push the file to your repo (rename it to `index.html` if you want it at the root URL)
2. Go to **Settings → Pages** and select your branch
3. Open the published URL

**Then:**

1. Enter the **target domain** (e.g. `example.com`)
2. Pick a tab
3. On the GitHub tab, enter the **GitHub org** (e.g. `example-corp`, optional) and tick the categories you want
4. Click a **Run on** button on any row, or copy the query

> 💡 For Google and Bing, use a bare domain such as `example.com`, not a URL with `https://`.

> 💡 If you leave the fields empty, `example.com` and `target-org` are used as placeholders. Fill them in before running anything.

> 💡 GitHub code search requires you to be signed in to GitHub.

---

## 🗂️ Dork categories

### GitHub and Sourcegraph

| Category | Default | Example query |
|---|:---:|---|
| 📄 Sensitive files | ✅ | `org:target-org filename:.env` |
| 🔑 Keys & credentials | ✅ | `org:target-org "BEGIN RSA PRIVATE KEY"` |
| 🧬 Leaked git credentials | ✅ | `org:target-org filename:.git-credentials` |
| 🔍 General code search | ✅ | `org:target-org "example.com"` |
| 🚪 Admin/login panels | | `org:target-org "wp-admin" "password"` |
| 🐞 Debug/error configs | | `org:target-org "APP_DEBUG=true"` |
| 📊 CI & dashboard configs | | `org:target-org filename:Jenkinsfile "password"` |
| 📝 Pastebin/Trello mentions | | `org:target-org "pastebin.com"` |
| 🌐 Subdomain/endpoint discovery | | `org:target-org "example.com.internal"` |

There are 30 queries across 9 categories. Categories marked ✅ are enabled by default.

### Google and Bing

12 queries each, covering:

| Area | Example query |
|---|---|
| 📄 Exposed file types | `site:example.com ext:log \| ext:txt \| ext:conf` |
| ↪️ Redirect and URL parameters | `site:example.com inurl:url= \| inurl:return=` |
| 📚 API docs | `site:example.com inurl:swagger \| inurl:api-docs` |
| 📁 Directory listings | `site:example.com intitle:"index of"` |

The examples are shortened. The tool generates the full queries. See also [taksec's Google dorks](https://taksec.github.io/google-dorks-bug-bounty/).

---

## 🛠️ Customize

Everything lives in the one HTML file:

- **GitHub dorks:** change the lists inside `buildDorks()`
- **Google and Bing dorks:** change the list inside `buildWebDorks()`
- **Add a category:** add an entry to `CATS`, a label to `LABELS`, and a list in `buildDorks()`
- **Change colors:** edit the CSS variables at the top (`--amber`, `--bg`, `--panel`, ...)

---

## 🔒 Privacy

- The page loads the **Inter** and **JetBrains Mono** fonts from Google Fonts
- Your domain and org go into the links, and are sent to a search engine only when you open one

---

## ⚖️ Responsible use

Use this tool only for authorized security research and bug bounty work. Stay **in scope**, and only test targets you have permission to test.

If you find exposed secrets, don't use them. Report them to the owner through the proper channel.

<div align="center">
<sub>One domain, four search engines, zero retyping. 🔎</sub>
</div>
