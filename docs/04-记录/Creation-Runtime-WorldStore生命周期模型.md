# Wonder Creation—Runtime—WorldStore 生命周期模型（铁棘兽验证版）

> 依据 GPT 对话 6b3719a7 最新评审/方案（消息 31–34）：
> - 修正上一版：Creation ≠ Repository；世界版本要区分创作历史/运行快照/运行事件；Fork 复用不可变内容+COW/只记差异；多语言先定能力契约再选执行后端；简易模式不是低权限模式。
> - 任务：**针对「Creation—Runtime—WorldStore 生命周期模型」做设计，不写大规模代码、不扩展模块清单；拿铁棘兽作为唯一验证对象，把每个数据的归属、版本引用、状态迁移和失败恢复画清楚，再开始 Slice 实现。**
> - 本报告是概念/生命周期模型设计（v0.3 输入），不是功能实现；ADR-019~023 仍保持 Proposed，需实验验证。

---

## 一、总原则与三系统边界

### 1.1 一句话

- **Creation**：管理「创造出来的东西是什么、来自哪里、哪个不可变版本」——类型定义、行为模块、模型/动画/资源、Pack、世界创作设计（结构/规则/内容修改）及其历史/谱系/许可。
- **Runtime**：管理「这些东西如何被解释和运行」——加载锁定的内容版本、解释类型/组件/行为、创建/管理运行时实例、执行模拟/事件、调用引擎 Provider/Bridge；不保存完整创作历史、不做仓库合并。
- **WorldStore**：管理「运行中的世界留下了什么」——世界结构/实例身份/位置/属性/关系/持久化状态、运行快照、运行事件记录、恢复/回滚；不负责内容语义定义与创作合并。

**硬边界原则**：
> 类型定义不是实例；实例不是世界存档；世界存档也不是创作仓库。
> `mechanical_lifeform` 类型/行为/资源属于 Creation；世界里三只铁棘兽实例由 Runtime 管理/执行，实例状态归 WorldStore；实例使用哪个类型/行为版本由实例的显式引用锁定。

### 1.2 三系统关系（概念数据流）

```mermaid
flowchart TD
  C["Creation<br/>资产/Revision/谱系/类型/行为/资源/世界创作设计"]
  R["Runtime<br/>加载锁定 Revision/解释类型/执行行为/实例管理"]
  W["WorldStore<br/>实例状态/世界结构/运行快照/运行事件/恢复"]
  C -->|"世界/实例锁定 Revision（内容锁）"| R
  C -->|"Pack/类型/行为/资源/创作设计 Revision"| W
  R -->|"创建/更新/销毁实例（受权威约束）"| W
  W -->|"状态恢复/实例数据/快照"| R
  W -->|"世界创作设计提交/分支/合并请求"| C
```

- 箭头表示**引用/数据流/操作方向**，不是互相持有对方数据：Creation 不保存运行态实例血量/位置；WorldStore 不保存内容定义源码/构建逻辑；Runtime 不拥有持久化仓库/完整世界历史。
- Creation 的变更通过**新不可变 Revision** 进入；Runtime/WorldStore 必须引用明确 Revision（或锁文件），不跟随可移动 Branch 自动变。

### 1.3 三套历史的明确分离（GPT 第 2 点修正）

| 类型 | 内容/例子 | 存哪 | 提交策略 |
|---|---|---|---|
| **创作历史（设计历史）** | 玩家/Agent 修改类型/行为/模型/资源/规则；修改世界地形/建筑/区域设计；修改 Pack/世界设计层 | Creation（World Creation Asset/Branch/Revision + Pack/类型/行为/资源 Revision） | 显式创作 Commit/Revision；Branch/Fork/Merge；有血缘/冲突/语义合并 |
| **运行快照（Runtime Snapshot）** | 某时刻持久化世界状态：铁棘兽位置/血量/能量/根网/容器/任务状态、区块结构当前状态等 | WorldStore（快照/增量/COW） | 定期/关键点/手动/退出时 checkpoint；记录 baseCreationLock + runtimeStateId；不是每次移动都提交 |
| **运行事件记录（Runtime Event Log）** | 需要审计/重放的重要事件：铁棘兽死亡、玩家交易、方块重大变化、跨权威事务 | WorldStore（append-only 有序事件日志） | 只记关键事件；带 eventId/seq/权威/摘要/幂等；可按需重放/审计，不等于快照 |

