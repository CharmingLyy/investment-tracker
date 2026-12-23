# 🗞️ 每日硬核情报简报 | 2026-12-24

> 💡 *"用最毒舌的视角，看最前沿的科技。"*

---

### 1. 📌 Inferrax：Rust + Metal 4.1 把 95B MoE 塞进 23 GiB 显存 (来源: HackerNews)
- **核心干货**：一个纯 Rust 编写的 LLM 推理引擎，直接吃 Metal 4.1，在 23 GiB 统一内存里跑起 95B 参数的 MoE 模型。这意味着 Apple Silicon 用户终于不用对着 128GB 的 Mac Studio 流口水，也能在本地撬动准旗舰级模型——对"云端 API 依赖症"是一记实打实的耳光。
- **毒舌/硬核点评**：CUDA 生态护城河被 Rust + Metal 从侧面凿了个洞。英伟达看了会沉默，苹果看了会流泪——终于有人认真榨干那颗 M 系列芯片了，而不是拿它剪视频。
- **🔗 传送门**：[点击直达原链接](https://github.com/erfanzar/inferrex)

---

### 2. 📌 Claude 5.6 砍掉 JSON 输出保证，还照常收费 (来源: HackerNews)
- **核心干货**：Anthropic 在新版本中取消了"保证输出合法 JSON"的承诺，但模型输出失败时账单照付。叠加同期限制预训练用例的争议，HN 上"脱离 Claude"（de-claude）的情绪彻底引爆，用户开始认真评估开源权重模型作为替代。
- **毒舌/硬核点评**：结构化输出本是厂商自己画的饼，现在饼没了，碗还得你洗。API 的可靠性承诺一旦变成"尽力而为"，那定价权就该跟着贬值——市场迟早会教它做人。
- **🔗 传送门**：[点击直达原链接](https://www.notebookcheck.net/Anthropic-announces-Claude-5-6-kills-guaranteed-JSON-outputs-and-bills-you-when-it-fails.1485918.0.html)

---

### 3. 📌 PyMilvus 发布流水线遭劫持，云与 AI 开发者凭证成靶心 (来源: Tech RSS)
- **核心干货**：官方 Python SDK PyMilvus 的 PyPI 版本 3.0.6 被曝遭供应链攻击，攻击者滥用发布流水线，目标直指云服务与 AI 开发者的凭证。多家安全厂商（Socket、JFrog、Endor Labs 等）同时披露，波及范围覆盖向量数据库生态。
- **毒舌/硬核点评**：AI 热潮里最赚钱的不是模型公司，是扒凭证的黑客。你训练数据没偷到，人家的私钥先到手了——发布流水线的权限管理，比你的 prompt 工程重要一万倍。
- **🔗 传送门**：[点击直达原链接](https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html)

---

### 🗣️ 今日顶男金句
"技术圈最大的幻觉，是以为厂商的承诺会像代码一样可回滚——它只会像账单一样不可撤销。"