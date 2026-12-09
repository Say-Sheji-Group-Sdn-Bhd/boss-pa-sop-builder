# SOP 生成器 · SOP Builder
**流程在你脑子里，你只要讲，它帮你变成员工第二天就能照着做的 SOP。**
**The process is already in your head. You talk, and it becomes an SOP a new hire can follow on day two.**

> Saysheji Boss PA · boss-pa-sop-builder

## 中文
### 它帮你做什么
- 不用你写：你讲上一次是怎么做的，它来整理，缺的地方一次只问一个问题。
- 浏览器里打开一张泳道图，人在行、阶段在列，你看着图改，比描述容易得多。
- 先锁定「现在怎么做」（Before），员工明天就能照着跑；再由两个新 agent 一个提案、一个挑毛病，讨论出「以后怎么做」（After），一项一项给你拍板。
- 最后得到一份 SOP 笔记：步骤 RACI 表、只有老板能做的事、特殊情况、还没解决的问题，旁边放着泳道图。
- 随时可以停，下次说「接着上次那个 SOP」就从原地继续。

### 适合谁 / 不适合谁
适合：想把一个常做的流程写成 SOP 交给员工的老板，有没有 vault 都可以。
不适合：想要它帮你搭 vault、整理整个生意的人，那是 Boss PA 主程序的工作。

### 装之前要有
- Claude Code
- 一个浏览器，用来看泳道图
- Python 3（泳道图的小网页用 Python 标准库在你电脑上跑）
- Boss PA 主程序的 vault（可选）：有的话 SOP 会自动放进对的位置；没有就放进你指定的文件夹

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打命令的话：

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/boss-pa-sop-builder
```

已经装了 Boss PA 主程序的话，它已经附带这个 skill（Setup 第 4 站就用它）。

### 装好之后怎么开始
开一个新的 Claude Code session，说：

> 帮我写 SOP

或者直接说是哪个流程，例如「write an SOP for how we handle a new order」。

### 它不会做的事
- 不叫你写东西，只叫你讲。
- 一次只问一个问题，不会丢一串问题给你。
- 每一个写入、每一个新文件、每一条发现，都是它先拟、你拍板。
- 你拒绝的发现也会记下来，不会被丢掉。
- 不推销任何产品或课程。
- 没有 vault 时，只建议流程和人的改变，不提任何机器、Lark 或 Data Hub。
- 泳道图的小网页只在你自己电脑（127.0.0.1）上跑，不另外装东西；代答功能默认关闭，只有你能打开。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

技术细节看 `boss-pa-sop-builder/SKILL.md`

## English
### What it does for you
- No writing: you describe the last time it happened, it does the ordering, and it fills the gaps one question at a time.
- A swimlane map opens in your browser, people on the rows and stages on the columns; correcting a picture is far easier than describing a process.
- First it locks how the work runs today (the Before), so staff can follow it tomorrow; then two fresh agents, one proposing and one critiquing, work out the better way (the After), brought to you one item at a time.
- You end with one SOP note: a step by step RACI table, what only the owner can do, special cases, and what is still unresolved, with the map filed beside it.
- Stop any time; say "continue the SOP" and it picks up where you left off.

### Who it is for
For: owners who want one repeated process written down for staff, with or without a vault.
Not for: building a vault or organizing a whole business; that is Boss PA Core's job.

### Before you install
- Claude Code
- A browser, to look at the map
- Python 3 (the map's small page runs on Python's standard library on your machine)
- A Boss PA Core vault (optional): with one, the SOP files itself in the right place; without one, it goes into a folder you choose

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt there and paste it into Claude Code.

If you prefer the command:

```bash
npx skills add Say-Sheji-Group-Sdn-Bhd/boss-pa-sop-builder
```

If you already have Boss PA Core, this skill came with it (Setup's Station 4 uses it).

### Start using it
Open a new Claude Code session and say:

> write an SOP

Or name the process, for example "write an SOP for how we handle a new order".

### What it never does
- Never asks you to write, only to talk.
- Never asks a batch of questions; one at a time.
- Every write, new file and finding is drafted by it and ruled on by you.
- Findings you decline are recorded, not dropped.
- Never sells a product or a course.
- Without a vault, it suggests only process and people changes, never a machine, Lark or a Data Hub.
- The map's page runs only on your own computer (127.0.0.1) and installs nothing; its stand in that answers for you is off until you switch it on.

### Updates
Update it together with your other Boss PA skills, using boss-pa-update.

Technical detail: `boss-pa-sop-builder/SKILL.md`

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
