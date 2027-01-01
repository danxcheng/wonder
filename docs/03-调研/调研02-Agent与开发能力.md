# 调研 02：Agent 接入与 AI 开发能力

> 对应待研究事项：外部 Agent 接入及统一能力接口、Minecraft 开发知识库及 Agent Skill、游戏内 Agent / 记忆 / 技能 / 多 Agent。

## 一、结论

1. **外部 Agent 优先接 MCP 是合理选择。** MCP 已是开源通用协议（工具/资源/提示/采样，stdio 和 streamable HTTP，有授权机制），MCPFabric 已经演示了完整形态：mod 内置本地 HTTP 桥 + Bearer 鉴权 + MCP server 暴露工具；不需要把系统绑死在某家模型或某一种 Agent 框架。
2. **「统一能力接口」应该是传输无关的能力层，不是一堆散命令。** 至少拆清世界读取、玩家操作、内容创作、运行时操作、UI 交互、开发/诊断几类；外部 Agent 和游戏内 Agent 共用同一套能力语义，只是连接方式不同（MCP/本地桥 vs 进程内调用）。
3. **MCPFabric 是最值得研究的现成参照**（但它是控制现有游戏，不是内容创作平台）：
   - 读世界/实体/背包/状态、区域渲染/截图、预览建造/应用/撤销、玩家按键控制、导航、事件流、持久记忆/目标/后台任务、每世界脚本与技能库、只读/开发/受监督分层；
   - 安全：只监听 127.0.0.1、Bearer token、能力分组开关、主线程执行、可选只读 token、审批。
4. **Mineflayer/Mindcraft 代表另一条路：协议级外部 bot。** 优点是不需要客户端/渲染、一个账号就是一个玩家；缺点是看不到客户端画面、要独立账号、客户端体验/界面控制弱。
5. **Voyager 证明「技能库」方向对**：自动课程 + 可执行代码技能库 + 环境反馈/执行错误/自验证的迭代提示。MCPFabric 也已经把「脚本跑通后保存为 per-world skill」做进工具集。
6. **AI 开发能力要同时有知识库 + 工程工具 + 测试环境，不能只写提示词。** Fabric 官方有 Loom、genSources、Fabric Loader JUnit、GameTest（含客户端 GameTest 自动截图/等待网络包）可复用；本地 jar/反编译/映射/日志/崩溃报告也是工具输入。
7. **风险重点**：游戏内聊天/告示牌/书等文本都是 prompt injection 入口；AI 生成代码默认不可信（Mindcraft 默认关闭代码执行并明确警告）；高影响操作必须授权/审计/可撤销，能力要按 Agent/玩家/范围/TTL/次数绑定。

## 二、外部 Agent 生态事实

### 1. MCP（Model Context Protocol）
- 官方文档：开放协议，用于把 LLM/Agent 与外部工具、数据源连接；有 Servers/Clients、Tools/Resources/Prompts、stdio 与 HTTP 传输、授权（Authorization）等规范。
- 最新版本页面显示 2026-07-28；规范稳定版也有 2025-06-18。
- 对项目的意义：外部 Agent（Claude Desktop/Code、其他 MCP host）可以统一发现/调用平台工具，不用为每个 Agent 框架写一套适配。

### 2. MCPFabric（`denfry/mcpfabric`）
- 形态：Fabric/NeoForge mod 内嵌本地 HTTP bridge（127.0.0.1，POST /rpc JSON-RPC + GET /events SSE，Bearer token）+ Node/TypeScript MCP server；支持 Minecraft 1.21.1–1.21.11 与 26.1–26.4.1；所有游戏访问走主线程执行（`server.execute` / `Minecraft.execute`）。
- 读取/操作：世界/区域/高度图/射线；区域作业可预览/应用/撤销；实体/玩家/背包/装备/状态；客户端按键映射控制移动/视角/交互（走原版输入管线）；截图/场景描述/导航 A*；事件流（伤害、死亡、聊天、生成、进出）。
- 工程/开发工具（默认关闭）：`list_mods`、`list_registry`、`read_log`、`read_crash_report`、`tick_control`（冻结/步进/变速）、`watch_blocks`、`inspect_mob_brain`。
- Agent runtime：每世界持久记忆、目标、地图、后台任务（采集/合成/探索/建造）、WorldEdit `.schem` 导入导出；每世界脚本与技能：`run_script`、`save_skill`、`list_skills`、`run_skill`、`delete_skill`。
- 安全：默认 loopback + token；`enableUiControl` 默认关（UI 控制能碰设置等危险操作）；`enableDevTools` 默认关；有只读 token、审批、监督模式（supervised）与 allowlist roots；开启代码/脚本有风险警告。
- 限制：它是「操作现有 MC」的 Agent 工具，不提供内容类型/引擎扩展；技能是 JS 脚本沙箱里的工具流程，不是平台级内容创作。

