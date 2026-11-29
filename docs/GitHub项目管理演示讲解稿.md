# Interest Tracker — GitHub 项目管理演示讲解稿

> 用途：课程大作业「项目进度管理」答辩/展示口述稿  
> 建议时长：**8～12 分钟**（讲管理过程为主，产品功能演示可另加 3～5 分钟）  
> 仓库：https://github.com/interest-tracker-project/interest-tracker  
> 看板：https://github.com/orgs/interest-tracker-project/projects/1  

---

## 一、开场怎么说（约 1 分钟）

**建议口播：**

> 我们小组开发的业务系统是 **Interest Tracker（兴趣足迹）**，用来统一管理影视、音乐、摄影、旅游等多兴趣记录。  
> 本次大作业的重点，不只是写出功能，而是用 **GitHub** 完成可追溯的项目进度管理：需求拆解、任务看板、成员角色、代码评审与持续集成。  
> 之前课程里接触过 Azure DevOps；我们把同等能力迁移到 GitHub，并按真实代码缺口规划了里程碑与工作项。

**一句话定位：**

| 维度 | 内容 |
|------|------|
| 业务系统 | Interest Tracker（Vue3 + Spring Boot） |
| 管理平台 | GitHub Organization + Issues + Projects + Actions |
| 管理目标 | 让进度、责任人、交付物可演示、可审计 |

---

## 二、推荐演示顺序（按页面点）

打开浏览器前先登录有权限的账号，建议按下面 **6 个页面** 讲，不要跳来跳去。

### 第 1 步：组织与仓库概览（约 1 分钟）

**打开：** https://github.com/interest-tracker-project/interest-tracker  

**讲什么：**

1. 这是组织 `interest-tracker-project` 下的正式仓库（Public，方便评委查看）。  
2. 代码结构：`frontend/`、`backend/`、`requirements/`、`api-doc/`、`.github/workflows/`。  
3. README 说明项目是什么；需求文档在 `requirements/`，对应 Azure 里的 Wiki/需求链接。

**对应 Azure：** Overview / Summary / Repos Files  

**可指着说：**

> 项目首页相当于 Azure 的 Overview：能看到仓库说明、最近提交和文档入口。

---

### 第 2 步：成员与角色（约 1 分钟）

**打开：** https://github.com/orgs/interest-tracker-project/teams  

**讲什么：**

我们按职责建了 3 个 Team，对应 Azure 的 Group rules / Access Level：

| Team | 对应 Azure | 仓库权限 | 职责 |
|------|------------|----------|------|
| `developers` | Developers / Basic | Write | 开发、提交 PR |
| `testers` | Tester / Basic | Triage | 提 Bug、验收、维护测试清单 |
| `stakeholders` | Stakeholder | Read | 只看进度与文档，不改代码 |

**口播要点：**

> 不是所有人都给写权限。干系人只能看，测试能管 Issue，开发才能推代码。这和 Azure 里 Stakeholder / Basic 分权是同一思路。

**Tips：** 若现场有同学账号，可点进某个 Team 展示成员列表。

---

### 第 3 步：工作项与里程碑（约 2 分钟）——重点

**打开 Issues：** https://github.com/interest-tracker-project/interest-tracker/issues  

**打开 Milestones：** https://github.com/interest-tracker-project/interest-tracker/milestones  

**讲 Labels（类型 ≈ Work Item Type）：**

- `type:epic / story / task / bug / chore`  
- `area:*`（movie、photo、infra…）≈ Area Path  
- `priority:p0/p1/p2`

**讲三个 Milestone（≈ Sprint / 迭代）：**

| Milestone | 主题 | 讲解角度 |
|-----------|------|----------|
| M1-Demo-Hardening | 演示加固 | 鉴权、CI、分支保护、文档 |
| M2-Feature-Complete | 功能补齐 | TMDB 搜索 UI、详情页、个人中心等 |
| M3-Polish-Optional | 可选增强 | Redis / RabbitMQ / AI —— **明确说是 Backlog，本迭代不做** |

**口播要点（体现「根据已有代码规划」）：**

