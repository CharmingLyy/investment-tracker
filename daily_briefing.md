# 🗞️ 每日硬核情报简报 | 2026-12-30

> 💡 *"用最毒舌的视角，看最前沿的科技。"*

---

### 1. 📌 26 年陈年老 Bug：glibc 让你免密直通 root (来源: HackerNews)
- **核心干货**：一个潜伏在 glibc 中长达 26 年的本地提权漏洞被挖出，攻击者可在默认配置下无密码获取 root 权限。这不是什么边角料服务，是几乎所有 Linux 发行版都依赖的核心 C 库——换句话说，你的服务器、容器、IoT 设备大概率都在射程内。
- **毒舌/硬核点评**：26 年。比很多安全工程师的职业生涯还长。开源社区天天喊"many eyes make bugs shallow"，结果这 bug 深得像个马里亚纳海沟。赶紧打补丁，别等你的运维半夜被叫起来。
- **🔗 传送门**：[点击直达原链接](https://wakefield.co/research/glibc-local-privilege-escalation)

---

### 2. 📌 Google Gemini 模型代码遭未授权外泄 (来源: HackerNews)
- **核心干货**：Google 官方承认其测试环境中发生了未授权数据外泄，被窃代码与 Gemini AI 模型相关。攻击发生在圣诞假期窗口——典型的"你放假我上班"剧本。HN 热度炸裂（1600+ 分），说明整个行业都在盯着这件事的后续。
- **毒舌/硬核点评**：全球最有钱的 AI 公司之一，测试环境被人摸进去了。安全预算大概都花在发布会 PPT 上了吧？圣诞老人今年送 Google 的礼物是一份渗透测试报告。
- **🔗 传送门**：[点击直达原链接](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

---

### 3. 📌 Marlin-4B：2.6GB 小模型吊打 Mistral 24B，跑出 115 tokens/s (来源: GitHub)
- **核心干货**：开源项目 Marlin-4B 以仅 2.6GB 的体量，在基准测试中击败了 Mistral 24B 和 Gemma 12B，推理速度高达 115 tokens/s。如果数据经得起复现，这意味着消费级硬件本地跑高性能模型的门槛被进一步击穿——参数竞赛的叙事正在被效率革命取代。
- **毒舌/硬核点评**：大模型圈终于有人想明白了：不是每个任务都需要用 70B 的锤子去砸 4B 的钉子。当然，benchmark 是最好看的小说，等社区复现了再吹不迟。
- **🔗 传送门**：[点击直达原链接](https://github.com/simeronAI/marlin)

---

### 🗣️ 今日顶男金句
> "26 年的 Bug 告诉你：技术债不会消失，它只会利滚利，然后在某个圣诞节连本带利找你算账。"