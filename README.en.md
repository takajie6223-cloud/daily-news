# 📰 Daily News · 新闻日报

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/takajie6223-cloud/daily-news?style=flat-square)](https://github.com/takajie6223-cloud/daily-news/stargazers)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Read%20online-brightgreen)](https://takajie6223-cloud.github.io/daily-news/)

**[中文](README.md) | [English](README.en.md)**

> Know the world, one page a day. A bilingual daily news digest, typeset like a broadsheet newspaper.

This is a continuously updated **bilingual (Chinese / English) daily news site**: one issue per day, one static HTML page per language, published on GitHub Pages. It has run daily since **2026-11-07**, reaching **26 issues and 52 pages** as of 2026-12-02.

## 📖 Read online

👉 **https://takajie6223-cloud.github.io/daily-news/**

Every issue follows a fixed URL pattern — swap in the date and language to jump straight to any issue:

```
https://takajie6223-cloud.github.io/daily-news/YYYY-MM-DD-en.html   ← English
https://takajie6223-cloud.github.io/daily-news/YYYY-MM-DD-zh.html   ← 中文版
```

For example:

- [December 2, 2026 — English (No. 026)](https://takajie6223-cloud.github.io/daily-news/2026-12-02-en.html)
- [2026-12-02 中文版（第 026 期）](https://takajie6223-cloud.github.io/daily-news/2026-12-02-zh.html)
- [First issue, November 7, 2026 — English (No. 001)](https://takajie6223-cloud.github.io/daily-news/2026-11-07-en.html)

Tip: once an issue is open, the **EN / 中文** toggle at the top right switches languages in place — no need to edit the URL.

## 🗞️ What's in each issue

Every issue is laid out like a newspaper: a masthead, a front-page lead story with mini-heads, a market ticker (major index and oil closing data), then five fixed sections:

| Section | 栏目 | Coverage |
| --- | --- | --- |
| International | 国际要闻 | Major global events and diplomacy |
| China & Asia-Pacific | 中国与亚太 | News from China and the Asia-Pacific region |
| Economy & Markets | 经济与市场 | Macroeconomy, equities and commodities |
| Tech & Companies | 科技与公司 | Technology industry and company news |
| Worth a Look | 值得一看 | Interesting long reads and curiosities |

Each story cites its source and links to the original article, so you can always check the full text.

## ✨ Highlights

- **Newspaper layout**: masthead, display headline, two-column body text and section rules — it reads like a real paper
- **Bilingual editions**: every issue ships in Chinese and English with an in-page toggle (pure CSS, zero JavaScript)
- **Dark mode**: follows your system `prefers-color-scheme` and switches between light and dark paper automatically
- **Pure static, no build**: no framework, no bundler — one HTML file is one issue; open it and read, or save it for offline
- **Responsive**: single-column reflow on phones, with the ticker and section grids adapting to screen width
- **Complete archive**: every issue since day one is kept, and the filename is the date, so back-issues are easy to find

## 📁 File naming

Each issue is two files in the repository root (one per language):

```
2026-11-07-en.html   ← November 7, 2026 · English (No. 001)
2026-11-07-zh.html   ← 2026 年 11 月 7 日 · 中文版
2026-12-02-en.html   ← No. 026
2026-12-02-zh.html
```

The pattern is `YYYY-MM-DD-en.html` / `YYYY-MM-DD-zh.html`, with issue numbers counting up daily from the first edition.

## 🍴 Fork it and run your own daily

The setup is deliberately simple — anyone can copy it and publish their own digest:

1. **Fork this repository** to your GitHub account.
2. **Enable GitHub Pages**: go to `Settings → Pages`, choose `Deploy from a branch`, select the `main` branch and the `/ (root)` folder, then save. Your site goes live at `https://<your-username>.github.io/daily-news/` within a few minutes (the root path renders the README; individual issues are reached via the filename pattern above).
3. **Add an issue each day**: copy any existing issue HTML as a template, edit the content, name it `YYYY-MM-DD-en.html` / `YYYY-MM-DD-zh.html` and commit — no build step needed; Pages publishes it automatically.
4. Restyle freely: edit the `<style>` block for layout, rename sections in the nav and section headers. The whole site is just a folder of self-contained HTML files.

Local preview is just as easy: open any `.html` file in your browser, or serve the folder statically:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/2026-12-02-en.html
```

## ⚠️ About the content

This digest is an **AI-assisted** personal reading summary. Stories are drawn from public reporting by Reuters, Bloomberg, The Wall Street Journal, The New York Times, the Financial Times, the South China Morning Post, Nikkei Asia and others, then condensed by AI into Chinese and English editions. AI summaries can err or omit detail, so **please cross-check important facts against the original sources linked under each story** rather than treating this page as your only source.

## 💬 Feedback

Typos, dead links or layout suggestions are all welcome in [GitHub Issues](https://github.com/takajie6223-cloud/daily-news/issues).

## 📄 License

[MIT](LICENSE) © takajie6223-cloud. The layout and code are free to reuse; news content remains the property of its original publishers — this repository only summarizes and links to it.

---

⭐ If this daily is useful to you, a Star would mean a lot — it's what keeps the daily updates coming.
