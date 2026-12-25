<p align="center"><img src="docs/brand/banner.png" alt="心飞 PM Skill · ITXINFEI PM SKILL" width="100%"/></p>

<h1 align="center">itxinfei-pm-skill · 产品经理全链路 AI 助手</h1>

<p align="center">
  <b>76 个模块装进一个 skill，装一次，13 种 AI 工具都能用</b><br/>
  需求发现 · 用户调研 · 竞品市场 · 策略规划 · 方案设计 · 文档输出 · 协作沟通 · 数据度量 · 商用增长 · 自我成长 · 中文原生 · Apache-2.0
</p>

<p align="center">
  <a href="https://gitee.com/itxinfei/itxinfei-pm-skill" target="_blank"><b>Gitee</b></a> ·
  <a href="https://github.com/itxinfei/itxinfei-pm-skill" target="_blank"><b>GitHub</b></a> ·
  <a href="https://www.npmjs.com/package/itxinfei-pm-skill" target="_blank"><b>npm</b></a> ·
  <a href="https://itxinfei-pm-skill.pages.dev/"><b>🌐 官网</b></a> ·
  <a href="https://itxinfei-pm-skill.pages.dev/demo/"><b>🖥️ 在线演示</b></a> ·
  <a href="https://github.com/itxinfei/itxinfei-pm-skill/releases"><b>发行版</b></a> ·
  <a href="https://github.com/itxinfei/itxinfei-pm-skill/issues"><b>Issues</b></a>
</p>

<p align="center">
  <a href="https://gitee.com/itxinfei/itxinfei-pm-skill/stargazers"><img src="https://gitee.com/itxinfei/itxinfei-pm-skill/badge/star.svg?theme=gvp" alt="star"></a>
  <a href="https://gitee.com/itxinfei/itxinfei-pm-skill/members"><img src="https://gitee.com/itxinfei/itxinfei-pm-skill/badge/fork.svg?theme=gvp" alt="fork"></a>
</p>

<p align="center"><b>简体中文</b> · <a href="README.en.md">English</a></p>

<p align="center"><sub>本项目是命令行 AI Skill（npm 包），没有图形界面；在线演示为静态页面、入口访问码 <code>itxinfei</code>。当前版本 <code>1.2.7</code>，基于 Apache-2.0 协议开源。</sub></p>

---

> **⚠️ 先说清楚：克隆下来跑不起来是正常的**
>
> 本仓库只开放源码，不含建库脚本。数据库表结构与初始化数据随商业授权 / 私有化部署交付，克隆后启动连不上数据源属于预期现象，不是文件漏传。
>
> - **只想知道长什么样** → 点上面的演示地址，静态 mock 数据，不用装任何东西。
> - **要能真跑起来** → 拿预置虚拟机镜像（数据库、缓存、注册中心、消息队列全部配好，导入即用），或走私有化交付同时获取建库脚本。
> - **只想读代码、看架构** → 完全不受影响。
>
> 联系方式见文末。

## 60 秒看懂

itxinfei-pm-skill 是一个**产品经理干活用的中文 AI 助手 Skill**：把需求、调研、竞品、策略、PRD、评审、数据、增长等 76 个模块装进单个 skill，通过一条命令安装到本机检测到的 13 种 AI 工具（国产 4 个、国外 8 个、通用 `.agents/skills`）。它不是重写一遍你的材料，而是**先读你给的东西再问一句**，按「结论 / 产出 / 链路」三种方式给结果，并对产出做六视角评审与 0-3 分打分，有一项 0 分直接判不能发。

| 维度 | 说明 |
| --- | --- |
| 定位 | 产品经理全流程 AI Skill（提示词 + 模板 + 样例 + CLI + HTML 报告），非独立 SaaS 服务 |
| 形态 | npm 包（`itxinfei-pm-skill`，bin 入口 `bin/index.js`）+ 可粘贴的 `system-prompt.md` |
| 内容规模 | 76 个模块（十类）、13 种 AI 工具适配、6 条链路、6 视角评审、15 模板 + 15 样例、27 条回归用例、3 个 HTML 报告 |
| 运行方式 | `npm install -g` 后 `itxinfei-pm-skill install`，或 `npx` 单次运行，或下载 zip / 粘贴系统提示词 |
| 开源 | Apache-2.0（见 [LICENSE](LICENSE)） |

