# Wonder Pack 规范草案

> 配套《Wonder 总体技术架构与能力规范 v0.2》第 5 节。
> 目的：给内容创作者、AI、Loader/Runtime、迁移工具和服务端审核提供共同的最小规范；具体序列化库/语言/实现可不同，但字段语义必须一致。
> 这是草案（v0.2 配套）；示例为示意，不是最终字段名/校验库。

## 1. 目标与边界

- Wonder Pack 是内容定义、资源、行为、扩展、依赖、权限和迁移的**最小分发/迁移/分享单位**。
- **Minecraft Host Binding 必须与 Wonder 规范内容定义分离**：`content/` 描述 Wonder 语义（类型/组件/行为/资源引用/依赖）；`host/minecraft/`（或 manifest 的 hostBindings 段）描述 MC 映射（映射到原版 Block/Item/Entity/效果、资源路径、宿主组件映射等）。
- Pack 不是「只有 JSON 的万能容器」：内容可以引用类型/行为代码模块、脚本 VM 模块、扩展包、渲染/物理 Provider 能力；JSON 只是其中一种可校验表达格式。
- 任何 Pack 不得把 Fabric/NeoForge/特定 Java 类名作为规范必需依赖；宿主绑定/扩展模块可在对应环境适配层中声明其实现要求。

## 2. 目录结构（建议）

```text
my-wonder-pack/
  wonder.pack.json            # manifest（必填，见第 3 节）
  content/                    # 规范内容定义（引擎无关，必填）
    types/                    # 可选：自定义类型/组件/行为类型声明
    items/ blocks/ entities/ effects/ mechanics/ ...
  host/                       # 宿主绑定（分离，可选/按目标宿主）
    minecraft/                # MC 映射/资源路径/绑定配置；不含内容语义逻辑
  assets/                     # 规范资源：models/ textures/ animations/ materials/
                              # sounds/ particles/ fonts/ ui/ ...
  behavior/                   # 行为脚本/状态机/事件图/行为模块入口
  extensions/                 # 可选代码扩展/插件（受能力/信任等级限制）
  migrations/                 # 版本/schema 迁移脚本或声明
  tests/                      # 自检/样例/断言（可选）
  licenses/ 或 LICENSE / README
```

- 资源/行为/扩展目录可按类型细分；每个文件的规范 ID 由其 manifest/路径/命名空间声明；资源可用源格式（如 `.bbmodel`）或运行时格式（由 Provider/管线转换/烘焙）。
- 路径安全：禁止绝对路径/路径穿越/符号链接逃逸；解包/加载必须校验路径/大小/压缩炸弹。

## 3. 最小 manifest（`wonder.pack.json`）

### 3.1 必填字段（MUST）
| 字段 | 类型/语义 | 说明 |
|---|---|---|
| `packFormat` | int/string | manifest 格式版本（非内容 schema），当前草案 v1 |
| `id` | `namespace` string | Pack 唯一命名空间 ID（小写字母/数字/_/-/.），全生命周期稳定；改名需显式迁移 |
| `name` | string | 展示名（可本地化） |
| `version` | SemVer | Pack 版本；破坏性内容变更升 major/minor 按规则 |
| `schemaVersion` | string/int | 内容定义 schema 版本，用于内容迁移 |
| `runtime` | object | `{ apiVersion: range, engineFeatures?: range }` 运行时/引擎抽象接口兼容范围 |
| `dependencies` | object | `{ packId: versionRange | {version, optional?} }`；可空对象 |
| `capabilities` | object | `{ required: {capId: versionRange}, optional?: ... }` 能力需求（含脚本 VM/扩展接口/Provider 能力） |
| `permissions` | object/array | 声明所需权限（如无网络、无文件、只读/受限世界写、客户端表现等），具体权限词表见第 5 节 |
| `entrypoints` | object | `{ content: paths/ids, behavior?: ..., extensions?: ..., assets?: ... }` |
| `integrity` | object | 文件/资源哈希（`algorithm: sha256` 等）、manifest 自身不可包含自身哈希的约定、可选打包签名引用 |
| `license` | string/object | SPDX/自定义 + 许可文件路径；发布/分享/服务器安装需可查 |

### 3.2 建议字段（SHOULD/MAY）
- `schemaVersion`/`contentFormat` 细化；`migrations`（见 6）；`tests`；`description`/`authors`/`homepage`；`dependencies[].resolves`；`capabilities.optional`；`hostBindings`（若不在独立文件）；`trust`（签名者/发布者，非自证信任）；`metadata`（译名/图标/标签）；`build`（源工程到目标的构建提示，可选）。
- `signature`：Pack 签名（参见第 7 节）；清单/内容哈希覆盖规则必须明确（哪些文件被签、是否包含 manifest 自身哈希/规范化 JSON 等）。