- 三者可相互引用（快照记录对应 Creation Revision/锁与事件位置；事件记录引用实例/事务/Revision），但**不能用同一种提交策略**。
- 高频临时状态（每 tick 位置/动画帧/寻路中间态）不必全部持久化/不产生 Commit；但**每个持久化字段要有明确权威所有者**（延续 v0.2 权威矩阵）。
- 创作历史的「世界设计修改」与运行快照中的「世界当前结构」关系：**创作 Revision 记录的是“设计变更/授权操作/内容组合”的不可变历史；WorldStore 保存“实际材质化后的世界当前状态”并记录其对应的 World Creation Revision/快照。** 创作提交通过事务应用到 WorldStore，失败可回滚；快照用于运行态恢复。具体世界结构在存储中的分层/差异/COW 实现留给 V10 原型。

---

## 二、Creation 模型（Asset / Revision / Release / Lineage / Repository）

### 2.1 概念关系（采纳 GPT 修正）

- **Creation（创作资产本身）**：一个作品/内容实体（Pack、Type、Behavior、Resource、World Design 等）；不等于 Repository。
- **Revision（不可变版本）**：一次内容快照的不可变标识（建议内容寻址 hash/tree）；有父 Revision(s)/合并父；不可覆盖。
- **Release / SemVer（可选发布版本）**：面向用户的版本标签/发布清单（如 `1.0.0`），指向一个 Revision/组合；用于展示/兼容范围；不是仓库身份。
- **Lineage（谱系）**：记录 Fork 来源（上游 Asset ID/Revision）、合并父、继承/改造关系；保留原作者/许可/署名。
- **Repository（仓库/管理设施）**：保存 Creation 资产及其历史的逻辑存储/管理能力；**不是每个 Asset 必须单独一个 Git 仓库**；可以是本地优先的资产库/对象存储 + refs/branch/tag，也可映射到 Git 进行高级编辑。
- **Branch/Tag/Remote**：Branch/Branch ref 指向可移动 Revision；Tag 固定 Revision；Remote 是其他人/节点仓库；Center 网站只做发现/协作/分发，不是内容存在必需。

**Pack 与 Creation**：Pack 仍是**内容交付/安装/导出单位**（包含 manifest/内容/资源/行为/类型/迁移/依赖/权限/来源/签名）；Creation 资产可以生成/代表 Pack；一个 Pack 可以包含多个 Creation 资产/子资产生成的一种发布组合；世界 Creation 资产是 Pack + 世界设计修改的组合历史。**Pack 不等于世界，也不要求每个对象/Pack 一个 Git repo。**

### 2.2 四层身份/引用（草案）

| 层 | 示例 | 说明 |
|---|---|---|
| **Asset ID** | `wonder.demo:mecha_dendron`、`wonder.demo:mechanical_lifeform`、`wonder.demo:world.mecha_forest` | 逻辑身份；Fork 规则：默认 Fork 产生新 Asset ID（或显式同 ID 只读上游）并记录 lineage；版权/许可约束 |
| **Revision ID** | `rev:sha256:...`（内容/树哈希） | 不可变版本；Commit/树/内容哈希；支持多父（merge）；签名/审核记录挂在 Revision/Release 上 |
| **Release / SemVer** | `1.0.0` / `1.1.0` | 展示/兼容范围；指向某 Revision 或组合锁；可 tag |
| **Lock / Compose** | Pack lock / World lockfile | 记录确切的 Asset ID + Revision + 依赖闭包/哈希 + 能力/权限；世界/实例/分支启动按锁解析，不随 Branch 上游自动变 |

### 2.3 Fork / Merge / 继承（COW 原则，采纳 GPT 第 3 点）