> **它解决的痛点**：材料散在各处、每次从头盘问 → 先读再问；产出质量没标准、能不能发靠感觉 → 六视角评审 + 0-3 分打分，0 分否决；一种工具一套插件包、装不全 → 单个 skill 一键装 13 种工具。

## 三条主线

1. **先分诊再接活**：判断类给结论 + 依据（不写文档），产出类对着模块出东西（PRD / 路线图 / 评审），链路类走 A-F 六条流程（想法到能开发、版本规划、数据归因、调研、竞品立项、上线自查）；上一步产出必须是下一步的合法输入。
2. **评审与打分闭环**：产品、研发、测试、设计、运营、法务六视角各挑一遍，按阻断 / 重要 / 建议分级，结论三档（能上 / 有条件能上 / 不能上）；PRD、竞品、复盘、立项、访谈、上线计划六类材料各五项 0-3 分，有一项 0 分直接判不能发。
3. **一次安装多工具复用**：单个 skill 自动扫描本机已安装的 AI CLI / IDE，逐份拷贝到各工具目录，改一处不用改十三处；模板、样例、文档、HTML 报告随包分发，AI 直接读原件而非凭记忆默写。

## 关键数字

以下为 2026-12-19 对当前工作区的结构统计与项目自述（非性能压测数据）：

- **版本**：`package.json` 与 `manifest.json` 均为 **1.2.7**；Node 版本见 `.nvmrc`（**24.16.0**）。
- **模块**：**76 个**，分十类（需求发现与优先级 8、用户调研 11、竞品与市场 9、策略与规划 8、方案设计 7、文档输出 5、协作沟通 9、数据与度量 7、商用与增长 7、自我迭代与成长 5）。
- **适配工具**：**13 种**目标（国产 WorkBuddy · TraeCode CN · Trae · 豆包；国外 Claude Code · Codex · Gemini CLI · Cursor · Windsurf · Kiro · OpenCode · Continue；通用 Cline · Roo Code 等 `.agents/skills`）。
- **方法资产**：**6 条**核心链路（A-F）、**6 视角**评审、**3 档**严格度（快速过筛 / 标准 / 终审）、**15 个模板 + 15 份样例**、**27 条**行为回归用例、**3 个**单文件 HTML 报告模板、**92 条**提示词（见 [docs/prompt-reference.md](docs/prompt-reference.md)）。
- **CLI 命令**：`status / install / template / example / doc / flow / deliver / score / asset / eval / manifest / info`。
- **界面素材**：`docs/screenshots/` 附 **4 张**本机真实 CLI 输出截图（终端外框仅为排版呈现，输出内容未改动）；`docs/demo/` 为单页静态演示；`docs/paid/` 附商业交付说明（md + docx）。
- **CI / 部署**：`.github/workflows/` 含 `check.yml`（检查）与 `deploy-cf-pages.yml`（官网 / 演示部署到 Cloudflare Pages）。
- **许可**：Apache-2.0（见 [LICENSE](LICENSE)）。

## 为什么选它

- **装一次全都有**：单个 skill 自动扫描本机工具并逐份安装，不用像其他项目那样挑着装九个插件包；覆盖前旧版备份到 `~/.itxinfei-pm-skill-backup/`，装坏可回退。
- **先读再问、不从头盘问**：手上有访谈、竞品截图、需求清单、数据表或上线计划时，先说明「从这份东西里看到三件事」，用户纠正一句就继续；材料不够会直接报缺什么，不拿通用话术糊。
- **给产出打分而非重写**：对已有 PRD / 竞品 / 复盘等按五项 0-3 分评分，扣分挂原文引用，有一项 0 分直接判不能发；能发就说能发，最多两条加分项。
- **只报分歧、不报流水账**：六视角评审把两个视角判断相反的地方单独拎出来，聚焦会上真正要吵的决策点，而不是十几条泛泛的「建议完善异常流程」。
- **中文原生、贴近国内研发节奏**：按双周迭代、需求评审会、老板一句话要东西等场景编写，不是英文资料的翻译搬运。
- **产出可直接交付**：三个内联样式 HTML 报告模板（汇报 / 评审 / 打分），双击可看、可直接打印成 PDF；`deliver feishu` 可转成飞书可导入稿并挑出会变形的表格与标题层级。
- **机器可读与可回归**：`manifest.json` 导出 76 个模块的 id / 分类 / 定义，`score all` 用 27 条用例做回归，同一批输出跑两次分数一致。

