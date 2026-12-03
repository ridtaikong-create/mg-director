# 导演中间数据设计

## 1. 契约与基本类型

拟议 `director-ir/0.1.0-design`，仅供 D0 评审。D1–D2 再实现 JSON Schema 2020-12、类型、正反例与迁移器。本文件示例均为中间数据，不是可直接执行的 renderer JSON。

数据分为输入、语义、叙事、连续性、镜头、事件、质量和编译产物。允许按阶段存为独立 JSON，根 manifest 引用精确 revision 与 SHA-256。根固定字段如下，必需集合即便为空也显式提供，未知字段拒绝。

| 字段 | 类型及语义 |
| --- | --- |
| irVersion | 精确字符串 |
| projectId/jobId/revision | 非空 ID，revision 为正整数 |
| mode | test 或 production |
| inputRef/dependencyProfileRef | 带相对路径、sha256、版本的不可变引用 |
| understanding | 全文理解对象 |
| narrative | 全片叙事设计对象 |
| entities/spaces/instances | 实体、空间、实例数组 |
| alignmentRef | 独立对齐数据引用，未完成时 null 并记录阻塞 |
| semanticTiming | 语义与对齐的多对多关联数组 |
| shots/events/propContents/texts | 镜头、事件、道具内容与文字数组 |
| continuity | 初始状态、转变及快照校验记录 |
| repetition | 视觉特征、相似项与有意重复原因 |
| capabilityGaps | 能力缺口数组 |
| quality | 自动与视觉审阅记录 |
| compilation | 未编译时 null，否则目标协议/文件/hash/source-map/诊断 |

通用 `Ref` 为 `{id, revision, path, sha256}`，路径以 job 或声明的包根为基准，不允许越界。`SourceSpan` 为 `{documentId, startChar, endChar}`，以原始文本 Unicode code point 的半开区间计数。识别或规范化文本需保存到原文的 offset map，避免中文符号修订后错位。

`FrameRange` 为 `{from,to}`，项目绝对整数帧且 `0 <= from < to <= durationFrames`。源音频时间保持整数 sample，字幕对齐保留 sample 范围及置信度。帧换算按 profile 的 fps 做一次明确舍入，记录最大误差和舍入策略。字幕开始向下、结束向上取整后复查冲突，剪辑事件按最近帧取整，依赖次序相同帧冲突必须重新调度。P1 只允许整数 fps，IR 将来可支持有理 fps，但目标适配时强制匹配。

## 2. 全文理解与全片叙事

`understanding` 包含 thesis、audience、claims、semanticUnits、characters、relationships、mechanisms、emotionArc、causalEdges、callbacks 和 uncertainties。

| 子结构 | 主要字段 |
| --- | --- |
| claim | id、statement、sourceSpans、evidenceType（explicit/inferred）、confidence |
| semanticUnit | id、sourceSpans[]、role、meaning、claimIds、characterIds、mechanismIds |
| relationship | id、participants、direction、desire、tension、change、sourceSpans |
| mechanism | id、trigger、interpretation、feeling、behavior、consequence、sourceSpans、uncertainty |
| emotion point | semanticUnitIds、entityId、emotion、intensity、cause、evidence |
| causal edge | fromId、toId、relation、evidence |
| callback | setupIds、payoffIds、meaning |

confidence 是审阅线索，不能代替原文证据。每项创作推断显式带依据，不把心理机制全部硬归为预置类别。

`narrative` 包含 visualThesis、chosenApproach、alternatives、beats、characterArcs、motifs、rhythm 和 endingPayoff。beat 字段为 id、semanticUnitIds[]、dramaticPurpose、visualEvidence、entityIds、spaceId、intendedChange、audioAnchors[]。一个 beat 可以由多个镜头承载。alternatives 保存方案及取舍，不保存完整场景模板。

