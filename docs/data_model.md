***

# 《星杯传说》核心引擎枚举字典 (Enums Dictionary)

**文档说明**：本文档定义了星杯对战引擎（Starcup Engine）中所有的核心状态、类型与阶段枚举。它是前端UI渲染、后端状态机流转、以及事件总线派发的基石。

---

## 1. 基础战斗属性 (Attributes)

游戏中用于判定资源、卡牌归属及角色流派的基础枚举。

### 1.1 阵营类型 (Faction)
| 枚举值 | 标识名    | 描述    |
|:----|:-------|:------|
| `0` | `None` | 未选择阵营 |
| `1` | `Red`  | 红方阵营  |
| `2` | `Blue` | 蓝方阵营  |

### 1.2 星石类型 (Star Stone)
| 枚举值 | 标识名       | 描述                                  |
|:----|:----------|:------------------------------------|
| `0` | `None`    | 无星石/无消耗                             |
| `1` | `Gem`     | 宝石（主动攻击命中后获得，红色星石）                  |
| `2` | `Crystal` | 水晶（应战命中后获得，蓝色星石）                    |
| `3` | `Any`     | 能量/任意星石（通配符：作为技能消耗或发动条件时，指代不限颜色的星石） |

### 1.3 元素属性 (Element)
| 枚举值 | 标识名       | 描述  |
|:----|:----------|:----|
| `0` | `None`    | 无属性 |
| `1` | `Earth`   | 地系  |
| `2` | `Water`   | 水系  |
| `3` | `Fire`    | 火系  |
| `4` | `Wind`    | 风系  |
| `5` | `Thunder` | 雷系  |
| `6` | `Light`   | 光系  |
| `7` | `Dark`    | 暗系  |

### 1.4 命格类型 (Destiny)
| 枚举值 | 标识名     | 描述  |
|:----|:--------|:----|
| `0` | `None`  | 无命格 |
| `1` | `Huan`  | 幻   |
| `2` | `Yong`  | 咏   |
| `3` | `Xue`   | 血   |
| `4` | `Ji`    | 技   |
| `5` | `Sheng` | 圣   |

### 1.5 角色姿态 (Character Orientation)
| 枚举值 | 标识名      | 描述                           |
|:----|:---------|:-----------------------------|
| `0` | `Normal` | 转正（正常状态）                     |
| `1` | `Tapped` | 横置（通常伴随特定形态的开启或某些技能发动后的惩罚状态） |

### 1.6 角色形态 (Character Form)
形态描述横置后进入的状态，部分有名称、部分无。用**可选字符串**表示，由角色/技能配置定义，无需全局枚举。
* `Form *string`：如 `"shadow"`（暗影形态）、`"holy_glory"`（圣煌形态），`nil` 表示无名横置。

### 1.7 专属指示物类型 (Token Type)
用于统一管理各角色特有的专属资源标记。每个角色实体需配置其对应的指示物上限。
| 枚举值 | 标识名 | 描述（对应角色举例） |
|:---|:---|:---|
| `0` | `None` | 无 |
| `1` | `BloodMark` | 鲜血 / 血印（血色剑灵 / 红莲骑士） |
| `2` | `Rune` | 祈祷符文 / 战纹 / 魔纹（祈祷师 / 英灵人形） |
| `3` | `GhostFire` | 鬼火（阴阳师） |
| `4` | `Rebirth` | 重生（苍炎魔女） |
| `5` | `EnergyCharge` | 充能（魔弓） |
| `6` | `Inspiration` | 灵感（吟游诗人） |
| `7` | `Rage` | 怒气（勇者） |
| `8` | `Intellect` | 知性（勇者） |
| `9` | `BattleQi` | 斗气（格斗家） |
| `10` | `Faith` | 信仰（圣弓 / 原初之弓） |
| `11` | `SwordQi` | 剑气（剑帝） |
| `12` | `Zanshin` | 残心（兽灵武士） |
| `13` | `BeastSoul` | 兽魂（兽灵武士） |
| `14` | `SoulYellow` | 黄色灵魂（灵魂术士） |
| `15` | `SoulBlue` | 蓝色灵魂（灵魂术士） |
| `16` | `Petrifaction`| 石化（月之女神） |
| `17` | `Crescent` | 新月（月之女神） |
| `18` | `Pupa` | 蛹（蝶舞者） |
| `19` | `HolyMark` | 圣印（圣殿骑士） |
| `20` | `Judgment` | 裁决 / 审判（圣庭检察士 / 仲裁者） |
| `21` | `Law` | 律法（星坠女巫） |
| `22` | `SpiritSurge` | 灵涌（灵熙之潮） |
| `23` | `Silk` | 丝（女仆长） |
| `24` | `Sacrifice` | 祭（结界师） |
| `25` | `SecretArt` | 秘术（神秘学者） |
| `26` | `Hostility` | 戾气（染污者） |
| `27` | `SilverBullet`| 银制子弹（红衣主教 / 铸律者） |
| `28` | `HolyRelic` | 圣遗物（红衣主教 / 铸律者） |
| `29` | `History` | 史料（记录者） |
| `30` | `Piety` | 虔诚（传教士） |
| `31` | `Atom` | 元子（见习制片） |
| `32` | `Element` | 元素（元素师，用于元素点燃等技能消耗） |