### 3. Mineflayer（PrismarineJS）
- Node.js 的高层 Minecraft bot API，基于 `minecraft-protocol` 解析/序列化协议包，模块化（pathfinder、collectblock 等）。
- 能力：看到/操作 bot 玩家、世界状态、实体、背包、移动/挖掘/放置/战斗、合成、寻路；examples 丰富。
- 边界：bot 是独立账号（协议玩家），看不到客户端渲染画面/屏幕 UI；需要额外账号和服务器允许；控制的是原版玩家动作，不是客户端模组/引擎能力。
- 适合做「外部 Agent 控制一个玩家角色、生存/探索/建造」的参考，不适合替代客户端 UI/创作工具。

### 4. Voyager（MineDojo）
- 论文/代码：自动课程（automatic curriculum）+ 不断增长的**可执行代码技能库** + 迭代提示（环境反馈、执行错误、自验证）。
- 关键启发：
  - 技能是可执行、可组合、可复用的代码，不是纯文本记忆；
  - 执行反馈/错误/自验证闭环让技能迭代改进；
  - 技能库可迁移到新世界解决新任务。
- 对平台的映射：游戏技能（采矿/建造/战斗/探索）、创作技能（建模/贴图/动画/内容制作）、工程技能（查 API/编译/测试/检查资源/发布）都可以做成带版本/依赖/测试结果的 Skill。

### 5. Mindcraft（mineflayer-bots/mindcraft）
- Mineflayer + LLM 的 MC agent 框架；支持多 Provider（OpenAI/Gemini/Anthropic/xAI/DeepSeek/Ollama/Qwen/OpenRouter 等）；有 profile、memory、多 bot、任务/模式等。
- README 明确警告：不要连公共服务器开代码执行；它会让 LLM 写/执行本机代码，有沙箱但仍可能被注入攻击，默认关闭 `allow_insecure_coding`。
- 启示：多模型/多 Agent 协作、记忆、角色/提示词配置都可参考；代码执行风险必须有硬隔离。

### 6. Carpet Scarpet / Figura
- Scarpet：游戏内脚本语言，`.sc` 放存档 `scripts/`，`/script load` 加载，写工具/行为；适合游戏内 Agent 轻量行为脚本/技能参考。
- Figura：客户端 avatar 模型 + Lua 脚本 + 权限 + 模型同步；适合游戏内 Agent 表现/角色外观/自定义模型参考。
- 两者都证明游戏内运行用户/Agent 脚本有先例，但也提醒要设计权限与资源边界。

## 三、统一能力接口建议（概念草案，待技术设计）

建议先按「能力域」划分，不急着定函数名/协议：

| 能力域 | 内容 | 备注 |
|---|---|---|
| World | 世界/方块/实体/维度/时间/天气/事件/区域扫描 | 结构化读取 + 变更事件；不要只靠截图 |
| Player | 自身状态/背包/装备/移动/视角/交互/战斗 | 客户端玩家操作走原版输入管线（MCPFabric 的 KeyMapping 做法） |
| Creation | 内容定义/校验/预览/发布/编辑/资源管理 | 对应新动态加载/创作系统 |
| Runtime | 加载/卸载/资源同步/动画/特效/状态 | 版本、回滚、预算、审计 |
| UI | 对话/任务状态/预览窗口/创作空间 | 默认复用原版聊天/控件，不造怪面板 |
| Dev/Diag | 日志、崩溃报告、注册表查询、tick 控制、区域监视、mob brain | 仅开发模式/高权限；参考 MCPFabric devtools |

传输/架构建议：
- 服务端权威 + 主线程执行；长时间任务异步 job + 事件/状态轮询；
- 外部 Agent：MCP server 接到模组本地桥（127.0.0.1 + token）；工具可按 toolset 分组（减少上下文占用，MCPFabric 文档提到 20 个工具约 4k tokens vs 90 个约 16k tokens）；
- 游戏内 Agent：同一套能力接口的进程内调用；
- 每个 Agent/玩家/会话发 Capability Token：动作集合、目标范围、TTL、最大次数、可撤销；所有写操作入有界队列，限流、二次校验、审计（沿用旧版 0.13 的设计原则）；
- 记忆/目标/任务/技能按世界或玩家隔离持久化；技能要有版本/依赖/测试记录/适用 MC 版本；
- 防 prompt injection：来自游戏聊天、告示牌、书、物品名的文本都视为不可信输入，只当数据不当指令；高风险动作询问玩家/要求确认。

