# UE5 功能架构与接口约定

[手册](README.md) · [Aura 对照](aura-study.md) · [参数](tuning.md) · [验收](verification.md)

## 规则之间如何配合

下图的箭头表示信息流。入场规则只报告就绪，目标规则提供激振状态和必达点。新增毒圈时，沿用已有的环境伤害入口。

```mermaid
flowchart TD
    Mode["模式定义"] --> Run["单局流程"]
    Mode --> Entry["地面或空降"]
    Entry -->|就绪| Run
    Run --> Objective["回收目标"]
    Run --> Director["增援导演"]
    Run --> Zone["可选毒圈"]
    Objective -->|激振状态| Director
    Objective -->|必达路线| Zone
    Director --> Enemies["敌人"]
    Enemies --> Combat["战斗结算"]
    Zone -->|环境伤害| Combat
    Skills["角色技能"] --> Combat
    Combat -->|命中与击杀| Items["道具与奖励"]
    Combat -->|守卫死亡| Objective
    Objective -->|交付奖励| Items
    Items -->|属性与触发| Skills
```

## 1. 先把所有权放对

单人也从权威入口修改局内状态。第一版只建一个游戏模块，把下表当作职责划分。只有独立复用或编译依赖需要时才拆插件。`RF` 是项目类名前缀。建议的最小结构如下。

| 对象 / 生命周期 | 写入职责 | 读取与限制 |
| --- | --- | --- |
| `URFGameInstanceSubsystem` / 游戏进程 | 主菜单选择、档案读写、一次性的跨图值快照、最后结算副本 | 不缓存旧 World、Actor、ASC 或委托，不作为联网共享真值 |
| `ARFGameMode` + `URFRunComponent` / 当前世界权威端 | 校验模式、生成 RunId、驱动阶段和局内时钟、仲裁终局、调用切图 | 所有状态迁移由此收口，客户端只发意图 |
| `ARFGameState` / 当前世界 | 接收并公开 `FRunView`、目标、压力、圈和守卫摘要 | HUD 读快照和变更通知，单人和联机使用同一读法 |
| `ARFPlayerState` / 玩家 | 持有 ASC、AttributeSet、`URFInventoryComponent`、个人零件、待选奖励 | Pawn 重建时重新关联。单人切图按值恢复，不能假定对象仍在 |
| `ARFCharacter` / 一具角色 | 身体、相机挂点、动画、移动、受击碰撞、交互候选 | Avatar 改变时解绑，不能在此存整局道具 |
| `ARFPlayerController` / 控制权 | Enhanced Input、瞄准意图、菜单焦点、转发购买与选择 | 不自行发奖、宣判死亡或决定命中 |
| `ARFEnemy` + AIController / 一名敌人 | 敌方 ASC、属性、行为树、目标、死亡门闩 | 用注册表报告生成/回收，不改全局预算 |
| `URFDirectorComponent`、`URFObjectiveComponent` / 区域 | 分别管增援预算、样本与守卫目标。挂在 GameMode 或其持有的规则对象上 | 通过接口请求点位和生成，不互相覆写状态 |
| `URFSiteRegistrySubsystem` / World | 注册可用出生、交互、导航、保底点与威胁对象 | 按稳定 SiteId 查询，销毁时反注册 |
| `URFHUDController` + UMG / 本地玩家 | 订阅、格式化、显示、转交命令 | 不推进计时和规则。特效用 GameplayCue 或本地表现事件 |

ASC 指 Ability System Component，GA 是一次可执行的能力，GE 描述属性与状态效果。持续值放在可查询状态中，瞬时事件只用于通知。掉线重建或晚创建的 UI 必须能靠快照恢复。

## 2. 规则如何组合

`URFModeDefinition` 是只读主数据资产，引用角色池、区域序列、目标策略、刷怪表、道具池、入场策略和可选环境规则。每次开局根据定义生成新的运行时对象，资产中不写本局层数、随机状态或计时器。

| 字段 | 基础配置 | 可替换项 | 最小接口 |
| --- | --- | --- | --- |
| `EntryPolicy` | `GroundStart` | `AirDrop` | `BeginEntry(context) → EntryReady(player, safeSite)` |
| `ObjectivePolicy` | `SampleReturn` | 其他任务策略 | `BeginStage / TryInteract / GetRequiredSites / GetOutcome / Stop` |
| `HazardRules[]` | 空 | `StormZone` | `Start / AdvanceTo(time) / AllowsSite / Stop` |
| `SpawnPolicy` | `BudgetDirector` | 脚本波次、测试空场 | `SetPressure / AdvanceTo / Suspend / Stop` |
| `RewardPool` | `FieldPool` | 特殊模式道具池 | `RollOffer(context) / TryCommit(offer, choice)` |

基础版先写具体组件加小接口，扩展出现第二个实现时再抽共性。无需为每种道具新建子系统。空策略、缺失关键资源或互斥的入场策略在加载前报错。可选环境规则未启用时不创建 Actor、不绑委托、不启动计时器。

**依赖方向**　输入和 UI 调用命令接口，权威组件验证、更新数据并发布结果，表现层读取结果。战斗只认识伤害请求和阵营，完全无需知道毒圈的半径。目标策略发布必达点供毒圈筛选。入场策略只报告落地，不直接启动刷怪。

## 3. 共用数据与事件

