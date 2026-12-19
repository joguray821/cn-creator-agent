# 小红书图文：新手流水线

适合：不会代码、想做一篇小红书图文草稿的新手。默认只生成草稿，
发布前由你人工确认，不自动发帖。

## 1. 复制这句给你的 Agent

```text
请读取 https://github.com/joguray821/cn-creator-agent 的 SKILL.md 和
recipes/xiaohongshu-image-post.md，帮我做一篇小红书图文草稿。
我的主题是：<写你的主题>；目标读者是：<写给谁看>。
先给我选题角度和大纲让我确认，再写正文、3 个标题候选和封面文案。
不要编造我的亲身经历，不要夸大效果；涉及工具时只从目录里选，
并说明 License 和账号风险。
```

## 2. Agent 会做哪几步

1. **选题研究**：参考近 30 天同类讨论，记录来源，不照搬他人文案。
   目录参考：[last30days-skill-cn](https://github.com/Jesseovo/last30days-skill-cn)（MIT）、
   [Agent-Reach](https://github.com/Panniantong/Agent-Reach)（MIT，注意各平台条款）。
2. **大纲与正文**：先出大纲，确认后再扩成正文，改成你自己的经验和表达。
   目录参考：[self-media-content-workflow](https://github.com/yanhua1010/self-media-content-workflow)（MIT）。
3. **图文卡片**：需要卡片图时再选工具，并先确认协议。
   目录参考：[guizang-social-card-skill](https://github.com/op7418/guizang-social-card-skill)
   （AGPL-3.0，商用/分发注意义务）。
4. **合规检查**：核对夸大表述、广告法及医疗/金融等高风险表述，
   AI 生成内容按平台要求标识。
5. **生成草稿**：交付标题、正文、标签和封面文案；默认不自动发布。
   如考虑 [xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp)
   （Apache-2.0）等发布工具，先核查平台规则和账号风险。

## 3. 你需要确认什么

- 选题角度和大纲是不是你想讲的；
- 正文里有没有编造的经历、数字或效果承诺；
- 标题、封面和标签是否夸大；
- 最终发布前逐字看一遍，并按平台要求标识 AI 内容。

## 4. 预期产出（结构示例）

```text
标题候选：3 个（具体、不夸大）
封面文案：1 句主标题 + 1 句副标题
正文：开头问题 → 3 个要点 → 自己的经验/例子 → 结尾提问
标签：与主题直接相关的少量标签
待确认：事实、图片版权、AI 标识
```