- **Fork 原则**：尽可能复用上游不可变内容（内容寻址对象/树共享），只记录差异/新 Revision；不复制未修改的大资源；Fork 建立新 Asset 身份/lineage（或显式 branch），上游后续更新不自动改变 Fork 的锁定 Revision；用户可显式 pull/cherry-pick/merge。
- **Fork 世界**：共享未修改的 Creation 内容（类型/行为/资源/版本锁）与未修改的不可变快照数据；WorldStore 只创建新的世界分支/状态（COW/delta）；两个世界拥有独立可变状态与分支 ref。
- **Merge**：基于共同祖先 Revision 的三方合并；按资产类型语义合并（模型/动画/行为图/数据/世界设计/规则等）；冲突检测→自动/人工/规则；新 Revision 记录父、策略、审核/签名、冲突处理；**世界运行状态合并**另按 WorldStore 的冲突/双版本规则处理（见第四节），不能静默覆盖。
- **无人维护接管**：任何人都可 Fork（受许可证允许）；原 Asset 保留身份/历史；继承/Fork 保留来源；原作者回归不能强覆他人 Fork；上游许可/署名随谱系保留。

---

## 三、Runtime 模型（加载、实例、语义锁、行为升级）

### 3.1 Runtime 的职责边界（明确不做什么）
- 读取 Creation 锁定的 Revision（类型/组件/行为/资源/能力）；不解释仓库历史/不做 merge。
- 按 WorldStore 恢复/创建实例（对象身份/状态来自 WorldStore；Runtime 不拥有持久化权威）。
- 解释类型/组件/行为，执行服务端权威模拟/事件/Provider/Bridge 调用；按 v0.2 权威矩阵提交请求/应用结果。
- 输出状态变更/事件/事务给 WorldStore 持久化；保存行为状态快照供恢复；输出运行时句柄/实例状态给客户端表现。
- 不把运行时临时状态（每帧/每 tick 中间态）全部写入 Creation/WorldStore；按策略 checkpoint/快照。

### 3.2 实例身份与语义引用锁定（铁棘兽）
WorldStore 中每个实例记录（概念 schema）：
```text
InstanceRecord {
  instanceId: stable ID (world/branch namespace + local UUID)
  typeRef: { assetId: wonder.demo:mechanical_lifeform, revision: rev:sha256:... }
  behaviorRef: { assetId: wonder.demo:mecha_dendron.behavior, revision: rev:... }
  schemaVersion: ...
  state: { core, chassis, root_network, camouflage, combat, storage, timers/targets... }
  authority/binding: native|hostBound|hybrid + 绑定投影信息
  creationLockRef: worldCreationRevision (默认/来源)
  migrationInfo: { appliedMigrations, stateVersion }
}
```
- **实例显式锁定 type/behavior Revision**（不隐式跟随世界默认分支/上游更新）；新实例可继承世界默认锁；已有实例保持旧锁直到显式升级/迁移（满足「行为升级不丢实例状态」）。
- 行为/类型/资源版本升级不重新创建实例；实例 ID/关系/累计状态保留。
- 行为模块运行需要快照/序列化状态；G6（时间/事件顺序/确定性/暂停/恢复）仍必须在 Runtime/WorldStore/行为契约定义，见第五节。

### 3.3 行为升级（Behavior Upgrade）流程（V11）
**目标**：铁棘兽行为 v1→v2，保留实例能量/位置/根网/容器/记忆/关系。
1. **准备**：Creation 有新行为 Revision `behavior@v2`（声明兼容 schema/能力/所需迁移/测试）；校验哈希/签名/能力/依赖。
2. **选中范围**：玩家/管理员选择升级对象：世界默认（新实例）或指定实例（可分批）；生成升级计划/预览/差异/测试。
3. **暂停/隔离**：服务端权威在 tick 边界暂停受影响实例行为（或停服/重载窗口，按运行环境）；记录一致性点/状态快照备份（WorldStore snapshot + 当前 behaviorRef）。
4. **状态迁移**：运行迁移规则/脚本（沙箱/权限/预算）：v1 状态→v2 状态；不兼容字段/行为变化→结构化诊断/Loss Report/人工映射；可选择取消。
5. **原子切换**：Runtime 校验迁移后状态/行为加载成功；WorldStore 事务写入新 behaviorRef/stateVersion/迁移记录；失败回滚到旧 behaviorRef+状态备份，不影响未选实例。
6. **恢复运行**：新行为从保留状态继续（能量/根网/位置等）；旧实例保持 v1 如未升级（若多行为版本并存需 Runtime 支持；否则明确需重启/世界锁统一升级）。
7. **回滚**：可回到旧 Revision/状态快照；记录升级/回滚审计；资源/能力不兼容时显式报错。
- **未决/风险**：行为模块内部堆/协程/计时器/事件队列如何迁移/快照（H4/G6）；热替换 vs 需重启由行为/运行环境能力声明；多语言后端下状态序列化跨 VM 一致性待 V1c/V11 验证。