### 3.3 最小示例（示意，非最终 schema）
```json
{
  "packFormat": "wonder-pack/1",
  "id": "wonder.example.mecha_dragon",
  "name": "Mecha Dragon",
  "version": "1.2.0",
  "schemaVersion": "1",
  "runtime": { "apiVersion": ">=0.2 <0.3", "engineFeatures": { "render.skeleton": ">=1" } },
  "dependencies": {
    "wonder.example.core": { "version": ">=1.0 <2.0" },
    "wonder.example.fx": { "version": ">=0.5", "optional": true }
  },
  "capabilities": {
    "required": {
      "content.entity": ">=1",
      "render.model": ">=1",
      "render.skeleton_animation": ">=1",
      "physics.native": ">=1",
      "script.wasm": ">=1",
      "world.scene": ">=1"
    },
    "optional": { "audio.spatial": ">=1" }
  },
  "permissions": {
    "network": false,
    "filesystem": "read-pack-only",
    "worldWrite": "request-through-authority",
    "clientPresentation": true
  },
  "entrypoints": {
    "content": ["content/entities/mecha_dragon.json"],
    "behavior": ["behavior/mecha_dragon.wasm"],
    "extensions": ["extensions/render_hook.wonder-ext.json"],
    "assets": ["assets/models/mecha_dragon", "assets/textures/mecha_dragon"]
  },
  "migrations": ["migrations/1.0_to_1.1.json", "migrations/1.1_to_1.2.json"],
  "integrity": {
    "algorithm": "sha256",
    "files": { "content/entities/mecha_dragon.json": "sha256:...", "behavior/mecha_dragon.wasm": "sha256:..." }
  },
  "license": "CC-BY-4.0"
}
```

## 4. 内容定义最小要求

- 每个内容定义（`content/**/*.json` 等）必须有：
  - `id`：稳定 `namespace:path`（不与 Pack id 混淆；需全局唯一/可引用规则）；`schema`/`contentType` + 版本；
  - 类型引用：`type`（引用已注册 Wonder 类型/内置类型；类型本身可由扩展/Pack 注册）；
  - `components`/`properties`：结构化数据；允许引用组件类型/行为/资源 ID；
  - `behavior` 引用：脚本/状态机/事件图/扩展入口 ID，带所需能力/VM 声明；
  - `assets` 引用：模型/贴图/动画/声音/粒子/UI 等（由 assets 规范/资源索引）；
  - `hostBinding` 不在 canonical 定义内：引用 `host/minecraft/...` 或 `hostBindings` 映射 ID（可选/按目标宿主）。
- **禁止**：在 canonical 定义中写 MC Java 类名/Fabric API 字段作为必需；禁止把未声明的宿主字段当作 Wonder 语义的一部分；禁止用「预注册万能宿主 + 字段填充」冒充 Wonder 类型系统（V1 验证）。
- 类型注册：Pack 可声明 `content/types/*` 描述新类型/组件/行为类型（schema/字段/所需的 Runtime/Extension 能力）；若需要代码实现新类型/引擎 Provider，则通过 `extensions/` 声明（受信任等级/能力/管理批准约束）。

## 5. 能力、权限与依赖规则

### 5.1 能力需求（capabilities）
- 能力 ID/版本范围必须来自规范能力词表（可扩展命名空间，如 `wonder:render.skeleton_animation`；扩展能力需声明 Provider/扩展要求）；示例：`content.*`、`render.*`、`physics.*`、`script.wasm`/`script.lua`、`audio.*`、`ui.*`、`network.*`、`world.*`、`engine.*`。
- 目标环境按自己的能力清单（含版本/features）匹配；不匹配产生结构化结果：`fullyCompatible` / `convertible` / `needsRestart` / `incompatible` / `clientUnsupported`。
- 迁移/加载必须把缺失能力写入 Loss Report（不是只打日志后忽略）。

### 5.2 权限声明（permissions）
- 最小权限词表（草案，最终由权限系统定义）：`network`（无/受限白名单）、`filesystem`（none/read-pack-only/restricted）、`worldWrite`（none/request-through-authority/direct-with-token）、`clientPresentation`、`serverExecution`、`codeExecution`（none/sandboxed VM/isolated process）、`agentTools`、`userData` 等。
- 权限分为**声明需求**与**授予**：环境/管理员按信任等级/策略授予；Pack 不能自行获得权限；运行时权限令牌/API 校验；未授权请求拒绝并审计。
- AI 生成内容/代码默认为最低信任：需隔离执行环境、最小权限、用户/管理员确认后才可执行/部署。

### 5.3 依赖解析与版本
- 依赖含 Pack id + version range（SemVer 扩展风格，参考 Fabric Loader 版本范围语义）；支持可选依赖、冲突声明、lockfile（记录解析到的精确版本/哈希）。
- 依赖解析顺序：规范化 ID → 版本范围匹配 → 能力协商 → 信任/签名检查 → 循环依赖/冲突检测 → 生成 lock/plan；失败给结构化诊断（缺哪个包/版本/能力/环）。
- 依赖必须按内容语义区分：硬依赖（必需）vs 可选增强（缺失时输出 Loss Report/降级）；禁止依赖未声明的隐式全局状态。

## 6. 迁移声明与 Loss Report