## 四、AI 的 Minecraft 开发能力

### 1. 知识来源
- Fabric 官方文档（含 26.3 版本页）：项目结构、Loom、Fabric API、Mixin/Class Tweaker、动态注册表、网络、渲染/GUI、数据生成、测试。
- 本机 26.3 jar + Fabric API jar + 映射/反编译源码：`javap`/反编译可查真实类签名（本项目旧版很多结论就是本地核实出来的）。
- 版本矩阵：Minecraft 版本、Fabric Loader、Fabric API、Java 版本、模组冲突；知识条目必须带适用版本，不能把旧版 API 当通用知识。
- 社区/项目文档：Blockbench/GeckoLib/WorldEdit/MCPFabric 等工具接口。

### 2. 工具链（参考 Fabric 官方能力）
- 项目构建/源码：Fabric Loom（`genSources`、runClient/runServer、data generation、production run tasks）。
- 测试：
  - Fabric Loader JUnit 做单元测试（可初始化 Bootstrap 后测 Codec/物品栈；可审计 Mixin apply）；
  - 服务端 GameTest（`GameTestHelper`）测方块/实体/交互；
  - Fabric 客户端 GameTest：自动起客户端+世界、等待网络包、截图（官方文档给了示例和 CI 配置）；
  - 还需要旧版那种真实图形客户端 VM（Xvfb+llvmpipe 或真实 GPU）做视觉/输入/IME/双客户端验收。
- 诊断：日志/崩溃报告读取、注册表查询、tick 控制、block 变化监视、mob brain 检查（MCPFabric devtools 已验证这些对 Agent 有用）。
- 校验：资源/模型/贴图/动画格式校验、schema 校验、预算/性能预估；错误诊断结构化（code/path/message/source）。
- Skill 与工具的分工：
  - Skill：可复用的做法/知识/流程（例如「怎么加一个带自定义方块实体的方块」「怎么给实体做 GeckoLib 动画」「怎么跑双客户端测试」），可带示例/检查表/脚本；
  - 工具：可执行的编译、测试、校验、加载、截图、日志分析等；
  - 两者都要版本化、可测试、可被 Agent 检索和组合。

### 3. 已有参照
- Voyager：可执行技能库 + 环境反馈/自验证；MCPFabric：per-world skill 保存/运行（`save_skill`/`run_skill`）。
- Fabric 官方文档本身已经有完整的「自动测试」指南和 GameTest/ClientGameTest 示例，可直接作为工具链底座。
- 旧版项目 0.12/0.13 的教训：不要把「能编译/单客户端截图」当功能验收；真多人/多客户端/异常路径必须测（可作为新平台的验收原则）。

## 五、待验证/待讨论

- [待核] MCP 最新规范具体授权/工具 schema 细节，以及 MCPFabric 是否适合直接作为底座还是只作参考（它是 GPL? 需要看许可证/代码复用；仅产品参考则无妨）。
- [待核] 游戏内 Agent 的运行方式：进程内调用 LLM API vs 外部桥代理；离线/断网/单人模式怎么做；密钥存哪。
- [待核] 多 Agent 协作的协议：先单主 Agent 调度工具/子 Agent，还是直接支持多 Agent 角色/权限隔离。
- [待核] 技能库的持久化格式/版本/依赖/签名/分享；是否复用 MCP 的 prompts/resources 或自定义 Skill 包。
- [待核] Prompt injection 防护：输入隔离、权限降级、需要玩家确认的动作清单、日志审计。

## 六、参考链接

- MCP 文档：`https://modelcontextprotocol.io/docs/getting-started/intro`；规范：`https://modelcontextprotocol.io/specification/2025-06-18`
- MCPFabric：`https://github.com/denfry/mcpfabric`（README 有工具清单/架构/配置/安全说明）
- Mineflayer：`https://github.com/PrismarineJS/mineflayer`；文档：`https://mineflayer.prismarine.js.org/`
- Voyager：`https://github.com/MineDojo/Voyager`；论文：`https://arxiv.org/abs/2305.16291`
- Mindcraft：`https://github.com/mindcraft-bots/mindcraft`
- Carpet Scarpet：`https://github.com/gnembon/fabric-carpet/wiki/Scarpet`
- Figura：`https://github.com/FiguraMC/Figura`
- Fabric 文档：Automated Testing `https://docs.fabricmc.net/develop/automatic-testing`；Loader `https://docs.fabricmc.net/develop/loader/`；Loom/Getting started 见 `https://docs.fabricmc.net/develop/`