---

## 2. 卡牌与技能定义 (Cards & Skills)

决定技能的触发方式、UI展示层级以及消耗规则。

### 2.1 卡牌类型 (Card Type)
| 枚举值 | 标识名      | 描述                 |
|:----|:---------|:-------------------|
| `0` | `Attack` | 攻击牌（如：水涟斩、暗灭）      |
| `1` | `Magic`  | 法术牌（如：圣光、魔弹、中毒、圣盾） |

### 2.2 技能类别 (Skill Category) - 标明来源与成本
| 枚举值 | 标识名         | 描述                        |
|:----|:------------|:--------------------------|
| `0` | `Normal`    | 一般                        |
| `1` | `Unique`    | 独有技（必须抽到并打出对应的角色专属卡牌才能发动） |
| `2` | `Exclusive` | 专属技（角色专属技能，需搭配专属技能卡发动）    |
| `3` | `Ultimate`  | 大招                        |

### 2.3 技能类型 (Skill Type) - 标明发动机制
| 枚举值 | 标识名        | 描述                                      |
|:----|:-----------|:----------------------------------------|
| `0` | `Passive`  | 被动技（满足特定条件自动触发，无需玩家主动选择）                |
| `1` | `Startup`  | 启动技（仅能在“行动阶段开始时”主动宣告，执行启动技能后后续无法执行特殊行动） |
| `2` | `Magic`    | 法术技（仅能在“行动阶段中”主动宣告，视为执行法术行动）            |
| `3` | `Response` | 响应技（满足触发条件时，弹出窗口供玩家选择是否响应）              |

