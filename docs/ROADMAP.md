# cn-creator-agent 优化迭代方案

目标用户：**新手**。不懂代码，只想装个 Skill 即插即用。
核心判断：README 是转化率最高的页面——前三屏决定 star 和使用。
SEO 是被动流量入口——GitHub 站内搜索 + Google 都要吃。

## 已发布（2026-12-18 完成，2026-12-19 新手版上线）

- README 新手化重构：横幅、一句话复制安装、「我想做 X 该装哪个」场景表、
  为什么用这个仓库、新手 FAQ、路线图入口；目录保留在下半部分。
- 仓库本身成为 Skill：根目录新增 `SKILL.md`（含触发描述），
  Agent 可直接安装/读取；`AGENTS.md` 保留给通用 Agent。
- GitHub SEO 基础：About 描述含核心关键词（小红书/抖音/B站/公众号/知乎/X +
  Skill/工具/目录），14 个 topics（agent-skills、xiaohongshu、douyin 等）。

## P0：新手即插即用（下一步）

1. **recipes 新手化（已发布）**：每条已改成「复制这句给
   Agent → 它会做哪几步 → 你需要确认什么 → 预期产出结构示例」的格式。
2. **安装方式矩阵**：README 增加 Muse / Cursor / Codex / Muse
   各自的安装一句话（核实各工具当前 Skill 安装方式后再写，不编造）。
3. **场景扩充（本地已完成，待发布）**：新增公众号长文、抖音对标拆解两条
   recipes，README 场景表与 SKILL.md 已同步链接。
4. **目录字段补齐**：catalog.yaml 每条补 `install`（一句话安装）、
   `difficulty`（新手友好度）、`cost`（免费/付费依赖）字段，
   Agent 推荐时可直接引用；README 表格同步加「难度」列。

## P1：SEO 与可发现性

1. **关键词布局**：README 标题/H2 覆盖长尾词——「小红书 Skill」、
   「抖音运营 AI 工具」、「公众号排版 Skill」、「自媒体 Agent」、
   「一稿多发」；FAQ 段落承接问答型搜索（已加，持续扩充）。
2. **英文摘要段（已发布）**：README 末尾已加 English summary，
   覆盖英文搜索（Chinese social media skills / Xiaohongshu / Douyin / WeChat）。
3. **About/topics 维护**：条目数变化时同步 About 描述数字；
   topics 保持 14–20 个，优先平台词 + agent-skills 类词。
4. **外链与引用**：内容文章（掘金/知乎）引用仓库；被 awesome 列表收录后
   在 README 加「被收录于」徽章。只做真实引用，不刷外链。
5. **Social preview 图**：与画廊同风格的 1280×640 分享图，
   提升外部分享点击率。

## P2：数据可信度与自动化

1. **Star/License 自动核查**：脚本定期拉取原仓库数据，更新 catalog.yaml
   与 README 表格，标注核查日期；失效/停更项目降级或移除。
2. **新增收录流程**：Issue 模板（链接、场景、License、自荐标注），
   降低贡献门槛。
3. **版本与更新日志**：打 tag 发 Release，README 加「最近更新」小节，
   让回访者看到仓库在维护。

## 不做

- 不刷 star、不买量、不批量营销号推广。
- 不打包分发他人代码；只做索引、分类、组合说明，署名完整。
- 不承诺涨粉/变现；营销语气克制。
