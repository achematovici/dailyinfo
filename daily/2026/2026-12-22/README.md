# 每日信息整理 · 2026-12-22

> 共 4 条链接：重点 2 条，低相关 0 条，失败/无效 2 条。生成于 2026-12-26 18:13。

## 重点资源

### 代码仓库

- **[neural-processing-lab/SimpleB2T](https://github.com/neural-processing-lab/SimpleB2T)** — 论文开源代码，包含SimpleB2T的独立词窗编码、观测汇总与语言模型重建流程，便于复现和二次开发。（出自 [ICLR 2027：脑转文字模型去掉脑信号仍有22%准确率，](items/wechat-a8acf5ffbba5.md)）

### 论文

- **[OpenReview: Removing Timing Shortcuts Improves Non-Invasive Brain-to-Text](https://openreview.net/forum?id=Gz6H1YZtjC)** — ICLR 2027主会论文页面，可查看论文、评审意见与公开决定，了解方法细节和同行评价。（出自 [ICLR 2027：脑转文字模型去掉脑信号仍有22%准确率，](items/wechat-a8acf5ffbba5.md)）
- [arXiv:2609.40359](https://arxiv.org/abs/2609.40359) — 作者公开稿，便于直接阅读完整方法与实验设置，包括合成信号对照和词时长泄漏分析。（出自 [ICLR 2027：脑转文字模型去掉脑信号仍有22%准确率，](items/wechat-a8acf5ffbba5.md)）

### 网站

- **[FDE白皮书：前沿部署工程师行动指南](https://zlbigger.com/fde/)** — 作者根据社交平台FDE讨论自动更新维护的行动指南，是文中唯一指向的实质资源，适合想了解FDE岗位与方法论的人。（出自 [我的FDE：前沿部署工程师的一线碎碎念](items/wechat-726e5facb5ba.md)）

## 内容速览

### 1. [ICLR 2027：脑转文字模型去掉脑信号仍有22%准确率，SimpleB2T揭示词时长泄漏](items/wechat-a8acf5ffbba5.md)

`wechat` · [原文](https://mp.weixin.qq.com/s/puchIx_h45gs5kC-zMSm_g?nwr_flag=1#wechat_redirect) · 脑机接口最前沿 · 2026-12-22 13:18 · ★★★★☆

> 脑转文字模型的高分可能来自切窗泄漏，SimpleB2T通过独立编码词窗并引入语言模型重建句子。

牛津大学Dulhan Jayalath与Oiwi Parker Jones的ICLR 2027论文研究非侵入式脑转文字。作者发现，将测试中的MEG信号替换为合成信号后，模型仍有22.0%平衡准确率，与真实MEG的22.3%接近，说明联合解码的提升主要来自重叠切窗泄露的词时长线索。移除合成信号窗口重叠后，准确率降至5.8%。为此提出SimpleB2T：先独立编码每个词窗，再汇总多次观测，最后用大语言模型按上下文重建句子。在200条日常辅助沟通句、92词词表、词起点已知且每词5次观测的设置下，核心100句的词错误率由仅脑信号74.3%、仅语言模型73.8%降至36.6%。

`微信` `脑机接口` `脑转文字` `MEG` `ICLR 2027` `大语言模型`

### 2. [我的FDE：前沿部署工程师的一线碎碎念](items/wechat-726e5facb5ba.md)

`wechat` · [原文](https://mp.weixin.qq.com/s/lxIBalC3-r3m3qnEul-xcA?nwr_flag=1#wechat_redirect) · 把自己产品化 · 2026-08-31 16:15 · ★★★★☆

> FDE的价值不在模型，而在走进企业问清真实流程。

作者以虚构叙事讲述自己作为FDE（Forward Deployed Engineer，前沿部署工程师）为一家800人制造企业做AI改造的三个月经历。客户要求“全员AI化、效率提升50%”，却无人能说清现状效率；CRM接口被供应商索价8万元，最终靠浏览器自动化绕过，又被验证码拦停；销售助手Demo三天做完、上线一个月，却发现销售原本根本不写邮件，系统把不存在的工作从十分钟缩到十秒。文章指出FDE的真实难点不是模型幻觉，而是需求文档与真实情况脱节、部门间权限与利益博弈，以及“AI替别人工作”的组织阻力。作者认为FDE技术门槛不高但心理门槛高，核心价值是替企业第一次认真观察自己。

`微信` `FDE` `AI落地` `企业数字化转型` `Agent` `组织变革`

## 未成功处理

| 链接 | 来源 | 原因 |
| --- | --- | --- |
| [抖音短视频：AI打假与ICLR学术造假话题](https://www.douyin.com/video/7721787771341327657) | douyin | 正文仅为抖音视频简介与章节标题，无实质内容，无法提取有效信息 |
| [《辛普森一家》角色绘画要点（抖音图文）](https://www.douyin.com/video/7721472703747651810) | douyin | 内容为《辛普森一家》角色绘画教程，与大模型/LLM、AI Agent、开源工具主题无关，且无任何相关资源链接 |