### 2.4 卡牌场上标记 (Card Field Mark)
当一张基础卡牌被扣置或明置于场上，作为角色的特殊资源时，其原本的 CardType 保持不变，但系统会为其附加 FieldMark 状态，用于技能判定。
| 枚举值 | 标识名 | 描述（对应角色举例） |
|:---|:---|:---|
| `0` | `None` | 无标记（正常手牌或弃牌） |
| `1` | `Cover` | 普通盖牌（通用资源） |
| `2` | `Shadow` | 影（魔剑士 / 女仆长） |
| `3` | `Cocoon` | 茧（蝶舞者） |
| `4` | `SwordSoul` | 剑魂 / 天使之魂 / 恶魔之魂（剑帝） |
| `5` | `Bullet` | 子弹（游击士） |
| `6` | `Blessing` | 祝福（精灵射手） |
| `7` | `DemonForce` | 妖力（灵符师 / 咒符师） |
| `8` | `Barrier` | 结界（结界师） |
| `9` | `WordSpirit` | 言灵（神秘学者） |
| `10` | `Relic` | 遗迹（记录者） |
| `11` | `Prophecy` | 预言（异教徒） |
| `12` | `Tricky` | 捣蛋陷阱（捣蛋萝莉） |
| `13` | `RuneCard` | 卢恩（星坠女巫） |
| `14` | `MagicBottle`| 魔力瓶（猎巫人） |
| `15` | `WindHole` | 风穴（女仆长，放置于对手面前） |
| `16` | `AbsoluteBoundary` | 绝界（结界师，转移或放置于目标角色前） |
| `17` | `EternalMovement` | 永恒乐章（吟游诗人，放置于队友面前） |
| `18` | `SharedFate` | 同生共死（血之巫女，放置于目标角色面前） |
| `19` | `InquisitionCourt` | 异端裁决所（圣庭检察士，游戏初始拥有，可存储治疗） |
| `20` | `CrownOrb` | 王权宝珠（铸律者） |
| `21` | `Chronicle` | 史书（记录者，史料达上限时加入手牌） |
| `22` | `HolyGloryCannon` | 圣煌辉光炮（圣弓/原初之弓，游戏初始拥有） |
| `23` | `PowerBlessing` | 威力赐福（祈祷师，放置于队友面前，攻击命中可移除以发动伤害+2） |
| `24` | `SwiftBlessing` | 迅捷赐福（祈祷师，放置于队友面前，行动结束时移除以发动+1攻击行动） |
| `25` | `SoulLink` | 灵魂链接（灵魂术士，放置于队友面前，伤害转移机制） |
| `26` | `DarkMoon` | 暗月（月之女神，因爆牌而弃置的牌面朝下放置于角色旁） |

### 2.5 目标选择规则 (Target Select Type)
决定技能或卡牌打出时，前端 UI 允许玩家选取的目标范围。
| 枚举值 | 标识名 | 描述 |
| :--- | :--- | :--- |
| `0` | `None` | 无需目标（如：合成、购买、提炼、或者作用于全局/自身的技能） |
| `1` | `Self` | 仅限自己 |
| `2` | `Teammate` | 己方阵营（己方任意角色） |
| `3` | `TeamOther` | 目标队友（除了自己以外的己方任意角色） |
| `4` | `Enemy` | 任意敌方对手 |
| `5` | `EnemyOther` | 敌方除某一目标外任意对手 |
| `6` | `Any` | 场上任意一名角色（敌我皆可） |

### 2.6 基础效果与场地状态 (Status Effects)
放置于角色面前或公共区域，产生持续性限制、增益或判定劫持的对象。
| 枚举值 | 标识名 | 描述 |
|:---|:---|:---|
| `0` | `None` | 无 |
| `1` | `Poison` | 中毒（行动阶段开始前受法术伤害） |
| `2` | `Weakness` | 虚弱（跳过行动或摸3张牌） |
| `3` | `HolyShield` | 圣盾（抵挡一次攻击或魔弹） |
| `4` | `FiveElementsBind` | 五系束缚（封印师专属，跳过下个行动阶段或摸牌取消） |
| `5` | `ElementalSeal` | 元素封印（水/火/地/风/雷之封印，打出/展示对应系别牌时触发3点法术伤害） |

> 注：像 `FiveElementsBind`、`ElementalSeal` 这类“放置后延后触发”的状态，技能节点只负责 `EffectPlaceStatus`；后续结算时点和分支由 `StatusResolveConfig` 驱动。

### 2.6.1 状态延后结算枚举 (Status Resolve)
| 枚举值 | 标识名                                   | 描述                         |
|:----|:--------------------------------------|:---------------------------|
| `0` | `ResolveNone`                         | 无延后结算                      |
| `1` | `ResolveOnHolderNextBeforeAction`     | 在状态持有者“下个行动阶段开始前”触发（如五系束缚） |
| `2` | `ResolveOnHolderCardPlayedOrRevealed` | 在状态持有者打出/展示牌时触发（如元素封印）     |

| 枚举值 | 标识名                 | 描述           |
|:----|:--------------------|:-------------|
| `0` | `ResolveModeAuto`   | 自动结算（无玩家选择）  |
| `1` | `ResolveModeChoice` | 结算时弹窗让玩家选择分支 |