`semanticTiming[]` 关联 semanticUnitIds、alignmentTokenIds、beatIds、shotIds 和 anchorRanges。所有这些关系均可多对多。字幕 cues 使用自己的 IDs 和样式，不能作为 semanticUnits 的默认切分来源。

## 3. 身份、空间与资产实例

- entity 描述剧情身份，含 id、kind（person/prop）、role、appearanceContinuity、narrativeFunction 和 sourceEvidence。
- space 描述稳定空间，含 id、coordinateConvention、floor/interactionRegions、furnitureLayout、axis、lightingIntent。floor 等是规划数据，只有目标支持时才编译成执行约束。
- instance 把 entity 与资产连接，含 id、entityId、spaceId、assetSelection、initialTransform、lifetime、initialState、anchorsUsed。assetSelection 包含源 repo/commit、manifest/path/hash、id/version、converted package/entry、view、rig/version、artwork/license 状态及选择理由。

同一实体可以在回忆中有单独 appearance variant，但重要物件的逻辑 ID 保持，渲染实例分叉必须记录原因和相互映射。服装变化需有时间上下文。空间布局不随切镜重新随机生成。

检索结果与最终选择分开。`assetQuery` 包含 visualTask、semanticIntent、requiredView、requiredActions、anchors、style、perspective、contentSlots、licensePolicy、mode。候选保存 hardFailures、softScores、evidence 与 rejectedReason。任何硬约束失败的候选不能因软分高而入选。

## 4. 镜头契约

每个 shot 包含下列必需项。

| 字段 | 类型与要求 |
| --- | --- |
| id/range/beatIds/semanticUnitIds | 稳定引用与时间范围 |
| visualTask | 观众应看懂的具体变化及画面证据 |
| primarySubjectIds/spaceId | 主体与空间引用 |
| framing | 景别、观察角度、焦点、前中后景及 camera 数值方案 |
| staging | 每个实体位置、朝向、视图、表情、视线、动作阶段和遮挡意图 |
| assetInstanceIds/eventIds/textIds | 实际资产、事件与文字引用 |
| lighting | 氛围意图及具体可用实现引用，unsupported 时引用 gap |
| startStateRef/endStateRef | 从全局状态派生的预期快照 |
| transition | 前后镜头关系、轴线、动机、切点和所需能力 |
| readability | 内容区、目标尺寸、可见时段及验收方式 |
| renderRequirements | 所需执行功能、参数、真实资产约束 |
| reviewAssertions | 对应帧窗中可观察的通过条件 |

同一镜头可含多个 camera keyframe 和叙事阶段。全片镜头在最终执行层无缝覆盖，不把 IR 中的转场概念直接写入 P1 不支持字段。观察角度必须与资产真实视图相容，2D 平面旋转不会生成不存在的人物侧面。

## 5. 动作、道具与状态事件

event 为判别联合，公共字段包括 id、type、entityIds、semanticPurpose、sourceSpans、range、preconditions、phases、effect、dependsOn、executionRequirement 和 observableResult。

拟议类型包括 transform、performAction、changeView、changeExpression、ownershipTransfer、propContentChange、cameraMove、textReveal、transition。每种事件拥有单独 payload，程序校验前置状态和依赖 DAG。类型存在于 IR 不意味着某 renderer profile 支持。

`phases` 以 range、actor、target、intendedMotion、contactRequirement 描述准备、接近、接触、持有、释放、结果等实际需要的阶段。无需给所有行为强行套同一动作链。离散 effect 在指定帧起持续，快照是可重建缓存，事件日志是状态来源。

`propContents` 含 id、entityId、kind、provenance、slotId、items、stateEvents、readingIntent。provenance 分 user-provided、quoted-source、dramatized，保留授权/来源引用。情景演绎对话记录 fictional 标志，在首次相关画面或适当片头显示“情景演绎”，同时写入交付说明，避免冒充真实聊天。