### 6.1 迁移条目
```json
{
  "id": "migration.1.1_to_1.2",
  "from": { "pack": "wonder.example.mecha_dragon", "schemaVersion": "1.1" },
  "to": { "schemaVersion": "1.2" },
  "steps": [
    { "op": "mapField", "path": "/components/health", "to": "/components/vitality" },
    { "op": "script", "entry": "migrations/rename_health.wasm", "requires": { "script.wasm": ">=1" } }
  ],
  "lossless": true
}
```
- 迁移操作可以是声明式映射或受限脚本（脚本同样受能力/权限/沙箱约束）；迁移失败必须回滚/保留旧版本/备份额。
- 迁移要有前置条件/校验；执行前备份/快照；迁移后验证（tests/schema/资源哈希）。

### 6.2 Loss Report（强制格式概念）
```json
{
  "pack": "wonder.example.mecha_dragon@1.2.0",
  "target": { "runtimeApi": "0.2", "capabilities": { "render.skeleton_animation": true, "physics.native": false } },
  "result": "convertible",
  "missingCapabilities": ["physics.native"],
  "missingDependencies": [],
  "effects": [
    { "kind": "behavior", "id": "mecha_dragon.walk", "impact": "degraded", "detail": "将使用简单移动替代原生物理步进" },
    { "kind": "engine", "id": "cloth_wing", "impact": "lost", "detail": "目标环境不支持布料物理，翅膀将静态显示" }
  ],
  "options": ["cancel", "import-converted", "install-missing-capability"],
  "requiresUserConfirm": true
}
```
- 目标缺能力/依赖/VM/引擎扩展时，必须展示/保存 Loss Report；用户可取消/确认转换；不允许静默丢弃。

## 7. 完整性、哈希、签名与许可证

- **哈希**：内容/Pack 文件哈希（SHA-256 等）；交付/下载/解包后校验；manifest 需定义规范化规则/包含范围（避免自引用问题）；资源缓存用内容寻址。
- **签名**：发布者/官方签名（detached signature 或内嵌）；信任等级与签名分离（自签不等于官方）；服务器管理员可要求签名/白名单/哈希固定。
- **许可证**：SPDX/自定义 + 许可证文件路径；分享/服务器安装/商用限制可查；社区生态治理后续定义。
- **完整性错误**：哈希/签名/结构/资源校验失败 → 拒绝加载/激活，给结构化诊断；不覆盖已激活版本；记录来源。

## 8. Pack 生命周期与校验流程（与 Runtime/Loader 对齐）

1. **发现/识别**：Loader 扫描 Pack 文件/目录；检查 manifest 基本结构/Pack 格式版本。
2. **校验**：路径安全/大小/压缩炸弹/哈希/签名/资源格式（PNG/模型/动画/脚本声明的能力）/schema/权限字段。
3. **依赖解析**：Pack 依赖 + lockfile/版本范围；缺失/冲突/循环检测。
4. **能力协商**：环境能力清单 vs required/optional；产出兼容结果/Loss Report。
5. **准备**：资源转换/缓存/编译脚本（沙箱/隔离）/加载扩展模块（信任检查/隔离）；失败清理临时状态。
6. **暂存/激活**：不可变 revision；服务端权威激活；客户端同步/ACK/资源重载；失败保留旧版/回滚。
7. **运行/退役/删除**：引用计数/依赖检查；退役归档不破坏旧世界；缺内容占位/隔离。

## 9. 对 AI 生成 Pack 的要求

- AI 生成 Pack 必须通过同一套校验/能力协商/迁移/信任流程，不允许绕过；默认 T4 信任等级（隔离执行/最小权限/用户或管理员确认）。
- 生成内容必须给出可复现清单/哈希/依赖/能力/权限/Loss Report（当目标不兼容）；测试/验证结果写入 Pack/发布记录。
- 不可把「写入 JSON 即可」当作完成：新类型/行为/引擎能力必须走对应扩展/Provider/类型注册机制，并在 V1/V6 验收中验证。

## 10. 待定/待验证事项

- [待核] JSON schema 的最终字段名/版本/校验库；二进制/资源格式（模型/动画/材质/脚本/wasm）细节与加载器接口。
- [待核] 类型/组件/行为/扩展模块的规范 ID 语法与命名空间治理；跨 Pack 引用/覆盖/冲突规则。
- [待核] 脚本 VM 模块的打包/接口/沙箱/签名；行为语义可跨 Runtime 迁移的范围（哪些 DSL/状态机可移植）。
- [待核] 签名/信任/仓库/分发/社区治理/许可证策略；是否需要集中注册表/镜像。
- [待核] Host Binding 具体映射格式（MC Block/Item/Entity/组件/资源路径）与多宿主扩展（未来非 MC 宿主可另加 host/）。
- [待核] 与 MC 原版数据包/资源包格式的互操作/转换边界（哪些直接复用、哪些需包装/转换）。
- [待核] 迁移脚本的沙箱/幂等/回滚语义与性能（大世界/大 Pack 备份/迁移耗时）。