| 枚举值 | 标识名                      | 描述       |
|:----|:-------------------------|:---------|
| `0` | `StatusSystemOpNone`     | 无系统动作    |
| `1` | `SkipCurrentActionPhase` | 跳过当前行动阶段 |

### 2.7 战斗与结算劫持标记 (Combat Intercept Tag)
用于在流水线中作为 Flag 标记，一旦某技能附加了这些 Tag，底层状态机在运转时会自动应用相应的规则，无需为每个技能写死逻辑。

| 枚举值 | 标识名 (Tag)          | 描述        | 适用阶段/作用                                    |
|:----|:-------------------|:----------|:-------------------------------------------|
| `0` | `None`             | 无特殊标记     | -                                          |
| `1` | `Unrespondable`    | 无法应战      | 在 ②命中判定阶段 禁用目标打出应战牌的 UI。                   |
| `2` | `IgnoreHolyShield` | 无视圣盾      | 在 ②命中判定阶段 判定圣盾无效，且不消耗圣盾。                   |
| `3` | `ForceHit`         | 强制命中      | 跳过 ②命中判定阶段 的所有防御判定（包括应战和圣盾）。               |
| `4` | `NoMoraleDrop`     | 不造成士气下降   | 在 ⑥承受伤害阶段，若摸牌导致爆牌，忽略对士气的扣除。                |
| `5` | `ChangeElement`    | 改变攻击系别    | 在 ①发动或 ②应战时 动态覆写 `Combat.Element`。         |
| `6` | `UnhealableDamage` | 伤害无法用治疗抵御 | 在 ④治疗响应阶段 禁用遭受伤害者的治疗抵御操作。                  |
| `7` | `DamageLimitMax`   | 伤害上限限制    | 结算时强制进行 `Math.min(Damage, LimitValue)` 修饰。 |
| `8` | `ReverseDeliver`   | 逆向传递魔弹    | 在 ②判定魔弹时，改变传递方向指针。                         |
| `9` | `IgnoreTargetHoly` | 无视目标圣光抵挡  | 在 ②命中判定阶段，禁用目标打出圣光抵挡。                      |

### 2.8 卡牌可见性枚举(Card Visibility Type)
用于在流水线中作为 Flag 标记，一旦某技能附加了这些 Tag，底层状态机在运转时会自动应用相应的规则，无需为每个技能写死逻辑。

| 枚举值 | 标识名 (Tag)          | 描述    |
|:----|:-------------------|:------|
| `0` | `VisibilityHidden` | 暗置不可见 |
| `1` | `VisibilityPublic` | 可见    |


---

## 3. 联机大厅与网络状态 (Multiplayer & Network)

用于处理多玩家的房间管理、断线重连及AI托管。

### 3.1 房间状态 (Room State)
| 枚举值 | 标识名        | 描述               |
|:----|:-----------|:-----------------|
| `0` | `Waiting`  | 等待中（玩家进出房间，准备阶段） |
| `1` | `Drafting` | 选角中（BP阶段）        |
| `2` | `Playing`  | 游戏中（对局状态机正式运转）   |
| `3` | `Finished` | 已结束（展示战报与结算面板）   |

### 3.2 玩家网络状态 (Player State)
| 枚举值 | 标识名        | 描述                        |
|:----|:-----------|:--------------------------|
| `0` | `NotReady` | 未准备                       |
| `1` | `Ready`    | 已准备                       |
| `2` | `Playing`  | 游戏中（客户端WebSocket正常连接）     |
| `3` | `Offline`  | 已断线（挂起等待重连，可触发系统AI托管超时回合） |
| `4` | `Spectate` | 观战中                       |

---

## 4. 核心对局状态机 (Game Phases)

引擎的核心齿轮。技能发动的合法性校验及事件总线的派发均严格依赖此时间轴。

### 4.1 全局初试阶段
* `GameInit`：游戏初试时（初始化牌库、发放初始手牌、分配角色指示物）

