# 📰 新闻日报 · Daily News

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/takajie6223-cloud/daily-news?style=flat-square)](https://github.com/takajie6223-cloud/daily-news/stargazers)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-在线阅读-brightgreen)](https://takajie6223-cloud.github.io/daily-news/)

**[中文](README.md) | [English](README.en.md)**

> 一天一页，看懂世界。每天一份中英双语新闻日报，做成老报纸的样子。

这是一个持续更新的**双语（中文 / English）新闻日报站**：每天一期、每种语言一页，纯静态 HTML 发布在 GitHub Pages 上。自 **2026-11-07** 创刊以来逐日更新，截至 2026-12-02 已发布 **26 期、52 个页面**。

## 📖 在线阅读

👉 **https://takajie6223-cloud.github.io/daily-news/**

每一期的地址遵循固定规律，把日期和语言换掉即可直达任意一期：

```
https://takajie6223-cloud.github.io/daily-news/YYYY-MM-DD-zh.html   ← 中文版
https://takajie6223-cloud.github.io/daily-news/YYYY-MM-DD-en.html   ← English 版
```

例如：

- [2026-12-02 中文版（第 026 期）](https://takajie6223-cloud.github.io/daily-news/2026-12-02-zh.html)
- [2026-12-02 English (No. 026)](https://takajie6223-cloud.github.io/daily-news/2026-12-02-en.html)
- [创刊号 2026-11-07 中文版（第 001 期）](https://takajie6223-cloud.github.io/daily-news/2026-11-07-zh.html)

小技巧：打开任意一期后，页面右上角有 **EN / 中文** 切换按钮，不用改地址就能在两个语言版本之间切换。

## 🗞️ 每期有什么

每一期都按报纸的版式编排：报头（masthead）、头版头条 + 小标题新闻、市场行情条（主要股指与油价收盘数据），然后是五个固定栏目：

| 栏目 | Section | 内容 |
| --- | --- | --- |
| 国际要闻 | International | 全球重大事件与外交动态 |
| 中国与亚太 | China & Asia-Pacific | 中国及亚太地区要闻 |
| 经济与市场 | Economy & Markets | 宏观经济、股市与大宗商品 |
| 科技与公司 | Tech & Companies | 科技行业与公司动态 |
| 值得一看 | Worth a Look | 有意思的长读与冷知识 |

每条新闻都标注来源并附原文链接，方便点开核对全文。

## ✨ 特点

- **报纸版式**：报头、头条大标题、双栏正文、栏目分隔线，读起来像翻一份真正的报纸
- **中英双版**：每期同时有中文版和英文版，页面内一键切换（纯 CSS 实现，零 JavaScript）
- **深色模式**：跟随系统 `prefers-color-scheme` 自动切换浅色 / 深色纸面
- **纯静态、零构建**：没有框架、没有打包工具，一个 HTML 文件就是一期，打开即读，离线保存也能看
- **响应式排版**：手机上自动单栏重排，行情条与栏目网格自适应
- **逐日归档**：从创刊号起每一期都保留，文件名即日期，方便回溯查阅

## 📁 文件命名约定

仓库根目录下每一期是两个文件（中文 / 英文各一）：

```
2026-11-07-zh.html   ← 2026 年 11 月 7 日 · 中文版（第 001 期）
2026-11-07-en.html   ← 2026 年 11 月 7 日 · English 版
2026-12-02-zh.html   ← 第 026 期
2026-12-02-en.html
```

格式为 `YYYY-MM-DD-zh.html` / `YYYY-MM-DD-en.html`，期号从创刊日起逐日递增。

## 🍴 Fork 一份，办你自己的日报

这个仓库的玩法很简单，任何人都可以复制一份办自己的日报：

1. **Fork 本仓库**到你的 GitHub 账号。
2. **开启 GitHub Pages**：进入仓库 `Settings → Pages`，Source 选 `Deploy from a branch`，分支选 `main`、目录选 `/ (root)`，保存。几分钟后你的日报站就上线了，地址是 `https://<你的用户名>.github.io/daily-news/`（根路径会渲染 README，单期通过上面的文件名规律直达）。
3. **每天加一期**：复制任意一期 HTML 作为模板，改好内容后按 `YYYY-MM-DD-zh.html` / `YYYY-MM-DD-en.html` 命名提交即可——不需要任何构建步骤，提交后 Pages 会自动发布。
4. 想改版式就改 HTML 里的 `<style>`；想换栏目名就改导航与栏目头。整个站就是一堆自包含的 HTML 文件，怎么改都行。

本地预览也一样简单：直接用浏览器打开任意一个 `.html` 文件，或者在仓库目录起一个静态服务器：

```bash
python3 -m http.server 8000
# 然后打开 http://localhost:8000/2026-12-02-zh.html
```

## ⚠️ 内容说明

本日报是 **AI 辅助整理**的个人阅读摘要：新闻素材来自路透社、彭博、华尔街日报、纽约时报、金融时报、南华早报、日经亚洲等公开报道，由 AI 归纳成中文与英文两个版本。AI 摘要可能出错或遗漏细节，**重要事实请通过每条新闻附带的原文链接与原始出处交叉核对**，不要把本页作为唯一信息来源。

## 💬 反馈

发现错别字、链接失效或对版式有建议，欢迎到 [GitHub Issues](https://github.com/takajie6223-cloud/daily-news/issues) 留言。

## 📄 许可证

[MIT](LICENSE) © takajie6223-cloud。版式与代码可自由复用；新闻内容版权归各原始出处所有，本仓库仅作摘要与链接引用。

---

⭐ 如果这份日报对你有帮助，欢迎点一个 Star 支持——这也是我继续每天更新的动力。
