# 依赖审计与跨仓库接口设计

## 1. 审计范围与证据边界

2026-12-03 从 GitHub 实际克隆并读取仓库。渲染器与素材库均可访问，未修改其检出文件。director 是无提交的空仓库，本轮在此建立 D0 设计。

| 仓库与位置 | 固定 commit | 实际状态 |
| --- | --- | --- |
| renderer main | `35485502eeb3ed4774943bd4afc42a47f9f8cb5a` | P0 已合并，包含真实横竖屏证据 |
| renderer PR #3 / p1/general-runtime | `d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e` | P1 基础执行器待审，设计对接候选 |
| assets main | `65227c995bab71ad8a8e67123eb1252dfc02c622` | 只有 README，其指向的 registry/docs/scripts 尚不在 main |
| assets PR #1 / feat/illustrated-asset-library | `83d6e63fd5f96545370b49514e70a94ba85a0189` | 8 项实验资产及 0.1.0 索引/manifest，待审 |

渲染器 P1 报告的独立消费运行固定的是 renderer `c9c7f7143a4f9561728b537f050eab734a5108a9`，并非上述 PR 最新头。报告声明后续提交核对运行时 JS 哈希。本项目后续依赖候选采用已检查的 PR 头，进入 D2 时必须重新安装和验证该精确版本，不能直接继承旧消费报告的通过状态。[P1 报告](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/docs/p1-results.md)

本轮执行了 Git 读取、目录树与源码/Schema/证据报告审阅。未安装或执行依赖测试，未运行跨仓库编译、渲染或视频审片。下表中的实测成绩来自依赖仓库随提交保存的报告，属于上游证据。

## 2. 架构、P0/P1 现状