聊天 item 包含稳定 messageId、speakerEntityId、text、direction 与 sourceKind。消息事件显式使用 send/reply/typingStart/typingStop/retract/read/unanswered 等 IR 语义，unanswered 必须有合理等待区间。撤回保留消息身份和可读状态，具体如何显示由获支持的 renderer 消息协议决定。不能把状态名直接塞进 P1 event。

清单 item 包含具体问题/目标和完成状态，日历包含日期与变化原因，相框包含记忆来源与叙事联系，能量条包含量纲、变化前后值及“主观感受示意”属性。重要槽位不允许占位线、无意义文本或空白内容冒充完成。

## 6. 示例片段与编译边界

下面是“把他人的暂时沉默解读为自我否定”的虚构导演片段，仅展示结构。所需手机消息能力在当前 P1 不可执行，因此明确阻塞。没有实际输入音频，本轮不伪造时间戳或正式资产选择。

```json
{
  "exampleStatus": "design-fragment",
  "beat": {
    "id": "beat-waiting",
    "visualEvidence": "人物反复查看同一段未获回复的邀请，后来将注意力移回自己的生活",
    "intendedChange": "从把等待等同于被否定，到允许不确定性存在"
  },
  "propContent": {
    "id": "content-invitation",
    "entityId": "phone-protagonist",
    "kind": "chat",
    "provenance": {"sourceKind": "dramatized", "fictional": true},
    "items": [
      {"messageId": "invitation", "speakerEntityId": "protagonist", "text": "周末有空一起散步吗？", "direction": "outgoing"}
    ],
    "readingIntent": "让观众看清邀请具体内容和等待状态"
  },
  "capabilityGap": {
    "code": "PROP_CHAT_RUNTIME_UNAVAILABLE",
    "requiredBehavior": "同一手机中消息出现且跨镜头保留",
    "profile": "renderer-p1-candidate",
    "status": "blocked",
    "alternatives": [
      {"proposal": "用独立屏幕对话文字演绎邀请与等待", "semanticLoss": "失去手机内部状态与手持联动", "decision": "requires-narrative-review"}
    ]
  }
}
```

示例的稳定 phone-protagonist 贯穿全景、查看和生活行为。是否放下手机要由真实接触能力决定。若原文只是讨论疲劳与边界，可以选择生活空间内安排/取消任务的连续行为，另行检索具体清单/日历能力，不能因为都出现“焦虑”便复用同一段手机剧情。

## 7. 连续性、重复与质量数据

continuity 保存 `initialStates`、`stateTransitions`、`snapshots`、`violations`。状态项以 entityId/field/value/frame/context/sourceEventId 定位，空间与道具所有权检查贯穿全片。shot start/end 引用相同事件回放结果，显式时间跳跃记录 exemption 及原因。

repetition 保存每镜计划特征、渲染实测特征、相似邻居、风险分与 intentionalRepeat。quality 每项包括 checkId、kind（automatic/visual）、status（passed/failed/skipped/unrun）、inputRevision、commandOrReviewer、artifactHashes、frameRanges、finding、requiredRevision。mock 检查另有 backend=test 标记，无法通过真实画面 gate。

编译 source-map 将 IR 路径映射至 JSON Pointer 及全局帧窗，例如某个 ownershipTransfer 对应 binding 索引。任何重编译必须重建映射。compilation 记录源 IR 哈希、profile 哈希、adapter 版本、目标 JSON 哈希、asset lock 哈希与 diagnostics。

## 8. 校验顺序与演进

先做引用/ID/范围校验，再做原文证据覆盖和叙事关联、实体/空间连续性、候选资产硬约束、事件前后条件与时序、全片重复、目标能力、正式 Schema 与 renderer compile。语义覆盖不要求每个词都出现在画面，而要求重要论点及因果有明确处理。

新 IR 版本通过显式迁移产生新 revision 与差异报告，不覆写原作业。测试需覆盖旧版输入、未知版本、坏引用、状态冲突和不支持能力。执行协议、资产格式、素材版本、director IR 各自精确锁定，不能仅比较一个统一版本号。
