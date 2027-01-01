# Wonder Engine Provider 与系统接口草案

> 配套《Wonder 总体技术架构与能力规范 v0.2》第 6 节。
> 目的：建立引擎能力抽象与可替换 Provider 体系；**接口必须对应真实系统职责，Provider 必须可替换且替换后有测试证明**，不能把耦合藏在抽象层后面。
> 本文中接口名为设计提案（伪代码/语言无关示意），最终语言/IDL/模块格式待技术设计；事实依据见各节。

## 0. 总原则

1. **内容/Runtime 只依赖抽象能力接口（无 MC 类）**；PBR 宿主具体类型（`BlockState`/`Entity`/`ItemStack`/`Level` 等）只出现在 Bridge/Provider 适配实现内部。
2. **一个能力槽位在给定环境/对象作用域由选定的 Provider 提供实现**；Provider 可替换、可降级、可声明支持子集。替换必须经能力协商；不能静默用不完整实现冒充完整能力。
3. **每个 Provider 明确「不负责什么」**，避免变成万能垃圾场（例如 Render 不做游戏状态/持久化；Input 不改世界；Particle 不做权威伤害）。
4. **Provider 的生命周期/线程模型/数据所有权/错误模型/预算**必须可查询；不能在任意线程调用渲染/世界写。
5. **契约测试（Conformance）+ 替换测试**是接口成立的前提：同一组内容/语义用例在 Provider A（MC 原生适配）与 Provider B（扩展/独立实现，至少一个能力项）上通过相同规范断言（表现可不同，语义一致）。无测试的抽象不算完成。
6. Provider 接口/能力声明必须版本化；破坏性变更升 major + 迁移/兼容层。

---

## 1. 通用 Provider SPI

### 1.1 能力声明与版本

```text
CapabilityDeclaration {
  capabilityId: "render" | "model" | "animation" | "physics" | "audio" |
                "input" | "particle" | "scene" | "ui" | ...,
  providerId, providerVersion,
  apiVersion: semver,                  // 接口版本
  features: { featureName: version },  // 可选子能力（如 skeleton_animation@2）
  limits: { ... },                     // 预算/限制（对象数、显存、线程等）
  environment: { side: client|server|both, authorityScopes: [...] },
  reloadMode: none|resource_reload|restart_required
}
```

- 运行时按 `capabilityId + apiVersion + features` 协商；Pack 的 required capabilities 与此匹配。
- 一个能力可有多个 provider 候选（如 `mc_native` / `wonder_ext` / `independent`），按环境配置/优先级/策略选择；选择结果进入环境描述符/协商结果，不写进内容定义。

### 1.2 通用生命周期

```text
interface EngineProvider {
  declare(): CapabilityDeclaration
  init(ctx: ProviderContext): Result
  loadContent?(contentView, scope): Result       // 如模型/动画/材质资源准备
  start?(scope): Result
  tick?(clock, budget): Result                   // 如需要模拟的 Provider
  reload?(changes): Result                        // 资源热重载/配置变更
  stop?(): void
  dispose?(): void
  health(): ProviderHealth
}
```

- `ProviderContext` 提供：日志、时钟/调度、事件总线（只读发布）、能力协商结果、资源访问接口、权限/沙箱句柄、价格/预算回调；**不直接暴露 MC 内部类**。
- 线程规则由 Provider 的 `declare()`/接口文档声明；渲染/UI/Input 默认客户端主线程；物理/世界写默认服务端权威线程；跨线程调用必须通过调度器。

### 1.3 错误/降级/替换

- 每个调用返回结构化 `Result<T>`（成功/部分成功/拒绝/错误码/诊断/预算消耗）；不得用异常吞掉权威拒绝。
- Provider 缺失/版本不匹配/能力不足 → 能力协商报告 `missing/unsupported`，内容包据此走 `convertible/needsRestart/incompatible` 或 Loss Report。
- Provider 替换条件：能力声明兼容、契约测试通过、资源/状态可迁移/重建、性能预算可接受、安全策略允许；替换过程需可回滚。
- 不保证「所有 Provider 可以任意混用」：Provider 组合需通过集成测试；环境描述符记录实际选中的 provider/version。

---

## 2. 九个能力 Provider

