<p align="center">
  <img src="https://raw.githubusercontent.com/YorkLog/.github/main/profile/banner.png" alt="York笔记 · 记点真东西。用 Claude 组一支短线交易团队" width="100%">
</p>

# York笔记 · YorkLog

**记点真东西。** · *Log what's real.*

做了十三年实业。现在和一支 Claude 团队一起，运转着一套按 A 股作息轮班的交易研究台。它每天的作息、判断和代码，都公开记在这里。不荐股，不带单。

> *Thirteen years of running businesses. Now running a Claude research team on the China A-share schedule — its routine, judgments and source code are kept in public here. Not investment advice.*

[![今日市场温度](https://img.shields.io/endpoint?url=https://yorklog.me/badges/market_temp.json&style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/market/)

[![今日盘面](https://img.shields.io/badge/%E4%BB%8A%E6%97%A5%E7%9B%98%E9%9D%A2-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/market/) [![交易方法](https://img.shields.io/badge/%E4%BA%A4%E6%98%93%E6%96%B9%E6%B3%95-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/method/) [![AI 实验室](https://img.shields.io/badge/AI%20%E5%AE%9E%E9%AA%8C%E5%AE%A4-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/lab/) [![合作](https://img.shields.io/badge/%E5%90%88%E4%BD%9C-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/work/)

---

## 一支 Claude 团队，跟着 A 股的作息轮班

| 北京时间 | 环节 | 谁在干 | 干什么 |
|---|---|---|---|
| 收盘后 | 数据底座 | 程序 | 行情、龙虎榜、公告、研报落库，双源对账，缺口自愈 |
| 00:10 起 | 夜链 | Claude | 主线研判场 → 裁决庭，产出次日作战计划（夜里不下买单） |
| 07:30 | 隔夜哨兵 | Claude | 外盘与夜间公告落到具体对象，修打法表 |
| 08:40 / 11:50 | 盘中作战台 | Claude | 常驻会话接事件流、当场下指令；程序先过风控快核 |
| 尾盘与收盘 | 对账 | 程序 | 每笔指令、没买的机会、判断对错逐一记账 |

程序做核对与记账，不花模型额度；Claude 做判断，每个判断带数据来源和证伪条件。现在是记账模式：指令记成模拟成交，不连接任何券商。

## 最新视频 · Claude 交易室

- **第 1 集 · 我招了 7 个 AI，24 小时轮班盯 A 股** — [YouTube](https://youtu.be/qintzweOb04)
- **第 2 集 · 凌晨 1 点，49 个 AI 在查明天的 A 股主线** — [YouTube](https://youtu.be/wWjhjHG7gAw)
- **第 3 集 · 一个上午，我的 AI 放过了 827 次买点** — [YouTube](https://youtu.be/gxwecrHklWQ)
- **第 4 集 · 我的 AI 交易团队，每周日要上秤** — [YouTube](https://youtu.be/-a8GVueBH40)
- **每个交易日两更：早上 Claude 晨会，晚上 Claude 复盘** — 最新：[12 月 10 日 Claude 晨会](https://youtu.be/hAQrMntKOgA) · [12 月 9 日 Claude 复盘](https://youtu.be/YGBae8g1Q_k)
- **York笔记 · Claude 复刻 Opus 5.5 宣传片 · 大A版** — 上篇[人往高处走，把你我套在了山顶](https://youtu.be/8jZS8SZuWsQ) · 下篇[水往低处流，只有我蹲在了谷底](https://youtu.be/6_6zZw_Ae_g)

国内平台：B站、抖音、小红书、视频号，名字都是「York笔记」。

## 开源：`claude-trading-desk`

| 仓库 | 里面有什么 | 许可 |
| :--- | :--- | :--- |
| **[`YorkLog/claude-trading-desk`](https://github.com/YorkLog/claude-trading-desk)** | 系统运行的核心代码：抓数、读数、风控快核、指令账、对账、调度、推送；5 个 MCP 服务（200 多个工具）、20 个投研技能包、定时任务工作流、数据库迁移与方法案例库。行情主源接口（同花顺 iFinD）需自行接入。 | AGPL-3.0 + 商业授权 |

## 官网 [yorklog.me](https://yorklog.me)

- **[今日盘面](https://yorklog.me/market/)**：收盘后更新的市场温度、涨跌停、主线题材与资金流向
- **[全维数据](https://yorklog.me/metrics/)**：近两月走势与核心赛道的 20 日资金雷达
- **[交易方法](https://yorklog.me/method/)**：这支 Claude 团队怎么判断、怎么下指令、风控底线是什么
- **[AI 实验室](https://yorklog.me/lab/)**：一天的作息拆解、打分、走过的弯路
- **[合作](https://yorklog.me/work/)**：企业 AI 转型诊断、业务重构与人机协作设计、外贸企业海外获客体系

---

## 交流

- **York笔记 · AI 技术交流群（飞书）**：聊这套系统怎么搭、怎么分工。

  <a href="https://applink.feishu.cn/client/chat/chatter/add_by_link?link_token=840j98e0-5ef3-4830-a3fc-1983fff8c0b8"><img src="https://raw.githubusercontent.com/YorkLog/claude-trading-desk/main/docs/assets/qr-feishu-group.png" width="160" alt="飞书扫码加入 York笔记 · AI 技术交流群"></a><br>
  <sub>[用飞书打开，加入群聊](https://applink.feishu.cn/client/chat/chatter/add_by_link?link_token=840j98e0-5ef3-4830-a3fc-1983fff8c0b8)</sub>
- **不用飞书的朋友（包括海外）**：[GitHub 讨论区](https://github.com/YorkLog/claude-trading-desk/discussions)
- **规则或口径有疑问**：去 [Issue](https://github.com/YorkLog/claude-trading-desk/issues/new) 带上数据提出来。
- **合作与商业授权**：[yorklog.me/work](https://yorklog.me/work/) · `yorkasure@gmail.com`

## 支持

源码、技能包和 MCP 服务都公开。如果哪段代码帮你省了时间，点个 **Star** 就好；也可以请 York 喝杯咖啡。

| 爱发电（国内） | Patreon（海外） |
|:---:|:---:|
| <a href="https://afdian.com/a/yorklog"><img src="https://raw.githubusercontent.com/YorkLog/claude-trading-desk/main/docs/assets/qr-afdian.png" width="160" alt="爱发电扫码"></a> | <a href="https://www.patreon.com/YorkLog/membership"><img src="https://raw.githubusercontent.com/YorkLog/claude-trading-desk/main/docs/assets/qr-patreon.png" width="160" alt="Patreon 扫码"></a> |
| [afdian.com/a/yorklog](https://afdian.com/a/yorklog) | [patreon.com/YorkLog](https://www.patreon.com/YorkLog/membership) |

> *本组织分享的是多 Agent 交易研究的工程框架与研究方法，仅供学习参考，不构成任何证券投资建议。代码采用 AGPL-3.0 + 商业双授权，研究文档采用 CC BY-NC-SA 4.0。*