### 3.4 Runtime 与 MC 投影
- 实例本体与投影分离：MC 命中/碰撞/渲染/实体锚点只是投影（hostBound/native/hybrid）；投影不成为本体/内容类型。
- hybrid 投影锚点契约、伤害转交不双算、权威属性表仍是 G7；Slice 2/V2 验证。
- 多投影/多表现：同一实例可有客户端表现投影/不同环境投影，生命周期由 Runtime/Provider 管理；不能各自改权威状态。

---

## 四、WorldStore 模型（状态、快照、事件、分支/合并/回滚）

### 4.1 数据种类与职责
- **世界结构/实例记录**：当前材质化世界（区块/结构/方块状态/实体/Wonder 实例记录/根网/引用/容器/任务等）——WorldStore 权威持久化；记录对应 Creation content lock/world design revision。
- **运行快照（Snapshot）**：某时刻完整持久化语义状态（可含世界结构+实例状态+玩家/容器/设备/任务按策略；明确哪些包含/不包含）；带 snapshotId、baseCreationLock、parentSnapshot、时间/tick、size/hash/压缩/保留策略；支持增量/COW/备份/回滚。
- **运行事件日志（Event Log）**：关键事件（创建/销毁/死亡/交易/重大世界变更/事务/迁移/分支操作）append-only 带 eventId/seq/timestamp/tick/authority/causation/幂等；可审计/按需重放；不等于快照；高频移动等可按采样/不记或仅聚合。
- **提交范围（commit scope）**：配置/策略定义哪些字段属于持久化/可版本化（世界结构/实例状态/玩家位置/背包/时间/天气/任务等）；玩家私有数据/服务器策略/隐私边界需单独定；临时运行态不入库/不提交。
- **引用完整性（补 G5）**：Strong/Weak/ScopedRef/ObjectHandle；对象 ID 稳定；跨分支对象引用需校验/重映射/占位；删除/回滚/合并前校验。

### 4.2 Fork 世界（COW）
1. 在 Creation 中 Fork 世界 Creation Asset/Branch（或选历史节点/只 Fork 区域），未修改内容/对象共享不可变内容；记录 lineage/许可。
2. 在 WorldStore 创建世界分支/工作区：复用未修改的不可变快照/区块/对象数据（COW/delta）；独立分支 ID/可变状态/事件日志；不复制全部未修改数据。
3. 两个世界实例引用各自分支锁定的 Creation Revision + 各自 WorldStore 状态；上游更新不自动生效；各自可导出/合并。
4. 失败/崩溃：分支创建 staging→原子 ref/metadata 切换；未完成临时数据可清理；原分支不受影响。

### 4.3 合并（Merge）
- **Creation 层合并**：同一 Creation 资产/世界设计 Branch 三方合并；模型/动画/行为图/数据语义合并；冲突报告/人工/规则；产生新 Revision（多父）；旧 Revision 不可变；许可/署名/审核保留。
- **WorldStore 层合并（世界分支）**：
  - 输入：base 共同祖先世界 Revision/快照 + 分支 A/B 状态/创作修订；
  - 先合并 Creation 设计变更（可能产生新 World Creation Revision）；
  - 再对 runtime 状态做对象级/字段级差异/冲突检测：同一实例/同一持久化字段两边不同修改→冲突（自动解决仅当规则明确/无冲突；否则人工/规则合并）；
  - 无法安全合并的动态状态：保留双版本（例如冲突对象复制/隔离/保留来源分支），不强行覆盖；生成 Merge Report/冲突清单；
  - 合并前备份/快照；合并结果写入新 snapshot/state branch + 新 World Creation Revision 引用；失败/取消回滚原分支不变；审计记录谁合并/策略/冲突解决。