### 2.1 RenderProvider（渲染）
- **解决什么耦合**：隔离 MC 的 Blaze3D/RenderPearl/RenderPipeline/ShaderManager/后处理与 Wonder 的渲染描述与实际 GPU 管线；让内容/场景描述不依赖 MC 内部渲染类。
- **职责**：创建/管理渲染管线与 pass、渲染目标/帧图、提交场景/对象/粒子/UI 渲染、应用材质/参数/后处理、管理 GPU 资源/显存预算、渲染错误恢复/降级、性能统计。
- **不负责**：对象状态/模拟/权威判定；不保存世界数据；不解析内容语义（由 Content/Runtime 提供已解析视图）。
- **依赖**：SceneProvider（可见集合/变换）、Model/Animation/ParticleProvider（数据/姿态）、UIProvider（后期/叠加）、时钟/预算、GPU 设备抽象。
- **生命周期**：init（探测后端 OpenGL/Vulkan/其他）→ loadContent（shader/管线/资源）→ start/render frame → reload（资源/管线热重载）→ dispose。替换条件：支持所需管线/后处理特性、通过渲染契约/截图/跨后端测试、性能预算。
- **三种来源**：MC 原生适配（包装 vanilla/Blaze3D/现有资源管线）；Wonder 扩展实现（自定义扩展包管线/材质节点）；独立引擎实现（自研/其他图形后端，用于 C/其他宿主）。
- **约束**：26.3 已有 Blaze3D + RenderPearl 管线抽象（支持可选 Vulkan）；禁止直接 raw OpenGL 假设；具体 API 以 26.3 文档为准。

### 2.2 ModelProvider（模型）
- **解决什么耦合**：隔离模型格式/加载/转换（Blockbench `.bbmodel`、GeckoLib、自定义几何、烘焙/程序化模型）与 MC 的 item/block/entity model 系统；内容定义只引用模型 ID/资源/能力，不依赖具体格式类。
- **职责**：模型导入/导出/校验/转换/缓存/热重载；网格/骨骼/UV/材质槽/LOD/包围盒/碰撞代理数据；按需生成渲染/物理/场景查询视图。
- **不负责**：动画播放（AnimationProvider）；物理碰撞裁决（PhysicsProvider）；世界存储。
- **依赖**：资源/文件服务、RenderProvider（GPU 资源）、SceneProvider（实例变换）、PhysicsProvider（可选碰撞形状）。
- **生命周期**：加载 Pack→校验/转换/缓存→实例化/引用；资源重载；释放。替换条件：格式/精度/预算/转换工具覆盖、契约测试。
- **三种来源**：MC 原生模型适配；扩展格式/转换器（Blockbench/GeckoLib 等）；独立模型加载器/渲染后端。

### 2.3 AnimationProvider（动画）
- **解决什么耦合**：隔离 MC 硬编码实体动画/GeckoLib/自定义动画系统与 Wonder 对象的状态/行为；内容/行为只发动画请求/事件/参数，不直接操作具体模型类。
- **职责**：动画 clip/关键帧/骨骼/缓动/混合/状态机/程序化驱动/事件关键帧；时间/暂停/速度/插值；动画事件向 Runtime 事件总线回报（如脚步/攻击命中帧）；客户端表现与（如需要）服务端权威事件。
- **不负责**：世界模拟/物理/伤害裁决；模型数据解析（ModelProvider）；UI 动画（可归 UIProvider/表现层）。
- **依赖**：ModelProvider（骨骼/模型）、时钟/tick、RenderProvider（姿态提交）、场景/事件。
- **生命周期**：加载 clip/控制器→绑定实例→tick/采样→reload/stop/dispose。替换条件：所需特性（骨骼/混合/事件/确定性可重放）、性能、客户端/服务端支持。
- **三种来源**：MC 原生动画适配；Wonder/GeckoLib 类扩展动画引擎；独立动画系统。

