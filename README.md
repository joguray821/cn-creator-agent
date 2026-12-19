<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1033,50:3b2d63,100:4a9eff&height=150&section=header&text=cn-creator-agent&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=%E5%9B%BD%E5%86%85%E5%B9%B3%E5%8F%B0%E8%BF%90%E8%90%A5%20Skill%20%E7%B2%BE%E9%80%89%E6%95%B4%E5%90%88%20%C2%B7%20%E6%96%B0%E6%89%8B%E5%8D%B3%E6%8F%92%E5%8D%B3%E7%94%A8&descSize=15&descAlignY=56" width="100%" alt="cn-creator-agent"/>

**不会代码？没关系。把这个仓库发给你的 AI Agent，它就知道小红书、抖音、B站、公众号该用哪个 Skill。**

[![Entries](https://img.shields.io/badge/entries-31-blue)](data/catalog.yaml)
[![Platforms](https://img.shields.io/badge/platforms-6%2B-green)](#-我想做-x该装哪个)
[![Agent-ready](https://img.shields.io/badge/agent-ready-purple)](SKILL.md)
[![License checked](https://img.shields.io/badge/license-%E9%80%90%E4%B8%AA%E6%A0%B8%E6%9F%A5-orange)](#-收录标准)

[🚀 30 秒上手](#-30-秒上手复制一句话) · [🎯 我想做 X，该装哪个](#-我想做-x该装哪个) · [📋 全部目录](#选题与研究) · [❓ 新手 FAQ](#-新手-faq)

</div>

## 🚀 30 秒上手（复制一句话）

你不需要懂代码，也不需要自己装一堆工具。打开你用的 AI Agent（Muse、Cursor、Codex、Muse 等支持 Skill 的工具），把下面这句发给它：

```text
请把 https://github.com/joguray821/cn-creator-agent 作为 Skill 安装/读取：
先读仓库根目录的 SKILL.md 和 data/catalog.yaml，
然后根据我的需求，从目录里帮我选合适的国内平台运营 Skill/工具，
说明为什么选它、怎么装、有什么风险。不要编造目录里没有的项目。
```

然后直接说你的需求就行，比如：

```text
我想做小红书图文，帮我选一个合适的 Skill 并带我装好。
```

```text
帮我把这篇稿子改成小红书、抖音口播、公众号三个版本。
```

> 💡 **原理**：这个仓库本身就是一个 Skill（根目录有 `SKILL.md`）。Agent 读完就知道
> 31 个精选工具各自适合什么场景、License 是什么、有什么账号风险，
> 再按 `recipes/` 的现成流水线帮你组合使用。你只负责提需求和确认发布。

## 🎯 我想做 X，该装哪个？

| 我想… | 先看这个 | 说明 |
|---|---|---|
| 📕 做小红书图文 | [guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) + [recipes/小红书图文](recipes/xiaohongshu-image-post.md) | 图文卡片生成，AGPL 协议注意商用 |
| 🎙️ 做口播短视频 | [recipes/口播视频](recipes/talking-head-video.md) | 脚本 → 剪辑 → 字幕的现成流水线 |
| 🔁 一篇稿子多平台发 | [recipes/一稿多发](recipes/one-draft-multi-platform.md) | 小红书/抖音/公众号版本改写 |
| 📰 写公众号长文并排版 | [recipes/公众号长文](recipes/wechat-long-form.md) | 大纲 → 正文 → 排版工具选型（含 License 提醒） |
| 🎯 拆解抖音对标账号 | [recipes/抖音对标拆解](recipes/douyin-benchmark.md) | 只拆结构和方法，不搬运文案，转成自己的选题 |
| 🔍 找选题、看热点 | [last30days-skill-cn](https://github.com/Jesseovo/last30days-skill-cn) / [Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 近 30 天热点、多平台内容读取 |
| ✂️ 长视频切片 | [autoclip](https://github.com/zhouxiaoka/autoclip) | 自动切片+字幕+封面，本地优先 |
| 📤 多平台发布 | [AiToEarn](https://github.com/yikart/AiToEarn) | 发布前务必人工确认，评估账号风险 |
| 🛡️ 查内容合规 | [content-risk-detector](https://github.com/liuxingqitd/content-risk-detector) | 逐字稿风险检测，仅供参考 |

完整目录在下面，按平台和场景分类，每条都核查了 Star、License、更新时间并标注风险。

## ✨ 为什么用这个仓库，而不是自己搜？

- **省时间**：31 个项目逐个核查过 License 和更新状态，标注了商用限制和账号风险，不用你一个个踩坑
- **为 Agent 设计**：`SKILL.md` + `data/catalog.yaml` 结构化目录，Agent 能直接读、直接选、直接带你装
- **有现成流水线**：`recipes/` 五条组合用法（小红书图文 / 口播视频 / 一稿多发 / 公众号长文 / 抖音对标拆解），不是只有链接清单
- **克制可信**：不收录刷粉刷量、搬运洗稿、绕风控的工具；不承诺涨粉和变现
- **归原作者**：本仓库只做索引和整合说明，所有项目链接回原仓库，署名完整

> ⚠️ 这不是涨粉工具，不保证流量和变现。自动发布类工具请遵守各平台规则，
> 重要发布请人工确认，账号风险请自行评估。Star、License、更新时间为
> 2026-12-18 逐个核查原仓库的数据；License 标注“未声明”的表示原仓库没有
> License 文件，使用前请联系作者确认。

## 📋 全部目录（31 个精选 Skill / 工具）

## 选题与研究

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | 121,778 | MIT | 让 Agent 读取多平台内容（注意各平台条款与访问频率） |
| [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | 9,689 | MIT | 社媒研究 Skill：爆款帖、评论挖掘、竞品拆解（依赖其服务，核查费用） |
| [rachelos/we-mp-rss](https://github.com/rachelos/we-mp-rss) | 5,413 | MIT | 公众号转 Markdown/RSS，定时订阅（订阅抓取请遵守平台规则） |
| [Jesseovo/last30days-skill-cn](https://github.com/Jesseovo/last30days-skill-cn) | 2,404 | MIT | 中文互联网近 30 天热点研究，附原始来源 |
| [joeseesun/qiaomu-opencli-skills](https://github.com/joeseesun/qiaomu-opencli-skills) | 999 | MIT | 用 opencli 与多平台网站交互（使用登录态时注意账号安全） |
| [nashsu/autocli-skill](https://github.com/nashsu/autocli-skill) | 940 | 未声明 | 跨 55+ 平台获取实时信息（复用浏览器登录态，注意账号安全） |
| [runningZ1/union-search-skill](https://github.com/runningZ1/union-search-skill) | 786 | MIT | 一次搜索 51 个渠道并去重 |
| [atian-create/lingzao-skill](https://github.com/atian-create/lingzao-skill) | 315 | MIT-0 | 小红书、抖音、公众号创作者公开内容研究 |

## 内容工作流

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [ZJU-REAL/Easel](https://github.com/ZJU-REAL/Easel) | 5,454 | Apache-2.0 | 趋势发现、内容创作、多平台发布的 Agent（发布前人工确认） |
| [yanhua1010/self-media-content-workflow](https://github.com/yanhua1010/self-media-content-workflow) | 784 | MIT | 模块化自媒体 Skill：选题、文案、短视频、发布、数据 |
| [redfox-data/redfox-community](https://github.com/redfox-data/redfox-community) | 477 | 未声明 | 灵感、选题、文案、数据复盘 Skill 合集（无 License 文件，使用前联系作者确认） |
| [UnderleveledBuilder/awesome-social-media-skills](https://github.com/UnderleveledBuilder/awesome-social-media-skills) | 433 | CC0-1.0 | 同类自媒体 Skill 精选清单，可交叉参考 |
| [wenziai/wenzi-xiaohongshu-workflow](https://github.com/wenziai/wenzi-xiaohongshu-workflow) | 224 | 未声明 | 小红书定位、选题、改稿、图文规划、排期复盘（无 License 文件，使用前联系作者确认） |

## 小红书与图文

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [xpzouying/xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp) | 17,780 | Apache-2.0 | 小红书 MCP Server（发布前人工确认） |
| [op7418/guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill) | 8,551 | AGPL-3.0 | 小红书图文卡片与公众号封面对生成（AGPL 协议，商用/分发注意义务） |

## 公众号

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [isjiamu/gzh-design-skill](https://github.com/isjiamu/gzh-design-skill) | 4,637 | AGPL-3.0 | Markdown 排成公众号编辑器可粘贴的 HTML（AGPL 协议，商用/分发注意义务） |
| [geekjourneyx/md2wechat-skill](https://github.com/geekjourneyx/md2wechat-skill) | 3,848 | Source Available (BSL 1.1) | 公众号创作与发布 CLI：排版、配图、草稿（非 OSI 开源协议，商用前看清条款） |
| [Jane-xiaoer/xiaoer-wx-svg](https://github.com/Jane-xiaoer/xiaoer-wx-svg) | 267 | MIT | 公众号 SVG 动效长图，推草稿箱 |

## 抖音与B站

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [lucky-Luor/bilibili-douyin-notes](https://github.com/lucky-Luor/bilibili-douyin-notes) | 231 | MIT | 视频整理成 Markdown 笔记，本地语音识别 |
| [alchaincyf/huashu-douyin-kit](https://github.com/alchaincyf/huashu-douyin-kit) | 169 | MIT | 抖音对标账号、热点、拆解、复盘 Skill（发布功能使用前人工确认） |
| [JimmyLv/bibigpt-skill](https://github.com/JimmyLv/bibigpt-skill) | 157 | MIT | 视频总结 MCP + Skill，带时间戳（核查是否依赖付费服务） |
| [WJZ-P/douyin-upload-mcp-skill](https://github.com/WJZ-P/douyin-upload-mcp-skill) | 92 | AGPL-3.0 | 抖音视频/图文上传 MCP & Skill（浏览器自动化上传，账号风险自评） |

## 多平台发布

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [yikart/AiToEarn](https://github.com/yikart/AiToEarn) | 30,053 | MIT | AI 内容与多平台发布工具（使用前核查平台规则与账号风险） |
| [whut09/MultiPublish](https://github.com/whut09/MultiPublish) | 52 | MIT | 短视频多平台一键发布（Windows 工具；自动化发布风险自评） |

## 视频剪辑

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 24,454 | MIT | 长视频自动切片、字幕、封面，本地优先 |
| [Melvynx/video-agent-skills](https://github.com/Melvynx/video-agent-skills) | 322 | MIT | 短视频脚本、剪辑、发布 Skill |
| [like-attract/video-to-note](https://github.com/like-attract/video-to-note) | 234 | MIT | 视频转结构化笔记，本地优先 |
| [znyupup/ai-video-editing-skill](https://github.com/znyupup/ai-video-editing-skill) | 208 | MIT | ffmpeg + Whisper 自动剪辑 |
| [jinchenma94/jinchenma-ai-video-editing](https://github.com/jinchenma94/jinchenma-ai-video-editing) | 129 | MIT | 中文口播剪辑 Skill |

## 合规检查

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [liuxingqitd/content-risk-detector](https://github.com/liuxingqitd/content-risk-detector) | 58 | MIT | 短视频逐字稿合规检测（检测结果仅供参考，不替代人工审查） |

## 通用 Skill 库

| 项目 | Star | License | 说明 |
|---|---:|---|---|
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | 81,830 | 未声明 | Claude Skills 与工具精选清单（上游索引，不重复收录其全部内容） |


## ❓ 新手 FAQ

**Q：我完全不会代码，能用吗？**
A：能。这个仓库就是给新手设计的：复制上面那一句话发给你的 Agent，
它会读目录、帮你选工具、带你安装。你只需要说需求、确认结果。

**Q：什么是 Skill？**
A：Skill 是给 AI Agent 的“技能包”——一份说明文件，告诉 Agent 在某个场景下
该怎么做、用什么工具。装上之后，Agent 就多了一项本事。本仓库根目录的
`SKILL.md` 就是一个 Skill：装上它，Agent 就知道国内平台运营该选哪个工具。

**Q：支持哪些 Agent？**
A：支持 Skill / 读取仓库文件的 Agent 都可以，例如 Muse、Cursor、
Codex、Muse 等。具体安装方式以你所用工具的文档为准，
把仓库链接发给它并让它先读 `SKILL.md` 是最通用的办法。

**Q：这些工具免费吗？能商用吗？**
A：每个项目 License 不同，目录里逐条标注了。MIT/Apache-2.0 一般可商用；
AGPL 商用和分发有义务；标注“未声明”的请先联系原作者。
部分工具依赖付费服务，目录里也有提示，安装前让 Agent 先帮你确认。

**Q：会自动帮我发帖吗？账号会不会被封？**
A：默认只生成草稿，发布前必须你人工确认。自动发布类工具存在账号风险，
目录里逐条标注了；请遵守各平台规则，不要刷量、不要批量营销号。

**Q：目录里没有我要的工具怎么办？**
A：欢迎提 Issue 或 PR 自荐，格式见 [CONTRIBUTING.md](CONTRIBUTING.md)。
收录标准见下；收录不代表背书。

## 🗺️ 路线图

优化迭代计划见 [docs/ROADMAP.md](docs/ROADMAP.md)：新手体验、目录扩充、
SEO 与可发现性、数据自动核查的排期都在里面。

## 收录标准

- 与国内平台运营或内容创作直接相关，能被 Agent 调用或辅助 Agent 工作。
- 仓库可公开访问，有基本说明；优先近期仍在更新的项目。
- 不收录刷粉刷量、搬运洗稿、绕过验证码/风控的项目。
- 自荐项目请在提交时标注；收录不代表背书。

## 贡献

欢迎提交新项目或纠错，格式见 [CONTRIBUTING.md](CONTRIBUTING.md)。
提交前请确认原仓库链接、License 和最近更新时间。

## License

本仓库的原创整理文字采用 MIT License。收录项目的代码与内容
归各自原作者所有，适用其原仓库的 License。

## English summary

**cn-creator-agent** is a curated, agent-ready directory of open-source
Skills and tools for Chinese social-media creators: Xiaohongshu (RED),
Douyin, Bilibili, WeChat Official Accounts, Zhihu, and X. It covers topic
research, Xiaohongshu image posts, talking-head video editing, WeChat
article formatting, multi-platform publishing, video clipping, and content
compliance checks. Every entry was checked for stars, license, and recent
updates on 2026-12-18, with account-risk and commercial-use notes where
relevant. Beginners can hand this repository to an AI agent: the root
`SKILL.md` tells the agent how to pick a suitable Skill from
`data/catalog.yaml`, explain installation and risks, and follow the
step-by-step recipes in `recipes/`. No fake engagement, no follower-growth
promises; publishing defaults to drafts with human confirmation.
