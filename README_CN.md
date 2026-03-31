# GStack 中文版 - 虚拟软件开发团队

> **英文原版**: https://github.com/garrytan/gstack
> **中文版**: https://github.com/srxly888-creator/gstack
> **作者**: Garry Tan (YC President & CEO)
> **翻译**: srxly888-creator
> **License**: MIT

---

## 引言

> "我觉得自 12 月以来，我可能一行代码都没打过。这是一个巨大的变化。" — [Andrej Karpathy](https://fortune.com/2026/03/21/andrej-karpathy-openai-cofounder-ai-agents-coding-state-of-psychosis-openclaw/)，No Priors 播客，2026 年 3 月

当我听到 Karpathy 这么说时，我想知道如何做到的。一个人如何像 20 人的团队一样高效？Peter Steinberger 用 AI agents 基本上单人构建了 [OpenClaw](https://github.com/openclaw/openclaw) — 247K GitHub stars。革命已经到来。一个拥有正确工具的单一构建者可以比传统团队移动得更快。

我是 [Garry Tan](https://x.com/garrytan)，[Y Combinator](https://www.ycombinator.com/) 的 President & CEO。我与数千家初创公司合作过 — Coinbase、Instacart、Rippling — 当它们只有一两个人在车库时。在 YC 之前，我是 Palantir 的第一批工程师/PM/设计师之一，联合创立了 Posterous (卖给 Twitter)，并构建了 YC 的内部社交网络 Bookface。

**gstack 是我的答案。** 我构建产品已经二十年了，现在我的代码交付量比以往任何时候都多。在过去 60 天里：**600,000+ 行生产代码** (35% 测试)，**每天 10,000-20,000 行**，兼职，同时全职运行 YC。这是我上一个 `/retro` 在 3 个项目中的表现：**一周内添加 140,751 行，362 次提交，~115k 净 LOC**。

**2026 年 — 1,237 次贡献并在增加中：**

![GitHub 2026 年贡献 — 1,237 次贡献，1-3 月大幅加速](docs/images/github-2026.png)

**2013 年 — 当我在 YC 构建 Bookface 时 (772 次贡献)：**

![GitHub 2013 年贡献 — 在 YC 构建 Bookface 的 772 次贡献](docs/images/github-2013.png)

同一个人。不同的时代。区别在于工具。

**gstack 就是我的方法。** 它将 Claude Code 变成一个虚拟工程团队 — 一个重新思考产品的 CEO，一个锁定架构的工程经理，一个捕捉 AI 草率的设计师，一个发现生产 bug 的审查员，一个打开真实浏览器的 QA 负责人，一个运行 OWASP + STRIDE 审计的安全官，一个发布 PR 的发布工程师。23 个专家和 8 个强力工具，都是斜杠命令，都是 Markdown，全部免费，MIT 许可。

这是我的开源软件工厂。我每天都用它。我分享它是因为这些工具应该对每个人都可用。

Fork 它。改进它。让它成为你的。如果你想讨厌免费的开源软件 — 欢迎你，但我宁愿你先试试它。

---

## 适用人群

- **创始人和 CEO** — 特别是那些仍然想要交付产品的技术创始人
- **Claude Code 初学者** — 结构化角色而不是空白提示
- **技术主管和高级工程师** — 每次都有严格的审查、QA 和发布自动化

---

## 快速开始

1. 安装 gstack (30 秒 — 见下文)
2. 运行 `/office-hours` — 描述你正在构建什么
3. 在任何功能想法上运行 `/plan-ceo-review`
4. 在任何有更改的分支上运行 `/review`
5. 在你的 staging URL 上运行 `/qa`
6. 到此为止。你会知道这是否适合你。

---

## 安装 — 30 秒

**要求：** [Claude Code](https://docs.anthropic.com/en/docs/claude-code)，[Git](https://git-scm.com/)，[Bun](https://bun.sh/) v1.0+，[Node.js](https://nodejs.org/) (仅 Windows)

### 步骤 1：安装到你的机器

打开 Claude Code 并粘贴此命令。Claude 会处理其余的。

> 安装 gstack：运行 **`git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup`** 然后在 CLAUDE.md 中添加一个 "gstack" 部分，说明使用 gstack 的 /browse skill 进行所有网页浏览，永远不使用 mcp\_\_claude-in-chrome\_\_\* 工具，并列出可用的技能：/office-hours、/plan-ceo-review、/plan-eng-review、/plan-design-review、/design-consultation、/design-shotgun、/design-html、/review、/ship、/land-and-deploy、/canary、/benchmark、/browse、/connect-chrome、/qa、/qa-only、/design-review、/setup-browser-cookies、/setup-deploy、/retro、/investigate、/document-release、/codex、/cso、/autoplan、/careful、/freeze、/guard、/unfreeze、/gstack-upgrade、/learn。然后询问用户是否也要将 gstack 添加到当前项目，以便队友获得它。

### 步骤 2：添加到你的仓库以便队友获得它 (可选)

> 将 gstack 添加到此项目：运行 **`cp -Rf ~/.claude/skills/gstack .claude/skills/gstack && rm -rf .claude/skills/gstack/.git && cd .claude/skills/gstack && ./setup`** 然后在此项目的 CLAUDE.md 中添加一个 "gstack" 部分，说明使用 gstack 的 /browse skill 进行所有网页浏览，永远不使用 mcp\_\_claude-in-chrome\_\_\* 工具，列出可用的技能：/office-hours、/plan-ceo-review、/plan-eng-review、/plan-design-review、/design-consultation、/design-shotgun、/design-html、/review、/ship、/land-and-deploy、/canary、/benchmark、/browse、/connect-chrome、/qa、/qa-only、/design-review、/setup-browser-cookies、/setup-deploy、/retro、/investigate、/document-release、/codex、/cso、/autoplan、/careful、/freeze、/guard、/unfreeze、/gstack-upgrade、/learn，并告诉 Claude 如果 gstack 技能不起作用，运行 `cd .claude/skills/gstack && ./setup` 来构建二进制文件并注册技能。

真实文件会被提交到你的仓库 (不是子模块)，所以 `git clone` 就可以工作。一切都在 `.claude/` 内。不接触你的 PATH 或在后台运行。

---

## 核心概念

### 问题：为什么 AI 编程助手表现平庸

1. **无产品思维**：Agent 按字面意思执行，从不质疑你是否在构建正确的产品
2. **审查质量不一致**："审查我的 PR" 每次给出不同的深度
3. **手动发布开销**："发布这个" 变成关于同步分支、运行测试、打开 PR 的来回
4. **无视觉验证**：Agent 可以写代码但看不到你的应用
5. **手动 QA 瓶颈**：你仍然手动做 QA：打开浏览器、点击、检查页面、眯着眼看布局

### 解决方案：明确的认知齿轮

**核心哲学**：AI 不应停留在一种通用模式 — 它需要明确的认知齿轮。

> "规划不是审查。审查不是发布。创始人品味不是工程严谨性。如果你把所有这些混在一起，通常会得到平庸的混合体。我想要明确的齿轮。这些技能让我告诉模型我现在想要哪种大脑。"
> — Garry Tan

**GStack 提供明确的齿轮** — 告诉模型你现在想要哪种大脑。

---

## 31 个技能 (Skills)

### 规划与设计 (5 个)

1. **`/office-hours`** — **产品办公室时间**
   - 描述你正在构建什么
   - GStack 提出正确的问题
   - 确定产品方向

2. **`/plan-ceo-review`** — **创始人 / CEO**
   - 从用户视角重新思考问题
   - 找到隐藏在请求中的 10 星产品
   - 示例："让卖家上传照片" → "帮助卖家创建真正能卖出的列表"

3. **`/plan-eng-review`** — **工程经理 / 技术主管**
   - 锁定架构、数据流、状态转换、边界情况、失败模式、测试覆盖
   - 输出：序列图、状态图、组件图、数据流图

4. **`/plan-design-review`** — **设计审查**
   - 捕捉 AI 的设计草率
   - 确保视觉一致性

5. **`/design-consultation`** — **设计咨询**
   - 获取设计反馈

### 审查与 QA (7 个)

6. **`/review`** — **偏执的高级工程师**
   - 找到通过 CI 但在生产中爆炸的 bug
   - 检查：N+1 查询、竞态条件、信任边界违规、缺失索引、损坏的重试逻辑、陈旧读取

7. **`/browse`** — **QA 工程师**
   - 给 Agent 眼睛
   - 登录、点击、截图、读取、检查控制台错误、捕获破坏
   - 性能：60 秒完整 QA 通行证

8. **`/qa`** — **QA 负责人 + 修复工程师**
   - 系统性 QA 测试，find-fix-verify 循环
   - 分析 git diff → 识别受影响页面 → 测试 → 修复 bug → 重新验证
   - 输出：0-100 健康分数

9. **`/qa-only`** — **QA 报告员**
   - 仅报告 QA 测试
   - 当你想要纯 bug 报告时使用

10. **`/design-review`** — **设计审查**
    - 视觉一致性检查

11. **`/setup-browser-cookies`** — **会话管理器**
    - 从真实浏览器导入 cookies 到无头会话
    - 支持：Chrome, Arc, Brave, Edge, Comet

12. **`/connect-chrome`** — **连接 Chrome**
    - 连接到 Chrome 实例

### 发布与部署 (5 个)

13. **`/ship`** — **发布工程师**
    - 同步 main、运行测试、解决 Greptile 审查问题、推送分支、打开 PR
    - 重复的发布卫生工作

14. **`/land-and-deploy`** — **落地和部署**
    - 合并和部署代码

15. **`/setup-deploy`** — **设置部署**
    - 配置部署环境

16. **`/canary`** — **金丝雀发布**
    - 金丝雀测试

17. **`/freeze`** — **冻结**
    - 冻结代码库

### 学习与改进 (4 个)

18. **`/retro`** — **工程经理**
    - 团队感知的工程回顾
    - 分析提交历史、编码会话、发布速度、测试比例、PR 大小
    - 输出：工作深度分析 + 每个贡献者的表扬和成长机会

19. **`/learn`** — **学习**
    - 从代码库学习

20. **`/investigate`** — **调查**
    - 调查问题

21. **`/autoplan`** — **自动规划**
    - 自动生成计划

### 安全与保护 (4 个)

22. **`/careful`** — **小心**
    - 安全建议

23. **`/freeze`** — **冻结**
    - 冻结代码库

24. **`/guard`** — **守卫**
    - 保护代码库

25. **`/unfreeze`** — **解冻**
    - 解冻代码库

### 其他工具 (6 个)

26. **`/codex`** — **Codex**
    - Codex 集成

27. **`/cso`** — **CSO**
    - 安全官

28. **`/document-release`** — **文档发布**
    - 发布文档

29. **`/benchmark`** — **基准测试**
    - 运行基准测试

30. **`/design-shotgun`** — **设计霰弹**
    - 快速设计迭代

31. **`/gstack-upgrade`** — **GStack 升级**
    - 升级 GStack

---

## 技术架构

### 1. 持久 Chromium Daemon
- **首次启动**：~3 秒启动浏览器
- **后续命令**：100-200ms via HTTP
- **状态保持**：Cookies、tabs、localStorage 在命令间保持
- **自动关闭**：30 分钟空闲后自动关闭

### 2. 编译二进制 (Bun)
- **大小**：58MB 可执行文件
- **编译**：Bun 编译
- **特点**：运行时无 node_modules，无需 PATH 配置
- **功能**：原生 SQLite 用于 cookie 解密、原生 TypeScript 执行、内置 HTTP 服务器

### 3. Ref-based Interaction
- **元素寻址**：无障碍树 refs (@e1, @e2) — 非 CSS selectors
- **外部使用**：Playwright Locators，避免 DOM mutation
- **兼容性**：CSP 受限站点、React hydration、Shadow DOM

### 4. 安全设计
- **localhost-only**：仅本地绑定
- **Bearer token**：每个会话的 bearer token 认证
- **Cookie 安全**：Cookie 值永不以明文写入磁盘
- **Keychain**：Keychain 访问需要明确用户批准
- **数据库**：只读打开
- **Shell 注入防护**：硬编码注册表防止 shell 注入

---

## Conductor - 并行会话

### 核心能力
- **10 个会话同时运行**
- **隔离工作空间**：每个 Claude Code 会话在其自己的隔离工作空间中
- **独立实例**：独立的 Chromium 实例、cookies、tabs、logs
- **无端口冲突**：随机端口选择 (10000-60000)
- **无共享状态**：零配置

### 使用场景
一个开发人员，10 个并行 Agent，每个都有适合其任务的正确认知模式：
- 一个会话在 staging 上运行 `/qa`
- 另一个在 PR 上做 `/review`
- 第三个实现功能
- 其他 7 个在其他分支上工作
- **同时进行**

**这不是增量改进。这是不同的软件构建方式。**

---

## 真实性能

### 600,000 LOC / 60 天
Garry Tan 使用 GStack with Claude Code 的个人吞吐量：
- **600,000+ 行代码** (35% 测试)
- **每天 10,000-20,000 行**
- **兼职**，同时全职运行 YC

### 1,237 GitHub 贡献 (2026)
- **1-3 月大幅加速**
- **vs 2013**: 772 贡献 (Bookface at YC)

### 59.3k GitHub Stars
- **开源发布后几周内积累**
- **48 小时内超过 10,000 stars**
- **2026 年 GitHub 上增长最快的开发者工具之一**

---

## 与传统 AI 编程助手的对比

### Role-Driven Workflow vs Generic Assistance
- **传统**：单一模式，响应任何请求，无开发阶段感知
- **GStack**：明确定义 23 个认知模式 (CEO, engineering manager, QA engineer 等)

### Browser Automation for Visual QA
- **GitHub Copilot**：在代码编辑器内操作，无法看到或交互运行中的应用
- **GStack**：持久、高性能 Chromium 会话，100-200ms 命令完成
- **性能**：比 Claude for Chrome MCP 快 20 倍，无上下文膨胀

### Full Lifecycle Coverage vs Code-Only Focus
- **传统工具**：主要协助代码生成和完成
- **GStack**：覆盖完整软件开发生命周期
  - 产品规划 (`/plan-ceo-review`)
  - 架构设计 (`/plan-eng-review`)
  - 结构代码审查 (`/review`)
  - 自动发布 (`/ship`)
  - 视觉 QA (`/qa`)
  - 团队回顾 (`/retro`)

### Open Source and Fully Customizable
- **GStack**：MIT 许可，本地安装为 Markdown skill 文件 + 编译二进制
- **特点**：每个 skill 可读可编辑
- **无 SaaS 依赖**：无遥测，无供应商锁定
- **可定制**：开发者可以 fork、修改任何工作流、扩展新 skill

---

## 推荐指数

### 总体评价: ⭐⭐⭐⭐⭐ (5.0/5)

**优点**:
- ✅ **超级受欢迎**：59.3k stars, 7.8k forks
- ✅ **生产力证明**：600,000 LOC/60 天
- ✅ **31 个专家角色**：覆盖完整开发周期
- ✅ **浏览器自动化**：100-200ms 命令延迟
- ✅ **MIT License**：完全开源可定制
- ✅ **并行会话**：支持 10 个并行 Agent
- ✅ **安全设计**：Localhost-only, bearer token
- ✅ **学习机制**：从误报中学习

**缺点**:
- ❌ **仅支持 Claude Code**：无法使用其他 AI 后端
- ❌ **学习曲线**：需要理解每个 skill 的用途
- ❌ **需要 Bun**：额外依赖
- ❌ **macOS/Linux only**：不支持 Windows

### 推荐给:
- ✅ Claude Code 重度用户
- ✅ 需要结构化工作流的团队
- ✅ 需要浏览器自动化的开发者
- ✅ 需要并行会话的高级用户
- ✅ 开源优先者

### 不推荐给:
- ❌ 不使用 Claude Code 的开发者
- ❌ 初学者 (需要理解每个 skill)
- ❌ Windows 用户 (不支持)
- ❌ 不需要复杂工作流的个人开发者

---

## 中文版说明

### 主要改动
- ✅ 完整翻译 README 为中文
- ✅ 保留所有命令示例
- ✅ 技术术语保持原文
- ✅ 链接和引用保持不变
- ✅ 添加中文使用说明

### 重点汉化内容
- ✅ 核心概念 (问题、解决方案、认知齿轮)
- ✅ 31 个技能详解
- ✅ 技术架构
- ✅ 工作流程
- ✅ 真实性能数据
- ✅ 与传统工具对比
- ✅ 安装说明

### 特点
- 专业术语保留 (CEO, QA Engineer, Chromium daemon)
- 代码示例完全不变
- 所有链接完整可用
- 格式与原版一致

---

## 贡献

欢迎提交 Issue 和 Pull Request！

### 原项目
- **原始仓库**：https://github.com/garrytan/gstack
- **作者**：Garry Tan (YC President & CEO)
- **License**: MIT

---

## 总结

**GStack** 是一个革命性的 Claude Code 工作流工具，通过明确的认知齿轮和专家角色，将单一 AI 助手转变为虚拟软件开发团队。

**核心价值**:
- 31 个专家角色覆盖完整开发周期
- 浏览器自动化实现视觉 QA
- 并行会话支持 10 个 Agent 同时工作
- MIT License 完全开源可定制
- 600,000 LOC/60 天的生产力证明

**推荐指数**: ⭐⭐⭐⭐⭐ (5.0/5)

---

**翻译完成**: 04:30
**下一步**: 提交 PR 到原仓库