### 2.4 PhysicsProvider（物理）
- **解决什么耦合**：隔离 MC 的方块碰撞/实体移动/AABB/射线检测与 Wonder 自己的物理模拟（刚体/布料/流体/自定义规则）；让 native/hybrid 对象不必等同于 MC Entity 也能有物理行为。
- **职责**：空间查询（射线/重叠/地形碰撞查询）、刚体/运动积分/碰撞检测与响应、约束/关节（若支持）、物理步进/子步、权威/预测标记、物理预算/确定性声明。
- **不负责**：生命/伤害/游戏规则结算（Runtime/权威仲裁）；渲染；世界存储本身；不直接修改 MC 世界（需通过 World 权威请求）。
- **依赖**：SceneProvider（空间索引/宽相位）、World/Bridge 查询地形/方块碰撞、时钟/预算、事件总线。
- **关键权威规则**：只有对象属性的权威方可以执行权威物理步进（hostBound 位置/碰撞默认归 MC；native 归 Wonder PhysicsProvider；hybrid 逐属性声明唯一权威，见权威矩阵）。客户端预测可按声明运行，但服务端可纠正。
- **生命周期**：init（选择后端/步进率/确定性）→ step(tick/substep) → 查询→ reload 配置→ dispose。替换条件：碰撞/形状支持、确定性/精度、性能/并行、权威同步测试。
- **三种来源**：MC 原生碰撞/移动适配（查询/代理）；Wonder 扩展物理（如自定义刚体/布料）；独立物理引擎（Jolt/Bullet 等，仅作示例，需评估）。

### 2.5 AudioProvider（音频）
- **解决什么耦合**：隔离 MC SoundManager/资源包音频与 Wonder 的声音事件/空间音频/播放规则；内容只声明声音事件/资源 ID/空间参数。
- **职责**：加载/缓存/流式音频；播放音效/音乐/环境音/3D 空间衰减/优先级/并发/音量/静音/字幕；音频预算/热重载；向 Runtime 回报播放完成/失败。
- **不负责**：游戏状态/世界修改；渲染（可触发 UI 字幕）；不管理跨端权威逻辑。
- **依赖**：资源/文件服务、SceneProvider（位置/听者）、时钟/事件总线、平台音量设置。
- **生命周期**：init/加载/播放/停止/热重载/dispose。替换条件：格式/空间化/性能/后端能力测试。
- **三种来源**：MC 原生 sound 适配；扩展音频处理器；独立音频引擎。

### 2.6 InputProvider（输入）
- **解决什么耦合**：隔离平台输入（键盘/鼠标/手柄/触摸/IME）与 Wonder 的 Action/意图映射；内容/UI 只声明动作/键位/交互，不直接读具体平台事件类。
- **职责**：输入事件采集/原始设备/键位映射/冲突管理/IME 预编辑/焦点/UI 捕获/可重绑定/无障碍；把玩家操作转为 `ActionIntent` 提交 Runtime/权威方；不直接改世界（仍走权威）。
- **不负责**：世界/内容状态；权威裁决；渲染（可提供提示图标数据给 UI）；客户端本地表现可由表现层消费。
- **依赖**：平台输入/窗口/IME、UIProvider（焦点/捕获）、Runtime 的 Intent 接口。
- **生命周期**：启动/注册 profile/焦点切换/热更新按键映射/关闭。替换条件：输入覆盖/平台支持/IME/手柄/无障碍测试。
- **三种来源**：MC 原生 keymapping/EditBox 输入管线适配（参考 MCPFabric 用 KeyMapping 走原版输入的做法）；扩展输入映射；独立平台输入层。

### 2.7 ParticleProvider（粒子/视觉特效）
- **解决什么耦合**：隔离 MC 粒子系统/渲染与 Wonder 的程序化粒子/VFX 描述；行为只声明粒子事件/参数，不需要知道 MC 粒子类或渲染细节。
- **职责**：粒子发射器/生命周期/物理/碰撞/材质/渲染排序/实例化/预算/降级；客户端本地视觉为主；确定性/服务端触发事件按声明（服务端只发事件，不渲染）。
- **不负责**：权威世界状态/伤害；模型/动画；UI 文本。
- **依赖**：RenderProvider、SceneProvider、Model/材质资源、时钟/预算。
- **生命周期**：加载发射器定义→实例启动/更新/停止→热重载/清理。替换条件：性能/排序/视觉一致性/预算测试。
- **三种来源**：MC 原生 particle 适配；Wonder VFX 扩展；独立 GPU 粒子系统。