> 工作项不是空写的。我们先盘点了代码：影视后端搜索接口已有但前端未接、图书/球赛缺详情页、JWT 拦截偏松、没有 CI……  
> 已完成的能力建成 Closed Issue（如登录、Dashboard、摄影 COS），待做的进 Open Issue，这样看板上能同时看到 **Done / Doing / Todo**，进度真实。

**现场建议点开 2 个 Issue 念标题即可：**

- 已完成示例：`【已完成】Dashboard…`（Closed）  
- 进行中示例：`JWT 拦截器强制鉴权` 或 `前端对接 TMDB 搜索`  
- Backlog 示例：`【Backlog】Redis…`（证明有规划、有取舍）

**对应 Azure：** Boards → Work items / Sprints  

---

### 第 4 步：Project 看板（约 2 分钟）——最像 Azure Dashboard

**打开：** https://github.com/orgs/interest-tracker-project/projects/1  

**操作：** 右上角视图切到 **Board**（看板）。

**讲列：**

| 列 | 含义 | 演示时怎么说 |
|----|------|----------------|
| Todo | 待办 | 还没开工 |
| In Progress | 进行中 | 已指派、正在做（如 CI 曾在此列） |
| Done | 已完成 | 含基线能力 + 已关闭任务（如分支保护、CI） |

**可顺带点：**

1. **Filter / Group** 按 Assignee、Milestone、Label  
2. **Insights**（若有）看完成趋势 ≈ Burnup  
3. 指派给我的任务 ≈ Azure「Work assigned to me」

**口播要点：**

> 这就是我们的进度驾驶舱。评委一眼能看到：多少已完成、谁在做什么、下一迭代还剩什么。  
> Azure Dashboard 里的 Work items、指派列表、燃尽/燃起，我们用 Project Board + Insights + Milestone 进度条组合呈现。

---

### 第 5 步：代码管理与分支保护（约 1.5 分钟）

**打开：**  

- Branches：仓库 → Code → 分支列表，或  
- Settings → Branches（分支保护规则）  
- Pull requests：https://github.com/interest-tracker-project/interest-tracker/pulls  

**讲什么：**

1. 默认分支 `main`，已开启 **Require a pull request before merging**。  
2. 日常用 `feature/*` 开发，经 PR 合入（示例：CI 的 PR #27）。  
3. Issue 与 PR 联动：PR 描述写 `Fixes #9`，合并后自动关 Issue。

**对应 Azure：** Repos → Branches / Pull requests  

**口播要点：**

> 代码不是直接推主分支。和 Azure 一样强调评审与可追溯：谁改了什么、为哪个任务改的、什么时候合进主干。