### 4.2 玩家主回合 (8 阶段)
| 阶段标识名             | 中文名       | 阶段核心职能描述                             |
|:------------------|:----------|:-------------------------------------|
| `TurnBeforeStart` | 回合开始前     | 无实际意义，仅作为极其罕见的技能触发点。                 |
| `TurnStart`       | 回合开始时     | 宣言回合开始，触发对应的被动技能。                    |
| `BeforeAction`    | 行动阶段开始前   | **核心控制点**：强制结算面前的【中毒】伤害或【虚弱】跳过/摸牌判定。 |
| `ActionStart`     | 行动阶段开始时   | **核心控制点**：玩家发动【启动技】的唯一合法窗口。          |
| `ActionExecution` | 行动阶段中     | 玩家选择执行三大行动之一（攻击、法术、特殊）。              |
| `ActionEnd`       | 行动结束时     | 行动结算完毕后的收尾时点。                        |
| `ExtraAction`     | 行动结束后追加行动 | 若本回合存在额外行动，按照额外行动类型继续执行，也可以选择跳过。     |
| `TurnEnd`         | 回合结束时     | 宣言回合结束，清理所有临时状态，移交当前回合归属。            |

### 4.3 战斗/法术结算 (6 阶段)
当玩家在行动阶段发起攻击或法术时，触发此微型状态机闭环：
| 阶段标识名 | 中文名 | 阶段核心职能描述 |
| :--- | :--- | :--- |
| `CombatDeclare` | ① 发动阶段 | 攻击/法术宣告，触发“发动时”被动。 |
| `CombatHitCheck` | ② 命中判定阶段 | 拦截点：等待【圣盾】【圣光】抵挡，或【应战】及响应技的打断。 |
| `CombatCalcDamage` | ③ 计算伤害阶段 | 增减伤结算点：处理狂化、撕裂等数值变化被动。 |
| `CombatHeal` | ④ 治疗响应阶段 | 询问遭受伤害者是否消耗【治疗】抵挡伤害。 |
| `CombatApply` | ⑤ 实际产生伤害阶段 | 真实伤害落地，为攻击方结算阵营星石收入。 |
| `CombatDraw` | ⑥ 实际承受伤害阶段 | 承受伤害方摸牌，并执行爆牌检测及扣除士气逻辑。 |

### 4.4 事件触发时机钩子 (Trigger Timing)
注意：Phase 是系统当前的“状态”，而 Timing 是系统状态发生改变或动作发生时向外广播的“瞬间事件”。技能通过监听这些事件来触发。
| 标识名 | 触发场景描述 | 逻辑与复用说明 |
|:---|:---|:---|
| **【主动与主回合钩子】** | | |
| `TimingActive` | 玩家主动发动 | 普/独/大招的默认点击触发。 |
| `TimingStartup` | 玩家主动发动（启动技专有） | 仅在`ActionStart`阶段合法，占用启动名额。 |
| `TimingOnTurnStart` | 玩家的回合开始时触发 | 对应各种回合初的被动/状态转换。 |
| **【动作与结算劫持钩子】** | | |
| `TimingBeforeActionExecute`| 系统尝试执行某种行动前 | **高复用拦截点**：系统传入 `ActionType`，用于劫持/替换默认购买、提炼等规则。 |
| `TimingOnActionEnd` | 某项行动彻底结算完毕时 | **高复用结算点**：系统传入 `ActionType`，涵盖攻击、法术、特殊行动结束。 |
| `TimingOnSkillExecuted` | 某一特定技能完整执行完毕时 | 系统传入 `SkillID`。如监听真言术执行完毕。 |
| **【战斗时间轴钩子】** | | |
| `TimingOnAttackDeclared`| ① 任意攻击宣告发动时 | |
| `TimingOnMagicDeclared` | ① 任意法术宣告发动时 | |
| `TimingOnHitCheck` | ② 命中判定时 | 拦截点：发效应战、圣盾、圣光、仪式中断。 |
| `TimingOnDamageCalculated`| ③ 伤害计算完毕时 | 增减伤结算点：撕裂、剑魂等数值修饰（未扣治疗）。 |
| `TimingOnDamageApplied` | ⑤ 实际产生伤害时 | 伤害已定、扣除治疗后，未摸牌前（如蝶舞者【毒粉】）。 |
| `TimingOnDamageTaken` | ⑥ 实际承受伤害，准备摸牌前 | 摸牌和爆牌判定的前置点。系统应在事件上下文提供 `PendingMoraleLoss`（待扣士气值）供 X 点抵御类技能读取。 |
| **【卡牌与状态流转钩子】** | | |
| `TimingBeforeCardDrawn` | 摸牌动作发生前 | **拦截点**：用于修改摸牌数或劫持为弃牌（如暗杀者水影）。 |
| `TimingOnCardDrawn` | 摸牌动作完成后 | 结算点：用于触发摸牌后的伴生效果。 |
| `TimingOnCardDiscarded` | 弃牌动作完成后 | 系统传入弃掉的卡牌数组，用于判断是否触发额外技能。 |
| `TimingOnHealOverflow` | 获得治疗且超出自身上限时 | 专用于处理溢出转化机制（如圣殿骑士【神选者】）。 |
| `TimingOnFieldMarkChanged`| 基础效果/场上盖牌发生改变时| **高复用点**：系统传入行为`Placed`/`Removed`及变更类型。涵盖：主动移除基础效果、打出圣盾放置于目标（非抵挡触发）。如天使羁绊。 |
| `TimingOnOrientationChanged`| 角色发生横置/转正状态切换时| 触发对姿态敏感的技能（如兽灵武士）。 |