## 界面预览

本项目是命令行 AI Skill（npm 包），**没有图形界面**；以下为 2026-12-15 在本机实际运行 `bin/index.js` 的真实输出，终端外框仅为排版呈现，输出内容未改动：

<div align="center">
<img src="docs/screenshots/cli-help.png" alt="终端实测 · CLI 命令总览" width="100%">
</div>

<p align="center"><sub>终端实测 · CLI 命令总览（node bin/index.js --help）</sub></p>

<div align="center">
<img src="docs/screenshots/cli-info.png" alt="终端实测 · Skill 元信息" width="100%">
</div>

<p align="center"><sub>终端实测 · Skill 元信息（node bin/index.js info）</sub></p>

<div align="center">
<img src="docs/screenshots/cli-template.png" alt="终端实测 · PRD 模板" width="100%">
</div>

<p align="center"><sub>终端实测 · PRD 模板（node bin/index.js template prd）</sub></p>

<div align="center">
<img src="docs/screenshots/cli-eval.png" alt="终端实测 · 行为回归用例列表" width="100%">
</div>

<p align="center"><sub>终端实测 · 行为回归用例列表（node bin/index.js eval）</sub></p>

在线静态演示（访问码 `itxinfei`）：[Cloudflare 在线演示](https://itxinfei-pm-skill.pages.dev/demo/)。

## 系统架构

项目由「核心提示词 + 内容资产 + CLI 安装器 + 文档站点」四部分组成，无后端服务、无数据库。

```text
itxinfei-pm-skill/
├── package.json · package-lock.json · .nvmrc     npm 包定义（bin: itxinfei-pm-skill → bin/index.js，Node 24.16.0）
├── bin/index.js                                    CLI 入口（status/install/template/example/doc/flow/deliver/score/asset/eval/manifest/info）
├── skill-source/
│   ├── system-prompt.md                           核心系统提示词（可直接粘贴进任意 AI）
│   ├── manifest.json                              76 个模块的机器可读清单（id/分类/定义）
│   └── triggers.md                                 触发词与分诊规则
├── docs/                                          能力清单、92 条提示词、工作流、工具速查、FAQ、同类盘点、成长路线、打分与交付说明
├── templates/                                     15 个模板（PRD / OKR / 路线图 / 画像 / GTM 等）
├── examples/                                       15 份样例（每份末尾写明「为什么算合格」）
├── assets/                                        3 个单文件 HTML 报告模板（report / review / grade）
├── evals/                                          27 条行为回归用例
├── scripts/                                       check.js 等检查 / 打包脚本
├── install.ps1 · install.sh                       Windows / macOS·Linux 一键安装脚本
├── manifest.json                                  包级清单（id/name/version/author/repo/license/totalModules）
├── docs/demo/ · docs/screenshots/ · docs/brand/ · docs/paid/ · docs/site/
└── .github/workflows/                              check.yml + deploy-cf-pages.yml
```

- **安装机制**：`install` 扫描本机已安装的 AI 工具目录，把 `skill-source/` 与配套资产逐份拷贝到各工具的 skill 目录；覆盖前把旧版备份到 `~/.itxinfei-pm-skill-backup/<旧版本>/`，安装后用 `status` 核对每个位置的版本。
- **运行机制**：AI 工具加载 `system-prompt.md` 后按触发词与分诊规则工作；CLI 负责取模板 / 样例、查文档、跑回归、导出 HTML 报告与机器清单，不依赖常驻服务。
- **演示部署**：`docs/site/` 与 `docs/demo/` 为纯静态站，由 `deploy-cf-pages.yml` 部署到 Cloudflare Pages；本项目不提供 GitHub Pages 站点。

## 技术栈

| 类别 | 选型 / 说明 |
| --- | --- |
| 运行时 | Node.js（`.nvmrc` 锁定 **24.16.0**）、npm；CLI 入口 `bin/index.js` |
| 分发形态 | npm 全局包 / `npx` 单次运行 / zip 发行包 / 一键脚本 / 粘贴系统提示词 |
| 内容资产 | Markdown（提示词、模板、样例、文档）、JSON（manifest）、内联样式 HTML（报告模板） |
| 适配目标 | 13 种 AI 工具：国产 4 + 国外 8 + 通用 `.agents/skills`（详见「快速启动」） |
| 质量保障 | 27 条行为回归用例（`npm test` / `itxinfei-pm-skill eval`）、`scripts/check.js` |
| 演示与部署 | Cloudflare Pages（官网 + 静态演示）、GitHub Actions（check.yml / deploy-cf-pages.yml） |
| 许可 | Apache-2.0（见 [LICENSE](LICENSE)） |

> 说明：本仓不是 Java / 前端应用，没有 Maven / Vite 构建；`npm run check` 与 `npm test` 主要做包结构与回归检查，具体以 `package.json` scripts 为准。

## 快速启动

### 1. 安装（任选一种）

```bash
# 方式一：全局安装并初始化（推荐）
npm install -g itxinfei-pm-skill
itxinfei-pm-skill install

# 方式二：不全局安装，用 npx 跑一次
npx itxinfei-pm-skill install
```

其他安装方式：

| 方式 | 命令 / 操作 |
| --- | --- |
| Windows PowerShell | `irm https://gitee.com/itxinfei/itxinfei-pm-skill/raw/master/install.ps1 | iex` |
| macOS / Linux | `curl -fsSL https://gitee.com/itxinfei/itxinfei-pm-skill/raw/master/install.sh | bash` |
| 发行包 | 下载 [最新 zip](https://github.com/itxinfei/itxinfei-pm-skill/releases/latest)，解压后 `node bin/index.js install` |
| 什么都不装 | 把 [skill-source/system-prompt.md](skill-source/system-prompt.md) 粘进任意 AI 的系统提示词 |

脚本会自动扫描本机已安装的工具，有几个装几个：

- **国产**：WorkBuddy · TraeCode CN · Trae · 豆包；
- **国外**：Claude Code · Codex · Gemini CLI · Cursor · Windsurf · Kiro · OpenCode · Continue；
- **通用**：Cline · Roo Code 等 `.agents/skills` 目录。

### 2. 确认安装版本

```bash
itxinfei-pm-skill status
```

每个位置都显示 `1.2.7 最新` 才算装对；若显示 `1.0.1 → 1.2.7 要更新`，说明仍是旧 prompt（旧版不会自动更新），再跑一次 `install`。覆盖前旧版会备份到 `~/.itxinfei-pm-skill-backup/1.0.1/`。

### 3. 常用命令

| 命令 | 作用 |
| --- | --- |
| `itxinfei-pm-skill status` | 查看每个 AI 工具中安装的版本 |
| `itxinfei-pm-skill install` | 安装到本机检测到的所有 AI 工具（覆盖前备份） |
| `itxinfei-pm-skill template prd` | 取模板（15 个） |
| `itxinfei-pm-skill example grade` | 看样例（15 份，含「为什么算合格」） |
| `itxinfei-pm-skill doc prompt` | 查文档（能力 / 提示词 / 工作流 / FAQ / 工具 / 盘点 / 交付 / 链路 / 打分） |
| `itxinfei-pm-skill flow "一句话需求"` | 一次产出需求体检卡、PRD 骨架、飞书导入稿 |
| `itxinfei-pm-skill deliver feishu 你的.md` | 转成飞书可导入稿，挑出会变形的表格 / 跳级标题 / 三层列表 |
| `itxinfei-pm-skill score all 输出目录` | 27 条用例打分，同一批输出跑两次分数一致 |
| `itxinfei-pm-skill asset report` | 导出 HTML 报告（report / review / grade） |
| `itxinfei-pm-skill eval` | 查看 27 条行为回归用例（带 id 看单条） |
| `itxinfei-pm-skill manifest` | 导出机器可读清单 |
| `itxinfei-pm-skill info` | 查看版本与已装工具 |

平时也可以直接说人话，例如「这份 PRD 打个分，能不能进评审」「用 RICE 排一下这几个需求，再用 MoSCoW 砍 MVP」。

### 4. 在线演示

访问 [Cloudflare 官网](https://itxinfei-pm-skill.pages.dev/) 或 [在线演示](https://itxinfei-pm-skill.pages.dev/demo/)，输入访问码 `itxinfei` 查看静态页面；CLI 真实输出以本机安装后运行为准。

## 文档与资源

- [项目官网（Cloudflare Pages）](https://itxinfei-pm-skill.pages.dev/) · [在线演示](https://itxinfei-pm-skill.pages.dev/demo/)
- [docs/capability.md](docs/capability.md)：76 个模块能力清单；[docs/prompt-reference.md](docs/prompt-reference.md)：92 条提示词库。
- [docs/workflow-guide.md](docs/workflow-guide.md)：工作流；[docs/tools.md](docs/tools.md)：工具速查；[docs/faq.md](docs/faq.md)：常见问题。
- [docs/awesome-pm-skills.md](docs/awesome-pm-skills.md)：同类 PM Skill 盘点；[docs/growth-path.md](docs/growth-path.md)：成长路线；[docs/score.md](docs/score.md)：打分标准；[docs/flow.md](docs/flow.md)、[docs/deliver.md](docs/deliver.md)。
- [docs/screenshots/](docs/screenshots/)：4 张 CLI 实测截图；[docs/paid/商业交付说明-pm-skill.md](docs/paid/商业交付说明-pm-skill.md) · [Word 版](docs/paid/商业交付说明-pm-skill.docx)。
- [README.en.md](README.en.md)：English README；[CHANGELOG.md](CHANGELOG.md)：版本变更。
- 工程规范：[CONTRIBUTING.md](CONTRIBUTING.md)、[AGENTS.md](AGENTS.md)、[CLAUDE.md](CLAUDE.md)、[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)、[SECURITY.md](SECURITY.md)。
- 仓库：[Gitee](https://gitee.com/itxinfei/itxinfei-pm-skill) · [GitHub](https://github.com/itxinfei/itxinfei-pm-skill) · [npm](https://www.npmjs.com/package/itxinfei-pm-skill) · [Releases](https://github.com/itxinfei/itxinfei-pm-skill/releases)。

## 边界与限制

- **不给数字结论**：市场规模、转化率、定价涨幅等需要用户自行计算，Skill 提供算法与拆解方式，不凭空给数。
- **不替你做决策**：它给依据、风险清单与可选方案，最终拍板由人完成；涉及钱、法务、安全的内容必须人工复核。
- **不保证输出正确**：AI 可能基于错误前提给出看似合理的答案；产出的 PRD、评审、数据结论与 HTML 报告须经人工核对后再用于评审或上线。
- **不懂你的公司上下文**：组织政治、历史包袱、内部系统与真实数据它并不知道，方案落不了地时应先排查这些因素。
- **不写生产代码**：可画原型、给接口约定与伪代码，但不替代工程实现与测试。
- **覆盖范围有限**：不覆盖定价落地执行、投放策略、算法选型、特定行业合规与 B 端复杂销售链路；这些场景需专业团队介入。
- **安装与更新机制**：旧版 prompt 不会自动更新，需重新执行 `install`；安装脚本会扫描本机工具，企业环境请先审阅脚本与 `package.json` 后再执行。
- **演示站为静态 mock**：`docs/demo/` 仅展示页面形态，不执行 CLI、不连接 AI 服务。
- **无 SLA 承诺**：项目按 Apache-2.0 协议「原样」提供，不附带可用性、准确性或适配保证；第三方 AI 工具的兼容性以其官方版本为准。

## 开源版与商业交付

- 本仓以 **Apache-2.0** 协议开源（见 [LICENSE](LICENSE)），可自由使用、修改与商用。
- 若需要在开源版基础上提供**企业内部分发、定制模块 / 模板、团队培训、AI 工具接入或私有化交付**，可参考商业交付说明：
  - [在线查看说明](docs/paid/商业交付说明-pm-skill.md)　·　[下载 Word 版](docs/paid/商业交付说明-pm-skill.docx)
  - 咨询与报价：[itxinfei@gmail.com](mailto:itxinfei@gmail.com)

## 授权与联系

- 开源协议：[Apache-2.0](LICENSE)。
- 作者：心飞为你飞（itxinfei）。
- 邮箱：[itxinfei@gmail.com](mailto:itxinfei@gmail.com)
- QQ：747011882 · QQ 群：[661543188](https://qm.qq.com/cgi-bin/qm/qr?k=gNgch-wCkfUu-QbI7DZSudrax2BN7vY0)
- Gitee：[gitee.com/itxinfei](https://gitee.com/itxinfei) · GitHub：[github.com/itxinfei](https://github.com/itxinfei)
- 微信公众号「心飞为你飞」：

<p align="center"><img src="docs/心飞为你飞.jpg" alt="心飞为你飞公众号" width="160"/></p>

## 常见问题（FAQ）

**1. 安装后怎么确认是最新版？**
运行 `itxinfei-pm-skill status`，每个 AI 工具位置都显示 `1.2.7 最新` 即安装成功；若显示 `1.0.1 → 1.2.7 要更新`，重新执行 `itxinfei-pm-skill install`（旧版不会自动更新）。

**2. 全局安装和 npx 有什么区别？**
`npm install -g` 后可直接使用 `itxinfei-pm-skill` 命令；`npx itxinfei-pm-skill install` 适合不全局安装、临时运行一次的场景，二者安装的 skill 内容一致。

**3. 支持哪些 AI 工具？**
国产 WorkBuddy、TraeCode CN、Trae、豆包；国外 Claude Code、Codex、Gemini CLI、Cursor、Windsurf、Kiro、OpenCode、Continue；以及通用 `.agents/skills` 目录（Cline、Roo Code 等）。脚本只安装检测到的工具，有几个装几个。

**4. 不想安装到 AI 工具里，可以怎么用？**
把 [skill-source/system-prompt.md](skill-source/system-prompt.md) 的内容粘贴到任意 AI 的系统提示词中即可使用核心能力；模板、样例与 HTML 报告仍可从仓库或 npm 包中获取。

**5. 安装前的旧版本会被覆盖丢失吗？**
覆盖前旧版会备份到 `~/.itxinfei-pm-skill-backup/<旧版本号>/`，需要回退时可从该目录恢复；建议安装前确认当前版本与备份目录。

**6. 输出不准或不符合公司实际怎么办？**
Skill 提供方法、模板与评审框架，不掌握公司内部上下文与真实数据；请补充材料、人工复核结论，涉及钱、法务、安全的内容务必由专业人员确认。

**7. 和其他热门 PM Skill 有什么差异？**
盘点见 [docs/awesome-pm-skills.md](docs/awesome-pm-skills.md)。本项目强在「装一次全工具可用」「对着已有材料给判断与打分」「中文原生 + HTML 报告 + 回归用例」；模块数与样例数未必超过做了两年的头部项目，选型时可对照实际场景。

**8. 如何参与贡献或验证改动？**
提交前阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [AGENTS.md](AGENTS.md)；修改 skill 内容后运行 `npm test`（27 条回归用例）与 `npm run check`，确保不破坏既有行为。

## 参与贡献

欢迎提交 Issue 与 Pull Request。提交前请阅读：

- [CONTRIBUTING.md](CONTRIBUTING.md)：贡献流程与提交规范；
- [AGENTS.md](AGENTS.md)：仓库结构与协作约定；
- [CLAUDE.md](CLAUDE.md)：AI 协作约定；
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)：行为准则；
- [SECURITY.md](SECURITY.md)：安全问题披露；
- [README.en.md](README.en.md)：English README。

所有仓库主分支统一为 `master`；提交邮箱使用 `itxinfei@gmail.com`。修改提示词、模板或 CLI 后请运行 `npm test`（27 条回归用例）与 `npm run check`，并避免提交 `node_modules/`、`dist/`、打包 zip 等构建产物；涉及安装脚本与命令行为的改动请在 Windows / macOS 分别说明验证情况。