| 结构 | 最少字段 | 不变量 |
| --- | --- | --- |
| `FRunContext` | RunId、Seed、RulesVersion、ModeId、StageIndex、Epoch、ActiveSeconds | 重试生成新 RunId，区域从 0 编号，Epoch 随重建递增 |
| `FRunView` | Phase、StageIndex、StageCount、ActiveSeconds、Threat、ObjectiveView、Revision | 只接受当前局与代次，Revision 单调递增 |
| `FInteractionRequest` | RequestId、PlayerId、SiteId、ActionTag、ExpectedRevision | 身份从控制权解析，费用和结果由权威端查表 |
| `FDamageRequest` | RunId、StageIndex、RootId、HitId、SourceId、TargetId、SourceTag、Base、Depth | 同目标同一 HitId 只处理一次，环境可无角色来源 |
| `FCombatResult` | HitId、RootId、InstigatorId、TargetId、实际损失、暴击、致死、来源、Depth | 在扣血完成后生成，0 伤害不产生有效命中 |
| `FOffer` | OfferId、OwnerId、SourceId、OptionIds、Price、State | 单人同时最多一个待选，选项在提交前冻结 |
| `FStageTransfer` | RunContext、下一张图、每人生命/角色/零件/层数/冷却剩余/统计、已消耗标记 | 只含值与稳定 ID，一次恢复。详见 [F01](features/01-run.md) |

命令返回 `Accepted / AlreadyApplied / WrongPhase / OutOfRange / Insufficient / InvalidData / Busy` 等可显示的结果。重复请求返回原结果，不再产生副作用。进入下一代时丢弃旧异步回调。幂等记录按局或区域清理，连续命中只保留活跃攻击及其短期去重窗口。

### 两条需要优先验证的调用路径

1. `Input.Skill.Primary` → ASC 找到技能 → GA 校验并提交 → 生成命中请求 → GE / ExecCalc → AttributeSet 消费 IncomingDamage → 记录实际损失和死亡 → 按顺序派发命中、击杀、目标事件 → HUD 和道具响应。二次效果排队，不在属性回调内递归触发。
2. 交互请求 → 权威校验距离、视线、阶段与资源 → 预检可用选项 → 原子写入零件和 Offer → UI 提交选项 → 库存更新层数和效果 → 关闭 Offer → UI 重读。任何阶段失败都保留可重试状态。

| 事件 / 状态 | 唯一发布者 | 订阅者 |
| --- | --- | --- |
| `Event.Run.PhaseChanged` | Run | 输入、导演、环境、HUD |
| `Event.Combat.HitResolved` / `Event.Combat.Killed` | 战斗结算 | 道具、奖励、目标、统计 |
| `Event.Objective.Changed` | 目标策略 | 导演、圈、HUD |
| `Event.Reward.Offered` / `Event.Item.Changed` | 奖励服务 / 库存 | 选择界面、属性视图、统计 |
| `State.Entry.Airborne` / `State.Control.Stunned` / `State.Life.Dead` | 入场 / 状态 GE / 死亡处理 | 技能阻断、输入、AI、HUD |

本地委托用于同进程通知。Gameplay Tag 只提供标识，委托广播没有自动联网能力。合作时用复制状态与 OnRep 恢复视图，按需使用受控 RPC。对同一变更只发一次本地展示事件。

## 4. 资产、目录与校验

建议 `Source/RainfallLike/` 下按 `Run、Character、AbilitySystem、AI、World、Objective、Rewards、UI、Profile、Tests` 分目录。`Content/RainfallLike/` 下按相同领域存内容，另设 `Maps/Tests`。C++ 负责规则、公式、存取、校验与自动化，蓝图负责资产组合、动画、提示、场景点位和特效。

| 定义 | 关键字段 | 阻止启动的错误 |
| --- | --- | --- |
| Mode / Stage | ID、地图软引用、点位组、目标数、规则组合、后备布局 | 空地图、目标过多、无保底点 |
| Character / SkillSet | PawnClass、属性初值、InputTag → GA、冷却标签、图标 | 未授权槽、同一槽重复、冷却冲突 |
| Enemy / Encounter | Pawn、行为树、费用、权重、解锁时间、上限、属性曲线 | 费用非正、可用池为空、无可负担条目 |
| Item / Pool | ItemId、类别、权重、MaxStacks、效果类型、参数、描述 | ID 重复、无行为、权重非法、池无保底 |
| Zone / Drop | 阶段参数、锚点、出生和安全候选 | 半径或时间非法、无合法着陆面且无后备 |

稳定内容 ID 与资产显示名分离，改名保留迁移表。用 Asset Manager 管发现和预加载，启动前校验软引用在打包版可解析。首版角色和当前区域的战斗资源在进入 Active 前准备好。缺装饰资源可替代，缺规则资源回菜单并显示具体 ID。调试日志至少带 RunId、StageIndex、Epoch、Seed、规则版本和动作 ID。

## 5. 复用能否成立的验收

- 复制角色定义，换一个现有 GA 和图标，输入路由、HUD、关卡蓝图没有改动即可使用。
- 按 [F10](features/10-items.md) 加一件沿用已有行为的道具，只增加定义和池条目。全新行为只加独立处理器与测试。
- 改 Stage 列表、换出生策略、增删环境规则可分别生效。关闭扩展后基础模式同种子布局与奖励记录一致。
- 反复从测试图切入第二张图，旧回调不发奖，角色没有双份属性，计时与 HUD 订阅各只有一份。