**现场可展示：** 已合并的 [PR #27](https://github.com/interest-tracker-project/interest-tracker/pull/27)（GitHub Actions CI）。

---

### 第 6 步：流水线 CI（约 1.5 分钟）

**打开：** https://github.com/interest-tracker-project/interest-tracker/actions  

**讲什么：**

1. Workflow 名：**CI**（文件：`.github/workflows/ci.yml`）。  
2. 触发：`push` / `pull_request` 到 `main`。  
3. 两个 Job：  
   - **Backend (Maven)**：JDK 17，`mvn package`  
   - **Frontend (Vue)**：Node 20，`npm ci` + `vite build`  
4. 指着绿色勾：说明主干处于可构建状态。

**对应 Azure：** Pipelines  

**口播要点：**

> 每次合并进 main 都会自动构建。失败了大家立刻知道，不会把坏代码当成“已完成”。这对应 Azure Pipelines 的持续集成。

---

## 三、可选加分：产品功能快速演示（3～5 分钟）

若时间允许，**切到本地运行的前端**，按这条路径点一遍（证明看板里的“已完成”是真的）：

1. 注册 / 登录  
2. Dashboard 数据概览  
3. 影视 / 音乐列表与详情  
4. 摄影上传（若 COS 可用）  
5. Timeline  

**话术衔接：**

> 刚才看板里 Closed 的工作项，对应的就是这些已经交付的功能；Open 的则是下一阶段要补的，例如 TMDB 前端搜索、图书详情页。

---

## 四、对照表（答辩被问「和 Azure 什么关系」时用）

| Azure DevOps | 我们在 GitHub 的落地 | 演示入口 |
|--------------|----------------------|----------|
| Overview / Summary | README + 仓库首页 | 仓库主页 |
| Wiki / 需求文档 | `requirements/` + docs | 仓库文件树 |
| Users / Group rules | Org Teams + 权限 | Teams |
| Work items | Issues + Labels | Issues |
| Boards / Dashboard | Projects Board + Insights | Project #1 |
| Sprints | Milestones M1/M2/M3 | Milestones |
| Repos / Branches / PR | Git + 分支保护 + PR | Branches / PRs |
| Pipelines | GitHub Actions CI | Actions |
| Test Plans | 冒烟测试 Issue（勾选清单） | Issue #24 等 |

---

## 五、可能被问到的问题 & 简答

**Q1：为什么不用 Azure，改用 GitHub？**  
> 代码本来就在 Git 上；GitHub 把代码、任务、CI 放在同一平台，协作成本更低，也和业界常见开源/团队实践一致。能力上可以覆盖课程要求的进度管理要素。

**Q2：工作项是怎么来的？会不会是事后补的？**  
> 是根据代码审计列的：已实现模块做成 Done 基线；缺口（鉴权加固、TMDB 前端、详情页、CI 等）做成 Todo/Doing；Redis/AI 等进 M3 Backlog，主动说明范围取舍。

**Q3：CI 为什么跳过测试 / typecheck 不阻断？**  
> 当前仓库单测覆盖仍少，CI 先保证「可编译构建」这条主干质量门禁；typecheck 与 vue-tsc 版本存在兼容问题，已单独步骤并不阻断构建，后续可在 M1/M2 继续加强。

**Q4：私有仓库为什么改成 Public？**  
> 免费组织私有库无法开分支保护；公开后可启用 PR 保护，也方便老师直接打开链接验收。

**Q5：有没有燃尽图？**  
> GitHub Project Insights 提供完成趋势；Milestone 有完成百分比。精细度不如 Azure 原生 Burnup，但足够展示迭代进度。

---

## 六、演示前 5 分钟检查清单

- [ ] 能打开仓库、Project、Actions（网络/代理正常）  
- [ ] 看板视图为 **Board**，能看到 Todo / In Progress / Done  
- [ ] 至少记得 1 个 Closed Issue、1 个 Open Issue、1 个 Backlog Issue 的标题  
- [ ] 能打开 PR #27 与 Actions 绿色成功记录  
- [ ] Teams 三个角色名称能脱口而出  
- [ ] （可选）本地前后端已启动，备用产品演示  

---

## 七、推荐时间分配（总计约 10 分钟）

| 时段 | 内容 | 时长 |
|------|------|------|
| 0:00–1:00 | 开场：业务系统 + 管理目标 | 1′ |
| 1:00–2:00 | 仓库 & Teams | 1′ |
| 2:00–4:00 | Issues + Milestones（强调按代码规划） | 2′ |
| 4:00–6:00 | Project 看板 | 2′ |
| 6:00–7:30 | 分支保护 + PR | 1.5′ |
| 7:30–9:00 | Actions CI | 1.5′ |
| 9:00–10:00 | 对照 Azure + 收尾/答疑 | 1′ |
| （可选） | 产品功能走查 | +3～5′ |

---

## 八、收尾金句（可直接念）

> 总结一下：我们用 GitHub 搭了一套完整的项目进度管理闭环——**用 Milestone 管迭代，用 Issue 管任务，用 Project 看板看全局，用 PR 管代码质量，用 Actions 管持续集成，用 Teams 管角色权限**。  
> 任务清单来自对 Interest Tracker 真实代码的差距分析，而不是空看板。这样既完成了课程要求的进度管理演示，也反哺了后续开发优先级。

---

## 九、快速链接汇总

| 名称 | URL |
|------|-----|
| 组织 | https://github.com/interest-tracker-project |
| 仓库 | https://github.com/interest-tracker-project/interest-tracker |
| 看板 | https://github.com/orgs/interest-tracker-project/projects/1 |
| Issues | https://github.com/interest-tracker-project/interest-tracker/issues |
| Milestones | https://github.com/interest-tracker-project/interest-tracker/milestones |
| Actions | https://github.com/interest-tracker-project/interest-tracker/actions |
| Teams | https://github.com/orgs/interest-tracker-project/teams |
| CI PR 示例 | https://github.com/interest-tracker-project/interest-tracker/pull/27 |
