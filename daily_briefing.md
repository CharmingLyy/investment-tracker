# 🗞️ 每日硬核情报简报 | 2026-12-30

> 💡 *"用最毒舌的视角，看最前沿的科技。"*

---

### 1. 📌 谷歌圣诞夜被偷家：Gemini 模型核心代码遭未授权外泄 (来源: HackerNews)
- **核心干货**：谷歌官方博客承认，一个测试环境在圣诞假期期间遭到入侵，攻击者窃取了与 Gemini AI 模型相关的代码。HN 上 1145 分、599 条评论炸锅——这不是普通的数据泄露，而是前沿模型资产被直接摸走。测试环境成了后门，说明再大的厂也有"我就临时开一下"的侥幸心理。
- **毒舌/硬核点评**：圣诞老人今年送的礼物是 Google 的源代码。测试环境不设防，等于把保险柜钥匙挂在门把手上还贴了张"欢迎光临"。
- **🔗 传送门**：[点击直达原链接](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

---

### 2. 📌 Marlin-4B：2.6GB 的小模型把 Mistral 24B 和 Gemma 12B 按在地上摩擦 (来源: GitHub/HackerNews)
- **核心干货**：一个仅 2.6GB 的 4B 参数模型，在 115 tokens/s 的推理速度下跑赢了 Mistral 24B 和 Gemma 12B。如果数据属实，这意味着端侧推理的成本天花板被重新定义——手机、树莓派、甚至浏览器里跑出可用的智能，不再是 PPT 里的愿景。
- **毒舌/硬核点评**：大模型圈子的"参数军备竞赛"被一个小个子当众打脸。2.6GB 干掉 24B，要么是架构真有突破，要么是 benchmark 挑得很有艺术——但无论如何，值得你 pull 下来自己验一验。
- **🔗 传送门**：[点击直达原链接](https://github.com/simeronAI/marlin)

---

### 3. 📌 字节 UI-TARS 曝 CVSS 10.0 满分漏洞，3 个 npm 包仍在裸奔 (来源: Tech RSS)
- **核心干货**：开源 AI Agent 项目 ByteDance UI-TARS 存在缺失认证的致命漏洞（CVE-2026-81735，CVSS 10.0），已被野外 actively exploited，而 3 个 npm 包至今未打补丁。AI Agent 能替你操作电脑，也能替攻击者操作你的电脑——权限越大，翻车越狠。
- **毒舌/硬核点评**：给 AI Agent 开满权限却不做认证，等于雇了个能进你所有房间的管家，还忘了给他配锁。CVSS 10.0 不是评分，是墓志铭。
- **🔗 传送门**：[点击直达原链接](https://thehackernews.com/2026/12/hackers-exploit-cvss-100-bytedance-ui.html)

---

### 🗣️ 今日顶男金句
> "模型可以量化到 2.6GB，但你的认知别压缩成 2.6 比特——省算力可以，省脑子不行。"