renderer 架构将严格协议、资产解析、纯函数编译求值与 React/SVG/Remotion 输出分层。完整路线 P0 技术验证、P1 场景图与时间线、P2 媒体、P3 人物接触、P4 连续转场与分段、P5 发布。P0 报告记录横竖屏各 120 帧、乱序求值、SVG/Lottie 定位、技术 IK 与握持夹具，不能扩大成 P1 通用动作支持。[架构](https://github.com/ridtaikong-create/mg-renderer/blob/35485502eeb3ed4774943bd4afc42a47f9f8cb5a/docs/architecture.md) [实施计划](https://github.com/ridtaikong-create/mg-renderer/blob/35485502eeb3ed4774943bd4afc42a47f9f8cb5a/docs/implementation-plan.md) [P0 结果](https://github.com/ridtaikong-create/mg-renderer/blob/35485502eeb3ed4774943bd4afc42a47f9f8cb5a/docs/p0-results.md)

P1 报告保存了 30 项测试、A/B 调度像素对照、真实横竖屏和固定 Git 消费产物。源码有 CLI/SDK、TypeBox 类型及生成 Schema，P1 尚在开放 PR。早期 `docs/protocol.md` 的 `0.1.0-draft.1` 是完整引擎规划，当前可执行协议为 P1 `1.0.0` 子集，字段形状有实质差异。[P1 结果](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/docs/p1-results.md) [类型源](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/packages/schema.ts)

| 能力 | P1 源码实际边界 | 导演对接决定 |
| --- | --- | --- |
| 对象 | group、rect、asset、text | 不输出草案 character/phone/furniture 类型 |
| 相机 | center、zoom、rotation 和数值轨道 | 景别计算落实数值，无 fitBounds/follow 承诺 |
| 时间线 | linear/step，整数 fps 1–120 | 所有区间绝对整数帧、半开 |
| 状态 | asset 的 view/pose，事件仅 `/state/view` | 不输出通用 state.set 或消息事件 |
| 动作 | 骨骼旋转，精确 fps/时长 | 无自动伸缩、混合、循环或 rig 重定向 |
| 写入 | 一个属性全项目只允许一条轨道 | 即便不同时段的动作也须检查属性冲突 |
| 绑定 | attach + snap，显式 offset | 不输出 keepWorld、IK 或自然释放承诺 |
| 镜头 | from/to/cameraId，连续覆盖全片 | 无 visibility/transition 字段 |
| 文字 | text 仅 screen 空间，固定 OTF | 动态世界道具文字与聊天裁切未接通 |
| 媒体 | 根 Schema 无 audio/subtitles | 完整声画生产等 P2 对接，不能向 JSON 塞字段 |
| 资产 | PNG/SVG/OTF，图集与标准包 | P0 Lottie 不能直接用于 P1 通用资产 |

以上结论核对了 Schema、编译器与 CLI。编译器还拒绝未知视图、非法轨道路径、资产锚点重名、父图环、绑定多 owner 及 source transform 与绑定争夺。director 预检复用公开验证器，并补充自身叙事/状态检查。[编译器](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/packages/compiler.ts) [CLI](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/packages/cli.ts)

## 3. 素材实际协议与差异

assets PR 提供 `registry/index.json` 的 `protocolVersion: 0.1.0` 与 `assets[]`。每项有 id/name/category/tags/preview/status/manifest，view 等细节需继续读取 manifest。资产文件包括人物图集、公园 PNG、SVG 日光。索引 8 项分别为男女组装实验、男女 separated kit、公园、日光、长椅及空白手机，均 experimental。[实际索引](https://github.com/ridtaikong-create/mg-assets/blob/83d6e63fd5f96545370b49514e70a94ba85a0189/registry/index.json)

| 源库字段 | 源库语义 | renderer 1.0.0 对接 |
| --- | --- | --- |
| manifest id/version | 单资产身份 | 转换后 packageId/entryId/包 version |
| layers.path/sourceRect | 图集裁片 | files 映射及 layer.fileId/sourceRect |
| parent/position/pivot/scale/z | 图鉴局部层关系 | 显式关节 frame 与叶图层 transform，不能机械复制 |
| anchors.layer/position | 图层局部锚点或根锚点 | boneId/position/rotation，记录坐标转换 |
| view | 单一真实视角 | views[]，不凭空增加 front/left/back |
| animation | 秒、层旋转 | 精确帧动作，源动作转换名为 source-arm-study |
| states/compatibleAssets | 制作侧状态及搭配 | 保留元数据，不能当执行能力 |
| contentSlots | bounds/allowedContent/maxLength | P1 转换器未编译为聊天组件，记录缺口 |
| license/publicDistribution | pending | 技术测试与最终公开交付分别设门槛 |

男主为 `char.male.olive.3q`，有 three-quarter 视角、phone-grip 锚点及前臂旋转实验。手与前臂、鞋与小腿合并，未确认骨长。手机 `prop.phone.blank` 有 hand-grip 锚点及 screen 槽，槽 bounds 为 `[138,155,110,204]`，maxLength 为 120。这是源库声明，不能证明世界文字、逐条消息、撤回或输入状态可执行。女性图鉴有平静/低落预览，P1 转换器不把源 states 自动映射为通用表情事件。[资产协议](https://github.com/ridtaikong-create/mg-assets/blob/83d6e63fd5f96545370b49514e70a94ba85a0189/docs/protocol.md) [男主](https://github.com/ridtaikong-create/mg-assets/blob/83d6e63fd5f96545370b49514e70a94ba85a0189/registry/male.asset.json) [手机](https://github.com/ridtaikong-create/mg-assets/blob/83d6e63fd5f96545370b49514e70a94ba85a0189/registry/prop.phone.blank.asset.json)

renderer 已有 `import-assets` 旧格式转换器。它核对源 HEAD 与文件哈希，保留图集、锚点和动作，骨长缺失保持 null，缺少装配数据的多层 kit 拒绝转换。转换器生成 manifest、assets.lock.json、conversion-report.json 并复制授权记录。contentSlots、rendererCapabilities 与 states 未进入运行协议。长期由 assets 直接发布标准 1.0.0 包，导演保留检索索引和转换报告，不另造执行资产格式。[资产兼容约定](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/docs/asset-contract-v1.md) [转换器](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/packages/legacy-assets.ts)

## 4. 导演适配器契约

以下名称是拟议 director 内部接口。

- `loadDependencyProfile(lock)` 返回精确版本、Schema 路径、原始 capabilities 输出、约束和验证证据。
- `searchAssets(query, profile)` 返回真实 ID、来源 manifest、满足/不满足的条件、授权与美术状态。
- `compileDirector(ir, profile)` 返回目标 document、资源锁、source-map、能力缺口及所需审片帧。
- `preflight(document, packs, lock)` 调用锁定 renderer 公共验证入口，保留原始退出状态和诊断。
- `render(jobRevision)` 调用公开 renderer API/CLI，返回实际产物、来源与失败阶段。

P1 capabilities 的实际返回包含 protocolVersion/assetFormatVersion/stage/supported/limits。supported 是字符串数组，使用 `scene.parent-transform`、`timeline.linear-step` 等 ID，尚无完整 status/version/schemaRef/evidence 条目。director 将原始输出与精确 commit 的限制说明一起归一化为内部能力摘要，缺失证据标 unknown，不能自行提升为 verified。完整注册表由 renderer 后续提供。

P1 SDK 实际导出 compile、evaluateFrame、loadAssetPack、assertManifest、renderProject、prepareProject、RendererError、importLegacyAssets 和相关类型，未导出架构草案中的统一 capabilities/render 函数。首版 adapter 优先 CLI 隔离接口变化，SDK 仅用于已确认签名的帧状态检查。[SDK](https://github.com/ridtaikong-create/mg-renderer/blob/d7c5c7bc18b1e9c97db550ea8d9c240ba116b74e/packages/index.ts)

### P1 编译的明确映射

| IR | 目标字段 | 拒绝条件 |
| --- | --- | --- |
| outputProfile | composition，fps 为整数 | 把草案有理数 fps 写入 P1 |
| entityInstances | objects 的 asset/group/rect/text | 缺真实 entry、视图、字体或 props |
| camera/layout | cameras 与数值 tracks | 只有景别标签或未知路径 |
| rotation/transform events | tracks/actions | 重复写入、时长不匹配 |
| view event | events `/state/view` | 表情/手机消息/文字更新 |
| supported owner interval | bindings attach/snap | keepWorld/IK 或无法解释的边界跳变 |
| shot ranges | shots from/to/cameraId | 空档、重叠、未支持转场 |
| analysis/requires/text-role | 保留 IR/source-map sidecar | 不能作为额外根字段注入 P1 |
| audio/subtitle timeline | 独立 sidecar，等待媒体适配 | 不得声称已完成带音频正式输出 |

编译按目标 Schema 严格白名单输出，既不删除未知字段来制造通过，也不把失败仅作为 warning。错误 sidecar 至少包含 code、phase、IR path、目标 JSON path、shot/entity/frame、期望能力、实际能力、source commit 与可恢复建议。P1 CLI 失败码为 1，错误 JSON 在 stderr。未来更细退出码只能在新 profile 确认后使用。

### 已存在的命令形态

下列命令来自 P1 源码，供 D2 对接验证使用，本轮未执行。目录由 job resolver 生成，均相对导演工作目录。

```sh
node vendor/renderer/dist/cli.js capabilities
node vendor/renderer/dist/cli.js import-assets vendor/assets --commit 83d6e63fd5f96545370b49514e70a94ba85a0189 --manifest registry/male.asset.json --manifest registry/prop.phone.blank.asset.json --out jobs/J/asset-pack
node vendor/renderer/dist/cli.js validate jobs/J/render.json --asset-pack jobs/J/asset-pack --lock jobs/J/asset-pack/assets.lock.json
node vendor/renderer/dist/cli.js inspect jobs/J/render.json --asset-pack jobs/J/asset-pack --lock jobs/J/asset-pack/assets.lock.json --frame 30 --out jobs/J/frame-state.json
node vendor/renderer/dist/cli.js render jobs/J/render.json --asset-pack jobs/J/asset-pack --lock jobs/J/asset-pack/assets.lock.json --out jobs/J/render-output
```

CLI render 的 out 是目录，不能按草案传 MP4 文件。多包使用重复 --asset-pack 和组合锁，字体必须单独解析真实 fontPackage/fontFile。render-output 的具体文件名由适配器读取该版本结果决定。

## 5. 固定 Git 依赖与云端安装方案

D2 建立 `dependencies.lock.json`，至少记录 repository、完整 commit、reviewState、protocol/schema hash、package-lock hash、运行时版本、平台、浏览器/字体/编码器版本。上述 PR commit 是候选测试基线，合并与正式发布后通过单独兼容 PR 更新锁，不使用浮动 main、latest 或范围版本。

依赖安装在本仓库 `vendor/renderer` 和 `vendor/assets` 的忽略目录。安装器先检查已有目录和用户修改，在独立 staging 目录 clone/fetch 并核对完整 SHA，使用 renderer 自带锁文件执行 npm ci（含其 prepare/build）。按精确版本准备 Chromium、FFmpeg、字体，再预检并原子提交安装清单。失败保留旧有效版本，不覆盖未知工作目录。缓存按锁哈希区分。所有资源在渲染前落到本任务本地，渲染时禁止隐式下载。

云端初始化脚本未来执行上述流程，start_skill 保存从项目根恢复 job 和验证依赖的步骤。只打开 mg-director 即可重建依赖、检索、设计和渲染，不依赖另一个 Codex 任务。本轮没有实现安装器或保存未经执行验证的初始化脚本。

不能访问依赖时，先测试具体 Git HTTPS 读取并区分权限、网络和不存在的 ref。缺授权时在 Codex GitHub 连接中加入对应仓库，缺域名时配置所需 GitHub/包仓库下载域名并重试。另可由维护者提供固定 SHA 对应归档及校验清单。只有本地 mock 时标记 mock-only，不进入联调通过状态。

## 6. 需要跨仓库协调的下一份契约

renderer 后续需明确手机消息模型及滚动裁切、世界空间文字、表情/动作接触、媒体/字幕映射、连续转场、完整能力自省与错误输出。assets 需提供正式分层人物、视角、骨长和手掌锚点、内容槽与字体规则、授权与签核。各项均以新版本及正反例/真实画面证据交付。director 在协议冻结前可保持独立 IR 测试，但正式编译只能使用实际安装版本支持的子集。
