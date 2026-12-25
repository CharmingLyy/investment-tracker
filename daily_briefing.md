# 🗞️ 每日硬核情报简报 | 2026-12-25

> 💡 *"用最毒舌的视角，看最前沿的科技。"*

---

### 1. 📌 开源 AI 阵营集结，准备在华盛顿打一场硬仗 (来源: HackerNews)
- **核心干货**：开源 AI 支持者正在组建政治行动联盟，针对即将出台的 AI 监管法案展开游说。这不是技术社区的牢骚，而是真金白银投入的立法博弈——目标是防止"安全监管"变成闭源巨头的护城河。
- **毒舌/硬核点评**：开源派终于意识到，光在 GitHub 上喊"Free as in Freedom"没用，得去 K 街砸钱请律师。可惜等你们组织起来，闭源巨头可能已经把"AI 安全"写进法案附录了。
- **🔗 传送门**：[点击直达原链接](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight)

---

### 2. 📌 一天爆出 548 个 Linux 内核 CVE，领衔的是潜伏 14 年的内存读取漏洞 (来源: Tech RSS)
- **核心干货**：Linux 内核项目单日披露 548 个 CVE，比前两周总和还多 71%。最炸裂的是 TUN 网络驱动里一个 14 年没人发现的本地内核内存读取漏洞——拥有命名空间创建权限的普通用户就能利用。
- **毒舌/硬核点评**：14 年。这漏洞比某些开源项目的寿命还长。所以别再说"Linux 更安全"了——它只是更擅长把漏洞藏得久一点。今天请务必检查你的内核版本，别等被读了内存才想起 `apt upgrade`。
- **🔗 传送门**：[点击直达原链接](https://thehackernews.com/2026/12/548-linux-kernel-cves-land-in-one-day.html)

---

### 3. 📌 ARM 版 Hackintosh 配上 AMD RDNA3 显卡的 Metal 驱动，真跑起来了 (来源: HackerNews)
- **核心干货**：Jeff Geerling 折腾出在 ARM 架构上运行 macOS 的 Hackintosh，并且为 AMD RDNA3 GPU 写了可用的 Metal 驱动。这意味着非苹果硬件跑 macOS + 非 Apple Silicon 显卡的可行性被实质推进。
- **毒舌/硬核点评**：苹果看了沉默，AMD 看了流泪，律师看了已经在起草函件。极客精神的巅峰形态就是：用别人不让你用的硬件，跑别人不让你跑的系统，还开源了驱动。
- **🔗 传送门**：[点击直达原链接](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/)

---

### 🗣️ 今日顶男金句
> "开源不是免费的午餐，是用别人的代码省你的钱——所以请记得回报社区，别只做白嫖党。"