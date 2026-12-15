![Kuro-Shicha · AI / Game Systems / Web](./night.svg)

你好，我是 **Kuro-Shicha**。我做 Web 应用，也在写一款能用自然语言玩的像素 RPG。

## [Project Evil](https://github.com/Kuro-Shicha/Project_Evil)　/　8-bit AI 沙盒跑团

> “我把最后一瓶药水交给守门人，问他愿不愿意放我过去。”

守门人怎么回答，可以交给模型即兴发挥。背包里到底有没有这瓶药水，送出去以后还剩几瓶，得由代码说了算。

这就是我在 Project Evil 里最关心的问题。**怎样让玩家自由发挥，同时让游戏记得每一步的后果？**

- **理解行动**　LangGraph 结合当前场景、背包和检索到的世界设定，把玩家的话转成游戏动作。
- **判定结果**　Python 规则引擎处理掷骰、回合和资源变化，把结果写进 SQLite。
- **呈现世界**　FastAPI 通过 SSE 推送事件，Vue 和 Phaser 负责界面与像素场景。

[查看游戏机制与源码 ↗](https://github.com/Kuro-Shicha/Project_Evil#readme)

## 其他作品

[**个人博客管理系统**](https://github.com/Kuro-Shicha/personalBlogManager)　用 Spring Boot、MyBatis-Plus 和 MySQL 实现后端，Vue 3 和 Vite 构建管理界面。

[考试复习助手](https://github.com/Kuro-Shicha/exam-review-expert)　·　[全部仓库 ↗](https://github.com/Kuro-Shicha?tab=repositories)