### 2.8 SceneProvider（场景）
- **解决什么耦合**：隔离场景层级/空间索引/可见性/摄像机/子领域场景组织与 MC 世界/区块/维度结构；使子领域场景不锁死在 MC 维度/Level。
- **职责**：场景节点/层级/变换、空间查询（射线/范围/可见集合）、摄像机/视锥、可见性/兴趣管理、场景切换/作用域、与 World Store 的空间映射。
- **不负责**：持久化本身（World Store）；渲染管线（RenderProvider）；物理裁决（PhysicsProvider）；不做权威状态裁决。
- **依赖**：World/Scene Store（持久化/流式）、Physics/Render/Model/Animation/Particle（空间数据）、环境描述符/作用域。
- **生命周期**：创建场景/加载区域/更新空间索引/可见集合/卸载/切换。替换条件：空间/规模/性能/多作用域测试。
- **三种来源**：MC 世界/区块/实体跟踪适配；Wonder 自有场景图/空间索引；独立 Runtime 场景实现。

### 2.9 UIProvider（界面/交互）
- **解决什么耦合**：隔离 MC Screen/ChatScreen/EditBox/Widget 与 Wonder 的声明式 UI/聊天/创作空间界面；默认遵循原版视觉/交互，不造割裂面板。
- **职责**：屏幕/面板/聊天/AI 对话/创作工具 UI 的声明式描述渲染/控件映射/布局/主题/本地化/IME/焦点/无障碍/narration/键鼠手柄/UI 事件回传；优先复用/继承原版 ChatScreen/EditBox/ChatComponent（26.3 原生支持历史/草稿/补全/IME preedit/Screen narration）；遵守原版聊天设置/选项。
- **不负责**：世界状态/权威模拟；内容逻辑（发 Intent/事件给 Runtime）；不另起与服务器权威冲突的 UI 状态。
- **依赖**：InputProvider（输入/IME）、RenderProvider（GUI 绘制/九宫格/字体）、客户端本地化/资源、Runtime 状态/事件（只读）。
- **生命周期**：打开/初始化/每帧渲染状态/焦点/关闭/热重载主题资源。替换条件：原版风格/IME/无障碍/缩放/多分辨率/主题测试。
- **三种来源**：MC 原版 UI 适配（默认）；Wonder 扩展 UI 主题/工具；独立 UI 实现（C/独立宿主）。

---

## 3. 接口示例（语言无关伪代码，非最终 API）

### 3.1 能力协商
```text
// 环境启动
decls = providers.map(p => p.declare())
negotiated = negotiate(requiredByContent, decls, serverPolicy)
// 结果: { capabilityId: { providerId, apiVersion, features } | missing | unsupported }

// Pack 加载时
for cap in pack.manifest.capabilities.required:
   if !negotiated.has(cap) -> compatibility report / Loss Report / reject
```

### 3.2 渲染一帧（客户端）
```text
frame = clock.frame
sceneView = SceneProvider.visibleSet(scope, camera, interestArea)
renderJobs = []
for obj in sceneView:
   pose = AnimationProvider.sample(obj, frame, clock.state)
   model = ModelProvider.get(obj.modelId)
   material = resolveMaterial(obj)
   renderJobs += {obj, pose, model, material, layer}
RenderProvider.renderFrame(renderJobs, uiOverlay = UIProvider.collectOverlay(), budget = gpuBudget)
```

### 3.3 攻击意图（服务端权威）
```text
// Wonder Runtime 权威侧
req = AttackIntent(targetId=playerUUID, damageSpec=..., sourceObjId=..., requestId=...)
res = MinecraftInteractionAdapter.submitAttack(req)   // 转发到 MC 权威
match res:
  accepted -> runtime.applyAttackResult(res)          // 更新 Wonder 状态/冷却
  rejected -> runtime.notifyRejected(res.reason)
// MC 权威侧负责按原版规则结算并返回最终结果；禁止两边各扣血
```

### 3.4 物理步进（native 对象）
```text
// Authority side only
for obj in PhysicsProvider.authoritativeObjects(scope):
   PhysicsProvider.step(obj, dt, worldQuery = WorldAdapter.queryBlockPhysics)
   SceneProvider.updateTransform(obj)
   syncState.add(obj.dirtyState())
```
- hostBound 对象由 MC 权威移动/碰撞；Wonder 通过 EntityAdapter 读取并同步表现/差异状态。

