# 学完 Aura，如何迁移到 RainfallLike

[手册](README.md) · [架构](architecture.md) · [第一批任务](roadmap.md)

学习基线取自 [DruidMech / GameplayAbilitySystem_Aura 的固定提交](https://github.com/DruidMech/GameplayAbilitySystem_Aura/tree/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b)。该提交的 [Aura.uproject](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Aura.uproject) 指向 UE 5.3，并启用了 GameplayAbilities、MotionWarping 和 ModelViewViewModel。先在课程对应版本跑通练习，新工程再选定一个本机可稳定构建的 UE5 小版本。下方 Epic 链接默认展示站点当前版本，使用 API 时切到你的版本核对。

**复用目标**　能在空白测试图独立写出同一条调用链，并说清楚谁持有数据、什么时候释放。按自己项目的需求重写类与内容。课程资源、音效和模型的使用范围另行核对，下面只链接参考代码。

## 1. 逐段对照源码

| 顺序与源码定位 | 在 Aura 中追什么 | 本项目保留与改变 | 验证 |
| --- | --- | --- | --- |
| 01　[AuraPlayerState](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Player/AuraPlayerState.cpp#L12) → [PossessedBy](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Character/AuraCharacter.cpp#L52) / [OnRep_PlayerState](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Character/AuraCharacter.cpp#L99) → [InitAbilityActorInfo](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Character/AuraCharacter.cpp#L328) | 玩家 ASC、属性集归属以及 Owner 与 Avatar 的关系 | PlayerState 持有玩家 ASC。把关联 Pawn、初始授予、绑定 HUD 拆开，避免重生时重复初始化 | 同一玩家换 Pawn 后仍只有一套技能和监听 |
| 02　[SetupInputComponent](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Player/AuraPlayerController.cpp#L268) → [输入标签路由](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AbilitySystem/AuraAbilitySystemComponent.cpp#L78) | 从动作映射到按下、保持和释放 | 复用 InputTag 映射，移除鼠标点击寻路语义。增加准星、横移和菜单上下文 | [F02](features/02-control.md) 贴墙与失焦 |
| 03　[TargetDataUnderMouse](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AbilitySystem/AbilityTasks/TargetDataUnderMouse.cpp#L40) | 从光标取得目标、发送和消费 TargetData | 自写第三人称目标任务。镜头取点，挂点复查遮挡。联机时服务端重验意图 | 矮墙遮挡测试，取消技能后无迟到命中 |
| 04　[AddCharacterAbilities](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AbilitySystem/AuraAbilitySystemComponent.cpp#L52) → [WaitCooldownChange](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AbilitySystem/AsyncTasks/WaitCooldownChange.cpp#L7) | 初始授予、技能与槽位、冷却标签和 GE 监听 | 角色定义给定 4 槽，暂缓升级树。记录授予与监听句柄，换角逐一释放 | [F03](features/03-abilities.md) 调换槽位和冷却回放 |
| 05　[ExecCalc_Damage](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AbilitySystem/ExecCalc/ExecCalc_Damage.cpp#L107) → [HandleIncomingDamage](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AbilitySystem/AuraAttributeSet.cpp#L159) | 捕获属性、消费 IncomingDamage、死亡与经验事件 | 保留计算和落账分工，按直击、回响、敌人、环境四类分流，死亡只发布一次，奖励在外部订阅 | [F04](features/04-combat.md) 过量与重复伤害 |
| 06　[EffectContext 的 NetSerialize](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AuraAbilityTypes.cpp#L4) | 哪些扩展字段需要跨网络传输 | 先用最少的来源与命中信息，本地统计无需全部传输。为新字段做复制与序列化往返测试 | 反序列化后 RootId 和来源一致 |
| 07　[AuraEnemy](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Character/AuraEnemy.cpp#L22) / [BTService_FindNearestPlayer](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AI/BTService_FindNearestPlayer.cpp#L18) / [AuraEnemySpawnVolume](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Actor/AuraEnemySpawnVolume.cpp#L37) | 敌方自身 ASC、行为树与进入区域触发出生 | 保留敌人初始化与黑板。把逐个查找全场目标换为注册表，把触发体生成换为预算调度 | [F05](features/05-enemies.md) 和 [F06](features/06-director.md) |
| 08　[GetLootItems](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/AbilitySystem/Data/LootTiers.cpp#L6) | 遍历掉落项与独立概率抽取 | 改为固定子流、按权重无放回、过滤满层、锁定 Offer。背包层数与触发行为单独管理 | [F09](features/09-rewards.md) 和 [F10](features/10-items.md) |
| 09　[OverlayWidgetController](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/UI/WidgetController/OverlayWidgetController.cpp#L13) | 初始广播、属性变更回调 | 每个面板只选一种数据绑定方案。先用 WidgetController，抽出冷却、目标和道具视图 | [F11](features/11-ui.md) 销毁后重建面板 |
| 10　[SaveWorldState](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Game/AuraGameModeBase.cpp#L78) / [LoadWorldState](https://github.com/DruidMech/GameplayAbilitySystem_Aura/blob/cd631e409fcb7f78f3a6d8bc3a58496a93c8d52b/Source/Aura/Private/Game/AuraGameModeBase.cpp#L135) | 存档数据和世界中 Actor 的恢复流程 | 区分跨图值快照、临时局内状态和个人档案。每次重试重建地图，无需还原上局怪物 | [F01](features/01-run.md) 跨图和 [F12](features/12-profile.md) 重试 |

## 2. 按开发顺序补技术

每行先完成一个小实验，达到右侧标准后就可以带入项目。已有基础的条目可以直接做验收。

| 时机 | 技术与官方资料 | 最小练习与过关标准 |
| --- | --- | --- |
| M0 | [Gameplay Framework](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-framework-in-unreal-engine)、[Enhanced Input](https://dev.epicgames.com/documentation/en-us/unreal-engine/enhanced-input-in-unreal-engine)、[碰撞与检测](https://dev.epicgames.com/documentation/en-us/unreal-engine/collision-in-unreal-engine) | 第三人称模板中实现横移、自由转头、菜单切换和双段瞄准，复现贴墙案例 |
| M1 | [GAS](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-ability-system-for-unreal-engine)、[能力生命周期](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-gameplay-abilities-in-unreal-engine)、[Gameplay Effects](https://dev.epicgames.com/documentation/en-us/unreal-engine/gameplay-effects-for-the-gameplay-ability-system-in-unreal-engine) | 画出一次施放与取消的顺序，在调试图验证冷却、死亡、重生后三者互不重复 |
| M1 | [CharacterMovement 与 Root Motion](https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine)、动画蒙太奇和通知 | 折步通过角色移动任务驱动，途中碰墙和被打断均恢复移动。用动画表现预警，规则有独立结束路径 |
| M1–M2 | [行为树](https://dev.epicgames.com/documentation/en-us/unreal-engine/behavior-trees-in-unreal-engine)、[导航系统](https://dev.epicgames.com/documentation/en-us/unreal-engine/navigation-system-in-unreal-engine)、感知与黑板 | 搭一条断路和一条可绕行路径，让追行体重选路径，测试目标丢失与注销 |
| M2 | [Asset Manager](https://dev.epicgames.com/documentation/en-us/unreal-engine/asset-management-in-unreal-engine)、软引用、[数据校验](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-validation-in-unreal-engine) | 做两个数据资产，故意填重复 ID，编辑器能定位错误。修复后打包版能加载 |
| M2 | [Random Streams](https://dev.epicgames.com/documentation/en-us/unreal-engine/random-streams-in-unreal-engine)、加权抽样、事件队列与交易去重 | 用 100 个种子验证布局、抽取与回退。重复提交 Offer，检查余额和层数 |
| M2–M3 | [SaveGame](https://dev.epicgames.com/documentation/en-us/unreal-engine/saving-and-loading-your-game-in-unreal-engine)、切图与对象生命周期 | 切图只带 ID 和数值。模拟坏档回退，确认道具、计数、订阅不跨局泄漏 |
| 各阶段 | [自动化测试](https://dev.epicgames.com/documentation/en-us/unreal-engine/automation-test-framework-in-unreal-engine)、[Unreal Insights](https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-insights-in-unreal-engine) | 写伤害算例、布局与层数测试。分别抓空场、24 名敌人、连锁触发和切图的性能记录 |
| X1 | 二维向量、插值、圆形边界、材质与 Niagara | 先画调试圆和下一圈，验证跨界与暂停，再接入特效。禁用表现仍正常判定 |
| X2 | 地形检测、空中控制、自定义移动模式 | 同一高度在平地和高台分别开伞，验证离地距离与救援。复杂滑翔再研究 MOVE_Custom |
| X3 | [网络角色、复制与 RPC](https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine)、[多人测试](https://dev.epicgames.com/documentation/en-us/unreal-engine/testing-multiplayer-in-unreal-engine)、GAS 预测 | 两个独立进程抢同一份样本，观察纠正、掉线、换图和超时处理 |

## 3. 可以晚一点学的内容

先做到一张图可玩，再根据测量结果决定是否需要 EQS 选点、PCG 地形生成、MassEntity、大规模对象池或 Game Features 插件。首版用手工点位、导航验证和普通组件即可。联机若已确定为首发目标，应从 M0 同步执行双人冒烟测试，优先检查 ASC、控制权与状态复制。