- **创作历史 vs 运行历史**：合并主要针对 Creation 设计层 + 必要的持久化状态冲突；高频运行事件/临时态不参与「合并」；运行事件日志可按范围/时间线保留审计，不合并成内容冲突。

### 4.4 回滚（Rollback）与一致性
需要明确区分/组合两种回滚：
- **Creation 回滚**：世界切回旧 World Creation Revision/内容锁（改变类型/行为/资源/规则/设计）；Runtime 需按 `restartRequired`/热重载加载；WorldStore 需材质化对应结构/处理新增/删除对象（缺失内容占位/只读/Loss Report）。
- **WorldStore 快照恢复**：恢复实例/世界持久化状态到某快照（记录其 baseCreationLock）；若当前 Creation 版本与快照锁不符，必须选择：
  1. 同时切换到该快照对应 Creation Revision（完整 checkpoint 恢复）；或
  2. 用迁移/兼容规则把快照状态映射到当前内容版本（显式 Loss/迁移报告）；或
  3. 取消/保持当前状态。
- **一致性验证（回滚前/后）**：检查世界 Creation Revision/内容锁、类型/行为 Revision 可用性、实例引用完整性、schema/迁移版本、跨权威事务未完成记录；任一不一致→阻塞/提示/人工选择，不静默混用。
- **实现**：回滚前备份当前状态；先 stage 目标内容/快照；校验→应用→记录恢复审计；失败回滚恢复前状态；多人服务端需管理员权限/通知/对玩家影响策略；T0/T1 受限（T0 不可改服务器世界，T1 需预装/重启限制）。

### 4.5 失败恢复总则（WorldStore/Runtime/Creation 交界）
- **Creation**：对象/内容哈希不可变；refs 更新原子（CAS/改名/事务）；merge/升级先写临时/新 Revision，后切 ref；失败保留旧 ref；临时对象 GC。
- **Runtime/行为升级**：暂停/一致性点→备份→迁移→校验→原子切 ref/状态→失败恢复旧状态/旧 behaviorRef；不回滚未选实例/无关世界状态。
- **WorldStore 快照/事务**：写前日志/增量日志+原子 manifest；崩溃恢复最后已提交快照/重放已提交 delta；损坏隔离/校验；未完成跨权威事务按 v0.3 协议恢复（PENDING/UNKNOWN 查询双方，不重复不丢失；详见反向验证报告 G2）。
- **分支/合并/回滚**：所有修改产生新状态/新 Revision，不覆盖旧；操作记录审计；失败/取消不影响原分支；重要操作前自动备份/可回滚。
- **缺失内容/能力不一致**：不崩档、不删数据；占位/只读/隔离 + Loss Report/修复提示；用户/管理员决定安装/转换/回滚。
- **多人/权限**：世界提交/分支/合并/回滚由服务端权威/管理员策略；审计与权限令牌；T0 无 Wonder 服仅客户端本地，不伪造服务器世界；T1/T2 能力限制如实。

---

## 五、数据归属与版本引用总表（铁棘兽）

