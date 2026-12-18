<div align="center">

# 📱 国内平台运营工具与 Skill 精选整合

**小红书 · 抖音 · B站 · 公众号 · 知乎 · X —— 把仓库给你的 Agent，它就知道该用哪个工具。**

[![Entries](https://img.shields.io/badge/entries-31-blue)](data/catalog.yaml)
[![Platforms](https://img.shields.io/badge/platforms-6%2B-green)](#怎么用)
[![Agent-ready](https://img.shields.io/badge/agent-ready-purple)](AGENTS.md)

</div>

> **怎么用（30 秒）**：人看按分类找工具；Agent 先读 `AGENTS.md` + `data/catalog.yaml`，
> 按任务选 Skill/工具，再按 `recipes/` 组合：[小红书图文](recipes/xiaohongshu-image-post.md) ·
> [口播视频](recipes/talking-head-video.md) · [一稿多发](recipes/one-draft-multi-platform.md)。
> 每条都核查了 Star、License、更新时间，并标注风险（自动发布、账号安全、商用限制）。

一份按平台和场景整理的清单，收录可用于 AI Agent 的开源 Skill 与工具，
覆盖小红书、抖音、B站、公众号、知乎、X 等平台，并提供组合用法（recipes）。

所有收录项目归原作者所有，本仓库只做索引、分类和整合说明，
不复制、不打包分发他人的代码与内容。

> 这不是涨粉工具，不保证流量和变现。发布类工具请遵守各平台规则，
> 重要发布请人工确认，账号风险请自行评估。
> Star、License、更新时间为 2026-12-18 逐个核查原仓库的数据，
> License 标注“未声明”的表示原仓库没有 License 文件，使用前请联系作者确认。

## 怎么用

- **人看**：按下面分类找工具，点原仓库链接看安装说明。
- **Agent 用**：让 Agent 先读 `AGENTS.md` 和 `data/catalog.yaml`，
  按任务从目录里选合适的 Skill/工具，再按 `recipes/` 组合使用。
- **组合用法**：见 `recipes/`，目前有小红书图文、口播视频、一稿多发三条流水线。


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