### 4.5 技能执行序列配置 (Effect Nodes Sequence)
用来定义一个技能具体“干了什么”以及“执行的先后顺序”。引擎会遍历 `Effects` 数组，按照 `[0], [1], [2]` 的顺序依次执行。

```go
type SkillDefinition struct {
    // ... 前面的基础信息、Condition、Cost 等保持不变 ...
    
    // 【核心新增】技能的实际按序执行逻辑链！
    Effects []EffectNode 
}

// 单个执行节点
type EffectNode struct {
    ActionType model.EffectActionType // 要执行的具体动作（如：造成伤害、加血、摸牌）
    Target     model.EffectTargetType // 这个动作作用于谁（如：自己、选中的敌人、全场）
    Value      int                    // 动作的数值（如：伤害值、摸牌数）
    
    // 可选：关联的具体实体（比如：如果要放置一个基础效果，放什么？）
    StatusRef  *model.StatusEffect    
    TokenRef   *model.TokenType
}

// —— 动作类型枚举 (Effect Action Type) ——
type EffectActionType int
const (
    EffectNone                 EffectActionType = 0
    EffectDamage               EffectActionType = 1  // 造成法术伤害
    EffectAttackDamage         EffectActionType = 2  // 造成攻击伤害 (附加物理命中判定)
    EffectHeal                 EffectActionType = 3  // 增加治疗
    EffectDrawCard             EffectActionType = 4  // 摸牌
    EffectDiscard              EffectActionType = 5  // 强制目标弃牌
    EffectAddToken             EffectActionType = 6  // 增加专属指示物
    EffectAddAction            EffectActionType = 7  // 增加额外行动次数 (如: +1 攻击行动)
    EffectPlaceStatus          EffectActionType = 8  // 放置基础效果 (如: 中毒、五系束缚)
    EffectRemoveStatus         EffectActionType = 9  // 移除基础效果
    EffectRemoveStatusToHand   EffectActionType = 10 // 将场上基础效果牌收入手牌 (如封印破碎)
    EffectAttackDamageModifier EffectActionType = 11 // 攻击伤害增减修饰 (如狂化、撕裂)
    EffectChangeMorale         EffectActionType = 12 // 直接扣除/增加已生效士气（立即生效）
    EffectTransferCard         EffectActionType = 13 // 转移卡牌 (如天使祝福)
    EffectAdjustHand           EffectActionType = 14 // 将手牌调整为X张 (如圣煌辉光炮)
    EffectSwapMorale           EffectActionType = 15 // 将一方士气调整与另一方相同
    EffectApplyCombatTag       EffectActionType = 16 // 将 Value 解释为 CombatInterceptTag 并写入 CombatContext
    EffectReducePendingMoraleLoss EffectActionType = 17 // 将当前事件窗口中的 PendingMoraleLoss 减少 Value（最小为 0）
)

// —— 动作目标枚举 (Effect Target Type) ——
type EffectTargetType int
const (
    TargetNone            EffectTargetType = 0
    TargetSelf            EffectTargetType = 1 // 自己
	TargetSelected        EffectTargetType = 2 // 玩家刚才选中的合法目标
    TargetAllEnemies      EffectTargetType = 3 // 所有敌人 (AOE)
    TargetAllTeammates    EffectTargetType = 4 // 所有队友 (含自己)
    TargetAllPlayers      EffectTargetType = 5 // 全场所有人
    TargetTriggerSource   EffectTargetType = 6 // 抽象指针：刚才触发这个被动事件的源头玩家 (比如反伤技)
    TargetSelfTeam        EffectTargetType = 7 // 己方阵营 (如神之庇护抵御士气下降)
    TargetCurrentCombat   EffectTargetType = 8 // 当前战斗上下文 (用于伤害修饰等)
    TargetCurrentEvent    EffectTargetType = 9 // 当前事件上下文 (用于修改 PendingMoraleLoss 等待结算值)
)
```