| 数据/字段 | 所属系统 | 身份/版本引用 | 权威所有者 | 持久化/同步 | 备注 |
|---|---|---|---|---|---|
| `mechanical_lifeform` 类型定义/schema | Creation | Asset ID + Revision（+ Release/tag） | Creation（作者/审核） | Creation Repository/锁文件；客户端通过包/同步获取 | Runtime 不修改定义；实例引用锁定 Revision |
| 铁棘兽行为模块 v1/v2 | Creation | Asset/Subasset ID + Revision | Creation | Creation；实例 `behaviorRef` 锁定 | 行为升级有迁移/保留状态；可多种语言后端 |
| 模型/贴图/动画/声音/粒子资源 | Creation | Asset/资源 Revision/内容哈希 | Creation | Creation/内容寻址缓存；Provider 只读加载 | ResourceManager/lease/生命周期待补(G11) |
| Pack 发布/依赖清单/能力/权限/签名/许可证 | Creation | Pack Asset ID + Release/Revision + lock | Creation + 服务器策略 | Collection/Pack 文件/仓库；Hash/签名校验 | Host binding 独立；许可/谱系/Fork 保留 |
| World Creation Asset/世界设计（规则/地形修改/建筑/区域设计/内容锁） | Creation（World Asset） | World Asset ID + World Revision + Branch + lock | World Creation 作者/服务器管理员（多人为服务器权威） | Creation 设计 Revision + 应用操作日志；WorldStore 材质化结果 | 与运行快照分离；创作提交/分支/合并 |
| 世界当前结构/区块/方块/实体投影/根网锚点 | WorldStore（+MC 世界存储载体） | World/Branch ID + 当前 snapshot/状态版本 | 服务端权威（按权威矩阵；MC 方块由 MC 权威） | WorldStore 持久化/快照/增量/同步 | 受 MC 26.3 存储格式约束；V10 验证 |
| 铁棘兽实例记录（instanceId/typeRef/behaviorRef/绑定/迁移） | WorldStore 保存；Runtime 运行使用 | instanceId + type/behavior Revision 锁定 + schemaVersion | 服务端权威 | WorldStore 事务/快照/同步 | 实例 ID 跨重启/分支稳定；引用完整性 G5 |
| 实例状态：core 能量/生命、位置/姿态、chassis、root_network、camouflage 状态机、combat 冷却/目标、storage 容器、timers/记忆 | WorldStore 持久化；Runtime 运行时修改 | 状态 schemaVersion + migrationInfo | 服务端权威（按权威矩阵） | 快照/增量/事件；客户端表现同步 | 高频中间态按策略不保存；容器跨权威事务见 G2 |
| 运行快照 Snapshot | WorldStore | snapshotId + baseCreationLock/World Revision + hash | 服务端权威 | WorldStore（增量/COW/备份/保留） | 与创作历史分开；时间点恢复 |
| 运行事件记录（死亡/交易/重大变化/事务/升级/合并/回滚） | WorldStore（审计/重放） | eventId/seq + snapshot/instance/Revision 引用 | 服务端权威 | append-only 日志/审计；按需重放 | 不参与设计合并；关键事件才记 |
| 跨权威事务日志/幂等记录 | WorldStore/协调器（按 v0.3 事务协议） | txId + 参与方 + 状态/结果 | 服务端权威 | 持久化 journal/幂等记录/TTL | 容器↔玩家背包等；崩溃恢复 |
| 客户端表现/UI 状态/本地缓存/预测 | 客户端（表现层） | 可重建；不持久化权威 | 客户端局部 | 不保存权威状态 | 重建/同步；不能改服务端权威 |

---

## 六、8 步完整生命周期验证（铁棘兽，概念级；对应 GPT 列表）

### 步骤 1：创建铁棘兽类型与行为
- Creation：创建 Type/Behavior/Resource Asset Revision（TypeExtension/ABI，非 Java 目标；L2 语义扩展 + L3 能力声明）；Pack Release 锁定 Revision/依赖/能力/权限/许可；校验/签名/审核（按策略）。
- Runtime：加载锁定的 Type/Behavior Revision；未安装类型扩展时 unknown type；安装后可注册/校验。
- 验收：类型/行为可独立 Revision/Fork；不写 Java 路径（V1b）待验证；资产/版本/谱系/签名记录正确。
- 失败恢复：校验失败/坏包/缺能力 → 不激活，旧版不受影响，Loss Report；悬空依赖拒绝。

### 步骤 2：创建 3 只铁棘兽实例进入世界
- Runtime：按世界 Creation 内容锁加载类型/行为/资源；创建实例（instanceId、typeRef、behaviorRef、状态初值、native/hybrid 绑定）；WorldStore 事务保存实例/世界结构/根网引用；客户端同步/资源加载。
- 验收：3 实例独立状态/行为/引用；实例显式锁定 Revision；WorldStore/Instance 记录可查；引用完整性；权限/权威按矩阵。
- 失败恢复：创建/绑定/保存失败回滚，无半实例；缺扩展/资源报错不崩世界。

