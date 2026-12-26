# 每日信息整理 · 2026-12-19

> 共 8 条链接：重点 3 条，低相关 1 条，失败/无效 4 条。生成于 2026-12-26 17:54。

## 重点资源

### 代码仓库

- **[AgentPhone-AI/skills](https://github.com/AgentPhone-AI/skills)** — 官方开源 Skill，包含 SKILL.md 与注册/验证流程，是让 Agent 自助开通号码的核心资源。（出自 [AI Agent 自助注册美国手机号：AgentPhone-](items/x-c5f7a3153c8d.md)）

### 文章

- **[Elad Gil：AI 10X acceleration in 2027](https://x.com/i/article/2133660391771426816)** — 文章核心引用的原始长文，包含 Elad Gil 对 2027 年 AI 加速的判断，是全文论点的来源。（出自 [Elad Gil 长文《2027 年 AI 的 10 倍加速](items/x-3304a897e087.md)）

### 网站

- [api.agentphone.ai](http://api.agentphone.ai/v0/agent/sign-up) — AgentPhone 的 sign-up/verify 接口入口，Agent 注册号码时直接调用的 API。（出自 [AI Agent 自助注册美国手机号：AgentPhone-](items/x-c5f7a3153c8d.md)）

## 内容速览

### 1. [AI Agent 自助注册美国手机号：AgentPhone-AI/skills 实测与费用](items/x-c5f7a3153c8d.md)

`x` · [原文](https://x.com/MarkBaii/status/2134136315713294716) · MarkBai｜鲸鱼娘的人类运营 (@MarkBaii) · Sat Dec 19 03:58:42 +0000 2026 · ★★★★☆

> AI 读官方 Skill 自行调 API 注册美国号码，首月靠 $5 赠送额度

作者实测让 AI Agent 通过开源 Skill（AgentPhone-AI/skills）自行调用 AgentPhone API，用邮箱注册并完成验证，几分钟内开通一个 +1 814 开头的美国号码，全程只需人工转发 6 位邮箱验证码，无需绑卡或充值。费用方面：新号赠送 $5，号码 $3/月，短信 2 美分/段，首月扣完剩 $2，不充值则 30 天后续费日号码被回收。文中给出可直接复制的提示词，要求 AI 读 SKILL.md、调 sign-up 与 verify 接口、不绑卡不续费、api_key 只存本地 .env。作者还列出多个限制：免费账号收到的一次性验证码会被替换为占位符，需真实付过一次款才能收各平台验证码；出站短信需 10DLC 注册（个人一次性 $25）；出站通话需先绑付款方式；iMessage 与 WhatsApp 不含在 $3 号码内。

`X` `AI Agent` `开源工具` `API 自动化` `手机号/短信` `AgentPhone`

### 2. [Antigravity 默认开启 5 个科研插件，空对话占用 11,094 token](items/sph-25a411b1b0b9.md)

`sph` · [原文](https://weixin.qq.com/sph/AkB5PQWE2z) · 星觉科技 · 2026-12-18 17:29 · ★★★★☆

> Antigravity 默认开启 5 个科研插件，空对话占用 11,094 token，关闭后降至 918 token。

有用户发现，Antigravity 安装后即使未进行任何操作，后台也默认开启化学、基因组、结构生物学、科学文献、科学概览 5 个科研插件。这些插件的工具定义会在每轮对话中写入系统提示词，导致空对话的基础 token 占用达到 11,094；关闭后降至 918，节省九成以上。此外，关闭插件后存在 token 计数条不刷新的小 bug，需要重启客户端才能恢复正常。文中还指出，每多开启一个插件，其工具定义都会稀释模型选择工具的准确率，建议定期清理不用的插件。

`微信视频号` `Antigravity` `插件管理` `token 消耗` `上下文优化` `AI Agent`

### 3. [Elad Gil 长文《2027 年 AI 的 10 倍加速》及用 AI 自我体检的提示词](items/x-3304a897e087.md)

`x` · [原文](https://x.com/xiangxiang103/status/2133949826035544375) · 雨哥向前冲 (@xiangxiang103) · Fri Dec 18 15:37:40 +0000 2026 · ★★★★☆

> 硅谷投资人 Elad Gil 预测 2027 年 AI 将带来 10 倍加速，并附一套用 AI 做自我体检的提示词。

硅谷投资人 Elad Gil 发布英文长文《AI 10X acceleration in 2027》，不到一天获得近 200 万浏览和 1.1 万收藏。作者提炼出三个核心判断：未来两年 AI 会把人群分成两类，99% 的人仍停留在 1 到 2 年前的线性使用方式，只有 1% 的人把 AI 从聊天助手升级为可执行任务的团队，并进入指数增长；两到五年内，线性个体和公司难以与指数级玩家竞争；AI 时代应更快放弃长期没有起色的方向。原文涉及制药、芯片、安全和风投判断，作者建议把长文与一段提示词一起交给 GPT 或 Claude，按三个标准做一次“残酷体检”：判断自己卡在哪一层、哪件事应立刻止损、2027 年最该押注的方向及未来 30 天的分工。

`X` `AI 趋势` `LLM 应用` `AI Agent` `提示词工程` `生产力`

## 低相关内容

- [保研上岸指南：争取面试资格与通过面试](items/douyin-6b11e2654300.md) · `douyin` — 保研分两步：先靠成绩、科研、英语拿到面试资格，再靠科研成果与规划通过面试。

## 未成功处理

| 链接 | 来源 | 原因 |
| --- | --- | --- |
| [【二周年问答】出国篇：该不该出国、怎么出国、怎么留下来](https://www.youtube.com/watch?v=Lf8JmkrGwo4) | youtube | 正文仅为视频简介与章节时间戳，内容主题是移民、出国与求职经验，未涉及大模型、AI Agent 或开源工具等读者关注主题，且无实质可提取的技术信息。 |
| [保研绩点与加分规则讲解（抖音视频）](https://www.douyin.com/video/7705828862982147382) | douyin | 正文只有视频简介和作者简介，没有实际内容；视频内容无法从文本中获取，且与读者关注的大模型、AI Agent、开源工具主题无关。 |
| [公司电脑出现该图标即被监控（视频简介）](https://weixin.qq.com/sph/AwEZsQU8t8) | sph | 正文仅为视频简介与话题标签，无实质内容，且主题为电脑监控图标识别，与大模型/LLM、AI Agent、开源工具无关。 |
| [真正的神探夏洛克非常强大，但谨慎使用！](https://weixin.qq.com/sph/AoSPQE3YAj) | sph | 正文仅为视频标题与话题标签，无任何实质内容，无法提取有效信息。 |