### 4.6 操作者身份限制 (OperatorIdentity)
用来定义触发事件的“发动者（Operator）”与“技能监听者（Skill Owner）”之间的阵营关系。


```go
// 触发事件的操作者身份限制
type OperatorIdentity int

const (
    OperatorAny      OperatorIdentity = 0 // 任何人（默认，系统不限制）
    OperatorSelf     OperatorIdentity = 1 // 必须是自己
    OperatorTeammateOther OperatorIdentity = 2 // 必须是除自己以外的队友
    OperatorEnemy    OperatorIdentity = 3 // 必须是敌方角色
    OperatorOther    OperatorIdentity = 4 // 必须是除自己以外的任何人（含敌友）
    OperatorTeammate OperatorIdentity = 5 // 必须是己方阵营的人
)
```
---

## 5. 玩家交互指令与中断系统 (Actions & Interrupts)

定义前后端 WebSocket 通信时的标准动作和阻塞状态。

### 5.1 行动类型 (Action Type)
玩家在 `ActionExecution` (行动阶段中) 可以主动下发的合法指令包：
* `Attack`：攻击（一般行动）
* `Magic`：法术（一般行动）
* `Buy`：购买（特殊行动，要求玩家当前手牌数小于等于3）
* `Synthesize`：合成（特殊行动，要求战绩区星石数大于等于3，且玩家当前手牌数小于等于3）
* `Extract`：提炼（特殊行动，要求战绩区星石大于0，且角色能量数未达上限）
* `Deadlock`：宣告无法行动（展示手牌，通过系统校验后清空并重摸）

### 5.2 中断挂起类型 (Interrupt Type)
当引擎流转到特定节点，需挂起状态机并要求前端弹出 UI 等待玩家操作：
| 标识名 | 触发场景 | 前端交互预期 |
| :--- | :--- | :--- |
| `WaitAction` | 进入行动阶段 | 解锁行动按钮，等待玩家选牌并发出 `ActionType` 指令。 |
| `WaitResponse` | 遭受攻击/法术时 | 弹出防御面板，高亮手中的【圣光】、同系【攻击牌】或【响应技】。 |
| `WaitHeal` | 受到实际伤害时 | 弹出治疗面板，询问玩家是否消耗指示物抵挡伤害。 |
| `WaitDiscard` | 技能代价支付/爆牌时 | 弹出弃牌面板，根据下发的 `CardFilter` (卡牌过滤器) 限制玩家选中合法手牌弃除。 |
| `WaitChoice` | 流程抉择时 | 弹出多选一面板（如：虚弱效果下的“摸3张”或“跳过回合”；各种选角操作）。 |
---