### 步骤 3：世界运行，实例积累独立状态
- Runtime：服务端 tick 执行行为/事件/Provider；状态变更/事件/跨权威请求按权威矩阵；WorldStore 定期/关键 checkpoint 快照 + 记录关键运行事件；高频临时态不持续写入；客户端只表现/预测。
- 验收：三实例状态独立积累（位置/能量/根网/容器/记忆）；事件/快照一致；性能/预算；多人同步/late join/崩溃恢复（分阶段）。
- 失败恢复：tick 异常/Provider 崩溃隔离；跨权威事务日志；快照损坏回退上一快照；缺失内容占位。

### 步骤 4：Fork 世界形成独立分支
- Creation：Fork World Creation Asset/Branch（共享未修改内容 Revision/资源，记录 lineage/许可；仅新修改产生 Revision）。
- WorldStore：创建世界分支/状态分支（COW/增量复用未修改快照/区块/对象数据；独立可变状态/分支 ID/事件日志）；锁定各自 Creation Revision/内容锁。
- 验收：未修改内容对象/资源哈希复用（存储增量证明）；两世界状态互不影响；上游更新不自动改变 Fork；导出/离线可用；两个世界实例 ID 命名空间/引用完整性正确。
- 失败恢复：Fork/分支创建失败清理临时状态/旧分支不变；引用/内容缺失处理。

### 步骤 5：升级铁棘兽行为 v1→v2，保留已有实例状态
- Creation：行为 Asset 新 Revision（声明兼容/迁移/能力/测试）；可能新 Release/Pack 锁。
- Runtime/WorldStore：按 3.3 流程：选实例/世界默认→暂停/快照备份→状态迁移→校验→原子切 behaviorRef→恢复；未选实例保留 v1；失败回滚旧状态/旧 behaviorRef。
- 验收：实例能量/位置/根网/容器/记忆/关系保留；v2 行为按预期运行；v1/v2 可共存或明确重启策略；迁移失败无损坏/无半升级；回滚可用。
- 失败恢复：迁移脚本错误/能力缺失/崩溃点（暂停后/迁移中/切 ref 前后）恢复旧版本；Loss Report。

### 步骤 6：合并其他创作者的修改
- Creation：合并 Pack/类型/行为/世界设计分支（共同祖先 3-way、语义合并/冲突自动/人工/规则、新 Revision 多父、谱系/许可/签名/审核）。
- WorldStore：如合并涉及世界分支，先合并 Creation 设计修订，再对象/字段级状态合并/冲突检测；无法安全合并动态状态保留双版本/隔离；生成 Merge Report；新状态分支/快照；不静默覆盖。
- 验收：无冲突自动合并正确；冲突被识别并可人工/规则解决；双版本保留路径可用；合并前后测试/快照/备份/审计；用户能理解/撤销。
- 失败恢复：合并失败/取消原分支不变；冲突/悬空引用/缺内容报错；合并结果可回滚。

### 步骤 7：回滚世界，验证类型/行为/实例状态一致性
- 选择目标：Creation World Revision/旧锁 vs WorldStore 快照；按 4.4 一致性流程：校验内容锁/类型/行为 Revision/实例引用/schema/迁移/未完成事务→必要时切换 Creation 版本或运行迁移→stage/应用→记录审计；失败恢复当前状态。
- 验收：回滚后旧世界可打开；类型/行为/资源/实例状态匹配（无半新半旧/无崩溃/无静默数据丢失）；缺失内容占位/Loss Report；多分支/多人权限正确；运行快照/创作历史引用清楚。
- 失败恢复：回滚前备份、原子/manifest、失败取回原状态；缺内容不删数据；损坏隔离。