### 3.5 Provider 替换（启动/配置）
```text
// 环境配置选择 provider
providers.set("render", "wonder_ext_render_v2")
providers.set("physics", "mc_native")
// 启动阶段：
decls = providers.collectDeclarations()
conformance = conformanceSuite.run(providers, capabilitySet)
if !conformance.pass -> fail/fallback/report
```
- 替换后跑同一组内容/契约测试；失败回退旧 provider 或拒绝启动（按策略）。

---

## 4. 耦合点与替代方案/成本

| 耦合点 | 抽象接口 | 初期借用 MC 的成本 | 独立/扩展实现的成本与风险 |
|---|---|---|---|
| 世界渲染/后处理 | RenderProvider | 低（适配现有管线，受 MC 版本/渲染 mod 影响） | 高（自研图形管线/跨 OpenGL/Vulkan/兼容性） |
| 模型/动画 | Model/AnimationProvider | 低（MC 模型/GeckoLib 类适配，受格式/骨骼支持限制） | 中高（需骨骼/混合/编辑器/资源管线） |
| 物理/碰撞 | PhysicsProvider | 低中（MC AABB/方块碰撞查询，物理简单/无刚体） | 高（刚体/布料/流体/性能/确定性） |
| 音频/粒子/输入/UI | Audio/Particle/Input/UIProvider | 低中（原版能力可覆盖大量需求） | 中高（独立后端另造轮子；UI 默认原版优先） |
| 场景/子领域 | SceneProvider | 中（MC 世界/维度/区块结构限制多） | 高（独立场景/流式/多作用域，但更自由） |

- 建议：初期 9 项都有抽象接口 + MC 原生实现（可用/够用部分），优先验证「替换至少一项 Provider」；不要把 9 项全部重写一遍。
- 不能为了抽象而抽象：每个 Provider 必须有最小职责、实现、契约测试与替换验收；无替换测试的接口视为未完成。

---

## 5. 契约/替换测试要求

每个 Provider 至少：
1. **声明/协商测试**：能力/版本/特性缺失/不兼容行为。
2. **生命周期测试**：init→start→tick/render→reload→stop/dispose；失败/恢复/资源回收。
3. **语义契约测试**：对同一组内容/场景输入，输出符合规范（表现允许不同，语义/状态一致；如物理碰撞结果/动画事件触发/UI 控件可访问性）。
4. **替换测试**：至少在一个 Spike 中用第二实现替换第一个（例如 Render 或 Animation），旧内容/测试继续通过或明确 Loss Report；失败能回退。
5. **预算/性能测试**：对象/粒子/显存/CPU/内存/延迟在环境预算内；超限拒绝/降级。
6. **安全测试**：不可信 Provider/内容无法越权/崩溃不拖垮宿主（按信任模型）。

---

## 6. 待验证与开放问题

- [待核] 26.3 具体 API 能否支撑 Provider 抽象边界：RenderPipeline/Blaze3D、GUI、粒子、音频、物理查询（MC 无独立物理引擎，需设计碰撞查询适配）；需 V2/V6 Spike 验证。
- [待核] UIProvider 在原版 UI 上扩展/挂接（ChatScreen/EditBox/IME/无障碍/九宫格资源）与自定义主题的兼容；不得重画一个割裂面板。
- [待核] 模型/动画源格式与运行时格式（Blockbench/GeckoLib/自定义）转换与热重载；是否需要烘焙管线。
- [待核] 跨端动画/物理/粒子的确定性与同步：哪些由服务端权威、哪些客户端表现/预测；事件关键帧（命中帧）同步机制。
- [待核] Provider 替换的模块加载/隔离机制（Loader/ClassLoader/WASM/进程）与版本协商协议（IDL/二进制/JSON schema）。
- [待核] 预算/性能基准与降级策略（超预算时拒绝/简化/排队，不得崩客户端/拖垮服务端）。
- [待核] 是否/何时独立实现某 Provider（C 路线），避免为了抽象而重写已有能力。
