<p align="center">
  <img src="https://raw.githubusercontent.com/YorkLog/.github/main/profile/banner.png" alt="York笔记 · 记点真东西。用 Claude 组一支短线交易团队" width="100%">
</p>

# York笔记 · YorkLog

**记点真东西。** · *Log what's real.*

嗨，我是 York。做了十三年实业，高金 EMBA（SAIF·ASU）。我不写代码，和 Claude 一起搭了一支按 A 股作息轮班的交易团队，把它每天的作息、判断和代码公开记在这里。**不荐股，不带单。**

> *I ran a business for 13 years, hold an EMBA from SAIF · ASU, and don't write code. With Claude I built a team that works the China A-share day shift and night shift, and I keep its schedule, judgments and source code in public. Not investment advice.*

[![今日市场温度](https://img.shields.io/endpoint?url=https://yorklog.me/badges/market_temp.json&style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/market/)

[![今日盘面](https://img.shields.io/badge/%E4%BB%8A%E6%97%A5%E7%9B%98%E9%9D%A2-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/market/) [![全维数据](https://img.shields.io/badge/%E5%85%A8%E7%BB%B4%E6%95%B0%E6%8D%AE-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/metrics/) [![交易方法](https://img.shields.io/badge/%E4%BA%A4%E6%98%93%E6%96%B9%E6%B3%95-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/method/) [![AI 实验室](https://img.shields.io/badge/AI%20%E5%AE%9E%E9%AA%8C%E5%AE%A4-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/lab/) [![社群](https://img.shields.io/badge/%E7%A4%BE%E7%BE%A4-yorklog.me-FF4D3D?style=for-the-badge&labelColor=0B0C0E)](https://yorklog.me/community/)

---

## 一支 Claude 团队，跟着 A 股的作息轮班

| 北京时间 | 环节 | 谁在干 | 干什么 |
|---|---|---|---|
| 收盘后 | 数据底座 | 程序 | 行情、龙虎榜、公告、研报落库，双源对账，缺口自愈 |
| 00:10 起 | 夜链 | Claude | 主线研判场 → 裁决庭，产出次日作战计划（夜里不下买单） |
| 07:30 | 隔夜哨兵 | Claude | 外盘与夜间公告落到具体对象，修打法表 |
| 08:40 / 11:50 | 盘中作战台 | Claude | 常驻会话接事件流、当场下指令；程序先过风控快核 |
| 尾盘与收盘 | 对账 | 程序 | 每笔指令、没买的机会、判断对错逐一记账 |

程序干脏活（287 个本地作业，不花模型额度），Claude 做判断（每个判断带数据来源和证伪条件）。现在是**记账模式**：指令记成模拟成交，不连接任何券商。

## 最新视频

- **《Claude 交易室》第 1 集 · 7 个 AI 轮班盯 A 股** — [YouTube Shorts](https://youtu.be/qintzweOb04)（2:37 动画 · AI engineering demo, not investment advice）· 国内 B站 / 抖音 / 小红书 / 视频号搜「York笔记」

## 开源：`claude-trading-desk`

| 仓库 | 里面有什么 | 许可 |
| :--- | :--- | :--- |
| **[`YorkLog/claude-trading-desk`](https://github.com/YorkLog/claude-trading-desk)** | 系统运行的核心代码都在：抓数、读数、风控快核、指令账、对账、调度、推送；5 个 MCP 服务（220 个工具）、20 个投研技能包、定时任务工作流、数据库迁移与方法案例库。**没有随仓库提供**：同花顺 iFinD 行情接口（留了同名占位）、测试、内部决策档案；需要自备行情数据账号。 | AGPL-3.0 + 商业授权 |

## 官网 [yorklog.me](https://yorklog.me)

- **[今日盘面](https://yorklog.me/market/)**：收盘后更新的市场温度、涨跌停、主线题材与资金流向
- **[全维数据](https://yorklog.me/metrics/)**：近两月走势曲线与核心赛道的 20 日资金雷达
- **[交易方法](https://yorklog.me/method/)**：这支 Claude 团队怎么判断、怎么下指令、风控底线是什么
- **[AI 实验室](https://yorklog.me/lab/)**：一天 24 小时的系统作息拆解、走过的弯路与废案
- **[社群](https://yorklog.me/community/)**：怎么找到我、怎么交流

## 技术交流群（免费 · 飞书）

想聊这套 Claude 团队怎么搭、怎么分工、怎么让它天天稳定干活，来群里问。群里不聊个股和买卖点。

<a href="https://applink.feishu.cn/client/chat/chatter/add_by_link?link_token=840j98e0-5ef3-4830-a3fc-1983fff8c0b8"><img src="https://raw.githubusercontent.com/YorkLog/claude-trading-desk/main/docs/assets/qr-feishu-group.png" width="180" alt="飞书扫码加入 York笔记 · AI 技术交流群"></a><br>
<sub>[用飞书打开，加入「York笔记 · AI 技术交流群」](https://applink.feishu.cn/client/chat/chatter/add_by_link?link_token=840j98e0-5ef3-4830-a3fc-1983fff8c0b8)</sub>

---

## 支持

系统源码、20 套投研技能和 5 个 MCP 服务都免费公开。机器每天跑 287 个本地作业，Claude 轮班的订阅和算力是实打实的开销。

如果这里某段代码替你省过时间，点个 **Star** 就够了；想多支持一点，下面两个入口。

<table>
  <tr>
    <td align="center" width="50%">
      <strong>🇨🇳 国内赞助 · 爱发电（微信 / 支付宝）</strong><br><br>
      <a href="https://afdian.com/a/yorklog"><img src="https://raw.githubusercontent.com/YorkLog/claude-trading-desk/main/docs/assets/qr-afdian.png" width="190" alt="爱发电扫码赞助 YorkLog"></a><br><br>
      <a href="https://afdian.com/a/yorklog"><img src="https://img.shields.io/badge/%E7%88%B1%E5%8F%91%E7%94%B5_%E5%9B%BD%E5%86%85%E8%B5%9E%E5%8A%A9-%E5%BE%AE%E4%BF%A1_%2F_%E6%94%AF%E4%BB%98%E5%AE%9D-946CE6?style=for-the-badge" alt="爱发电国内赞助"></a><br>
      <sub>扫码或点击直达 · ￥19 冰美式 / ￥39 续 Token / ￥99 算力赞助 / 自选金额</sub>
    </td>
    <td align="center" width="50%">
      <strong>🌍 海外赞助 · Patreon</strong><br><br>
      <a href="https://www.patreon.com/YorkLog/membership"><img src="https://img.shields.io/badge/Patreon-Support_YorkLog-FF424D?style=for-the-badge&logo=patreon&logoColor=white" alt="Patreon"></a><br><br>
      <sub><a href="https://www.patreon.com/YorkLog/membership">patreon.com/YorkLog/membership</a> · $5 / $10 / $15 / $999 / $1,999</sub><br><br>
      <hr>
      <strong>💬 较真掰头与商业授权</strong><br>
      <sub>觉得哪条统计口径或规则经不起推敲，直接去 <a href="https://github.com/YorkLog/claude-trading-desk/issues/new">Issue</a> 拿数据掰头——我更喜欢看反方证据，不喜欢听客套话。</sub><br>
      <sub>代码采用 <b>GNU AGPL-3.0 + 商业双授权</b>，研究文档采用 <b>CC BY-NC-SA 4.0</b>。闭源商业集成或硬核交流直邮：<code>yorkasure@gmail.com</code></sub>
    </td>
  </tr>
</table>


> *研究说明：本仓库分享的是多 Agent 交易研究工程框架、统计学防伪工具与历史实证方法论，仅供工程架构学习与研究参考，不构成任何证券投资建议。*