### 步骤 8：导出完整世界，在另一台机器恢复
- Creation：导出 World Creation Asset（修订/谱系/许可/依赖锁/内容包/Pack/资源/行为/类型/迁移/签名）+ WorldStore 快照/世界状态/事件（可选范围）打包；本地优先/离线完整依赖闭包；验证哈希/签名/许可。
- 目标机器：校验/签名/信任/许可证→依赖/能力协商（缺能力/缺 VM/缺 Provider 产 Loss Report）→恢复 Creation/WorldStore→Runtime 加载/实例恢复→一致性测试/截图/事件对比。
- 验收：完整语义恢复（类型/行为/资源/实例状态/关系/根网/容器/任务）；缺能力/Loss Report/转换/取消/回滚；跨环境/跨 Provider/不同语言后端可比；离线无在线仓库可运行。
- 失败恢复：包损坏/缺依赖/磁盘失败/恢复中断 → 旧环境/旧世界不受影响、可回滚、结构化诊断；不静默丢内容。

---

## 七、修正 GPT 指出的五点（对应本模型）

1. **Creation ≠ Repository**：Creation 是资产本身；Revision 不可变版本；Release/SemVer 指向；Lineage 记录来源；Repository 是管理设施（不是每个资产一个 Git 仓库）；一个资产可有多个 Revision/Branch，也可存于共享仓库；Fork 复用不可变内容只记录差异。
2. **世界历史和运行历史分离**：Creation = 创作/设计历史（Revision/Branch/Merge）；WorldStore = 运行快照（增量/COW）+运行事件（有序审计/重放）+当前持久化状态；高频临时态不提交；每个持久化字段有唯一权威。
3. **Fork COW 原则**：不复制未修改内容；新分支新建差异 Revision/状态；锁定上游 Revision 不被自动更新；保留谱系/许可。
4. **多语言先定能力契约**：先定义类型注册/组件生命周期/状态序列化/事件订阅/对象查询/权限检查/资源访问等能力契约（Extension ABI），再选执行后端；WASM/WIT 只是候选；执行环境不决定内容身份/不扭曲 Runtime。
5. **简易模式不是低权限模式**：权限由资产所有权、协作授权、服务器策略、具体操作决定，不由 UI 模式决定；简易/高级/Agent 共用 Unified Creation API、权限/版本/审核规则。

---

## 八、仍需验证/未解决的假设（本生命周期模型相关）

- H1：不写 Java 的 Type/Behavior（V1b）能否满足铁棘兽 L2/L3 语义（组件生命周期/查询/状态序列化/行为）；WASM/Component Model 表达力/工具链/性能待测。
- H3/H4：世界快照/分支/合并/回滚在 MC 26.3 存储上的可行性、性能、存储与「提交范围」边界；行为热升级状态迁移/确定性/跨 VM 状态序列化（V11）。
- H6/G6/G7：跨权威事务状态机/幂等恢复（G2）；hybrid 锚点/不双算（G7）；Runtime 时间/事件/行为状态快照（G6）；Provider 边界/资源生命周期（G4/G11）；引用完整性（G5）。
- H5/H7：分布式离线仓库/签名/许可/审核/合并 UX；服务器权威/T0/T1/T2 限制；安全四维模型扩展 Revision/Fork/Merge/World；跨环境 Loss Report/行为降级契约（G14）。
- 规范状态：ADR-015~018 保持 Accepted 原则；ADR-019~023 仍 Proposed，需本生命周期实验/后续 Slice 验证后才可升级。

---

## 九、下一步（按 GPT 调整后的工程顺序，先设计/模型验证后代码）

- **Stage 0**：本报告概念/权威边界（完成）；评审确认 Creation/Runtime/WorldStore 身份/引用规则后进入下阶段。
- **Stage 1**：V1b + V1 + V11（不写 Java 新类型；实例；行为升级保留状态）——最先验证核心承诺。
- **Stage 2**：V9（本地仓库/不可变 Revision/Fork/离线）。
- **Stage 3**：V10（世界快照/分支/合并/回滚）。
- **Stage 4**：V1c（多语言 ABI 性能/能力验证）——不抢在核心类型系统之前。
- **Stage 5**：V12 + V13（双模式 UI/Agent、跨环境迁移/Loss Report）。
- 不扩展模块清单/不开始大规模实现；每个 Slice 用铁棘兽同一生命周期走通并记录实证/缺口，再决定 v0.3 正文修订。
