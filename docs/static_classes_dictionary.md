# 《星杯传说》核心引擎静态类配置字典 (Static Classes Config)

**文档说明**：本文档定义了游戏引擎中所有的“静态数据结构（Static Classes）”。这些结构体在游戏运行期间是**全局只读（Read-Only）**的，通常由 JSON/CSV 配置表在服务器启动时一次性加载入内存。它们构成了游戏规则的物理边界。

---

## 1. 全局系统常量配置 (Global Game Constants)
定义了游戏最基础的物理上限。这些常量会在引擎校验动作合法性时被频繁调用。

```go
type GlobalConstants struct {
    DefaultMaxHandSize int // 默认手牌上限 (6)
    DefaultMaxEnergy   int // 默认能量上限 (3)
    DefaultMaxHeal     int // 默认治疗上限 (2)
    
    MaxStarStones      int // 战绩区星石上限 (5)
    TargetStarCups     int // 宣告胜利所需星杯数 (5)
    
    StandardMaxMorale  int // 标准模式士气上限/初始值 (15)
    EpicMaxMorale      int // 8人模式士气上限/初始值 (18)
    
    DeckTotalCards     int // 基础牌库总牌数 (150)
}
```

---

## 2. 卡牌模板配置 (Card Template)
定义了基础牌库（150张）中每一种卡牌的静态属性。游戏中玩家抽到的每一张实体牌，都持有一个指向此模板的引用（TemplateID）。

```go
type CardTemplate struct {
    TemplateID  string      // 卡牌唯一模板ID（如 "card_attack_fire_1"）
    Name        string      // 卡牌名称（如 "火焰斩"）
    
    CardType    CardType    // 卡牌大类（如 Attack, Spell, Exclusive）
    Element     ElementType // 元素属性（如 Fire, Water）
    Destiny     DestinyType // 命格属性（基础牌库通常为 None，角色专属卡有命格）
    
    BaseDamage  int         // 基础伤害值（所有基础攻击牌均为 2，魔弹为 2）
    IsCounter   bool        // 是否可用于应战（例如暗灭可应战其他系，但自身不可被应战）
    
    Description string      // 卡牌描述文本（用于前端展示）
	
    CharacterSkillMap map[string]string // 角色-技能映射表 Key: 角色ID (CharacterID), Value: 技能ID (SkillID)
}
```

---

## 3. 角色基础配置 (Character Data Template)
定义了所有登场角色的静态白板面板。对应角色Excel配置表中的基础数据。

```go
type CharacterTemplate struct {
    CharacterID string      // 角色唯一ID（如 "role_saintess"）
    Name        string      // 角色名称（如 "圣女"）
    Title       string      // 称号/前缀（可选）
    
    Expansion   string      // 所属扩展包（如 "基础 3.0", "一扩", "特典"）
    Destiny     DestinyType // 角色的固有命格（如 Sheng/圣, Xue/血）
    
    // 面板重载 (如果角色拥有与全局默认不同的上限，在此配置)
    OverrideMaxHandSize *int // 初始手牌上限重载 (如无则使用默认 6)
    OverrideMaxEnergy   *int // 初始能量上限重载 (如贤者为 4)
    OverrideMaxHeal     *int // 初始治疗上限重载 (如圣使为 6，染污者为 0)
    
    // 初始专属指示物 (游戏开始 PhaseGameInit 时发放)
    InitialTokens map[TokenType]int // 如英灵人形配置：{ Rune: 3 }
    
    // 初始场上标记/专属卡 (游戏开始时即拥有，如异端裁决所、圣煌辉光炮)
    InitialFieldMarks map[CardFieldMark]int // 如圣庭检察士：{ InquisitionCourt: 1 }，圣弓：{ HolyGloryCannon: 1 }
    
    // 技能树挂载 (指向 Skill Definition ID)
    SkillIDs    []string    // 该角色拥有的所有技能ID列表
}
```

---

## 4. 技能定义配置 (Skill Definition Config)
核心解构配置。将复杂的技能文本解构为引擎可读的校验逻辑和执行约束。

### 4.1 技能主干配置 (Main Struct)
```go
type SkillDefinition struct {
    SkillID     string        // 技能唯一ID（如 "skill_saintess_heal"）
    Name        string        // 技能名称（如 "治愈之光"）
    
    Category    SkillCategory // 技能来源类别（普通/独有/专属/大招）
    Type        SkillType     // 发动机制类别（被动/启动/法术/响应）
    Timing      TriggerTiming // 事件总线监听的触发钩子（如 TimingActive）
    
    TargetRule  *TargetRuleConfig // 目标选择规则（控制前端选取头像）
    Condition   *ConditionConfig  // 状态前置条件（控制按钮是否点亮）
    Cost        *CostConfig       // 费用消耗配置（控制系统扣除资源）
    
    Description string        // 技能文本描述（用于前端展示）
    Effects []EffectNode
}
```

### 4.2 目标规则配置 (Target Rule Config)
用于指导前端UI渲染目标选择光圈，并为后端提供合法性校验参数。
```go
type TargetRuleConfig struct {
    SelectType  TargetSelectType // 目标身份限制（如 Enemy, Teammate, Any）
    MinCount    int              // 最少必须选择的数量
    MaxCount    int              // 最多允许选择的数量
    
    // 复杂目标条件过滤（可选）
    RequireStatus   *StatusEffect   // 目标身上必须存在某状态
    RequireFieldMark *CardFieldMark // 目标面前必须存在某场上标记（如：必须拥有"风穴"）
    RequireHeal     *int            // 目标拥有的治疗量必须 >= 该值
    RequireHand     *int            // 目标手牌数要求（如：手牌<4的对手）
    RequireHandMax  *int            // 目标手牌数必须 <= 该值
}
```

### 4.3 状态前置条件 (Condition Config)
用于判定该技能当前是否允许发动（不涉及资源扣除，纯状态校验）。
```go
type ConditionConfig struct {
    PhaseLimit         []GamePhase           // 仅在特定阶段合法（如 启动技仅在 ActionStart）
    RequireOrientation *CharacterOrientation // 姿态要求（如 仅限"横置"状态下发动）
    RequireForm        *string               // 形态要求（如 "shadow" 仅暗影形态下，由技能配置定义）
    
    MaxHandLimit       *int                  // 手牌数必须 <= 该值（如 苍炎魔女【魔女之怒】< 4）
    MinHandLimit       *int                  // 手牌数必须 >= 该值
    
    RequireFieldMark   *CardFieldMark        // 场上必须拥有特定盖牌（如 必须拥有"剑魂"）
    RequireToken       *TokenType            // 必须拥有特定指示物（如 必须拥有永恒乐章可解析为 FieldMark）
    IsTurnLimited      bool                  // 是否为【回合限定】（单回合内仅能触发一次）
    
    CustomExpression   string                // 自定义表达式（基于 Player/CombatContext 等的复杂条件）
    RequireSourceType *EventSourceType       // 来源限制：若配置为 SourcePlayer，则系统自然结算不触发
    RequireOperator   *OperatorIdentity      // 主体限制：触发事件的那个玩家，必须和我是什么关系？
    FieldMarkChangeFilter *FieldMarkChangeFilterConfig // 当 Timing=TimingOnFieldMarkChanged 时，筛选哪些变更可触发
    CustomEventFilter string                 // 复杂事件表达式留空备用（FieldMarkChangeFilter 无法表达时）
}

// 场标变更过滤器（配合 TimingOnFieldMarkChanged）
type FieldMarkChangeFilterConfig struct {
    AcceptBehaviors        []string        // 接受的行为：["Placed", "Removed"]
    AcceptTypesWhenPlaced  []StatusEffect  // Placed 时接受的类型，空=nil 表示任意
    AcceptTypesWhenRemoved []StatusEffect  // Removed 时接受的类型，空=nil 表示任意
}
```

### 4.4 费用消耗配置 (Cost Config)
定义了成功宣告技能后，系统需要强制扣除的资源与卡牌。包含对“同系/同命格”等复合弃牌条件的支持。
```go
type CostConfig struct {
    // 1. 星石消耗
    Stones   []StoneCostConfig    // 能量/星石消耗列表
    
    // 2. 专属指示物消耗
    Tokens   []TokenCostConfig    // 专属指示物消耗列表
    
    // 3. 弃牌要求 (依赖卡牌过滤器)
    Discards []DiscardRequirement // 弃牌要求组合（如 弃2张同系牌）
    
    // 4. 其他属性扣除
    HealCost int                  // 需要移除的治疗点数
    HPCost   int                  // 需要对自己造成的法术伤害值（卖血技）
}

// —— 子结构体定义 ——

// 星石消耗条目
type StoneCostConfig struct {
    Type   StarStoneType // Gem, Crystal, 或 Any(通配符能量)
    Amount int           // 数量
}

// 指示物消耗条目
type TokenCostConfig struct {
    Type   TokenType     // 消耗哪种指示物
    Amount int           // 数量
}

// 弃牌要求条目
type DiscardRequirement struct {
    Count  int              // 必须弃除的数量
    Filter CardFilterConfig // 这些牌必须满足的条件
}

// —— 卡牌过滤器与聚合维度 ——

// 卡牌聚合匹配维度 (用于定义多张卡牌间的关系)
type MatchAttribute int

const (
    MatchNone          MatchAttribute = iota // 无需一致（随便弃几张）
    MatchElement                             // 必须同系（如：弃2张同系牌）
    MatchDestiny                             // 必须同命格（如：弃2张同命格牌）
    MatchType                                // 必须同类型（如：弃2张攻击牌）
    MatchOppositeElement                     // 必须异系（如：贤者弃X张异系牌）
)

// 卡牌过滤器 (支持复合判断)
type CardFilterConfig struct {
    // 1. 个体校验限制（单张牌必须满足的条件）
    ReqCardType *CardType    // 要求卡牌类型（如 必须是法术牌）
    ReqElement  *ElementType // 要求元素属性（如 必须是火系牌）
    ReqDestiny  *DestinyType // 要求命格属性
    
    // 2. 聚合校验限制（多张牌之间必须满足的条件）
    SameAttribute MatchAttribute // 必须在哪个维度上保持一致（如 MatchElement）
}

// ==========================================
// 4.5 效果执行配置 (Effect Nodes)
// ==========================================

// 单个执行节点 (将挂载到 SkillDefinition 中的 Effects 数组里)
type EffectNode struct {
EffectType model.EffectType       // 要执行的具体微观逻辑（如：造成伤害、加血、摸牌）
Target     model.EffectTargetType // 这个动作作用于谁（如：自己、选中的人、全场）
Value      int                    // 动作的数值（如：伤害值、摸牌数）

// 可选：关联的具体实体
StatusRef  *model.StatusEffect    // 用于 EffectPlaceStatus 时，放置什么状态？
TokenRef   *model.TokenType       // 用于 EffectAddToken 时，增加什么指示物？
}

// —— 微观效果类型枚举 (Effect Type) ——
type EffectType int
const (
    EffectNone                 EffectType = 0
    EffectDamage               EffectType = 1  // 造成法术伤害
    EffectAttackDamage         EffectType = 2  // 造成攻击伤害 (附加物理命中判定)
    EffectHeal                 EffectType = 3  // 增加治疗
    EffectDrawCard             EffectType = 4  // 摸牌
    EffectDiscard              EffectType = 5  // 强制目标弃牌
    EffectAddToken             EffectType = 6  // 增加专属指示物
    EffectAddAction            EffectType = 7  // 增加额外行动次数 (如: +1 攻击行动)
    EffectPlaceStatus          EffectType = 8  // 放置基础效果 (如: 挑衅、五系封印)
    EffectRemoveStatus         EffectType = 9  // 移除基础效果 (如: 天使解除状态)
    EffectRemoveStatusToHand   EffectType = 10 // 将场上基础效果牌收入手牌 (如封印破碎)
    EffectAttackDamageModifier EffectType = 11 // 攻击伤害增减修饰 (如狂化、撕裂)
    EffectChangeMorale         EffectType = 12 // 直接扣除/增加已生效士气（立即生效）
    EffectTransferCard         EffectType = 13 // 将指定目标的手牌转移至自身
    EffectAdjustHand           EffectType = 14 // 将手牌调整为X张 (如圣煌辉光炮)
    EffectSwapMorale           EffectType = 15 // 将一方士气调整与另一方相同
    EffectApplyCombatTag       EffectType = 16 // 当执行这个 Effect 时，引擎会把 Value 字段转换为 CombatInterceptTag，并塞入当前 CombatContext 的 InterceptTags 池子里。
    EffectReducePendingMoraleLoss EffectType = 17 // 将当前事件窗口中的 PendingMoraleLoss 减少 Value（最小为 0）
)

// —— 效果作用目标枚举 (Effect Target Type) ——
type EffectTargetType int
const (
    TargetNone            EffectTargetType = 0
    TargetSelf            EffectTargetType = 1 // 技能发动者自己
    TargetSelected        EffectTargetType = 2 // 玩家通过 UI 选中的目标 (Enemy/Teammate由TargetRule限制)
    TargetAllEnemies      EffectTargetType = 3 // 所有敌人 (AOE)
    TargetAllTeammates    EffectTargetType = 4 // 所有队友 (含自己)
    TargetAllPlayers      EffectTargetType = 5 // 全场所有人
    TargetTriggerSource   EffectTargetType = 6 // 触发该被动的源头 (如: 暗杀者反伤攻击她的人)
    TargetSelfTeam        EffectTargetType = 7 // 己方阵营 (如神之庇护抵御士气下降)
    TargetCurrentCombat   EffectTargetType = 8 // 当前战斗上下文 (用于伤害修饰等)
    TargetCurrentEvent    EffectTargetType = 9 // 当前事件上下文 (用于修改 PendingMoraleLoss 等待结算值)
)
```

### 4.6 状态延后结算配置 (Status Resolve Config)
用于描述“状态牌被放置后，在未来某个时点才触发结算”的规则。技能本身只负责 `EffectPlaceStatus`，真正的延后结算逻辑统一由该配置驱动。

```go
// 1) 状态延后结算主配置
type StatusResolveConfig struct {
    ConfigID      string                  // 配置唯一ID（如 "status_resolve_five_elements_bind"）
    StatusType    model.StatusEffect      // 作用于哪种状态（如 FiveElementsBind）
    ResolveMoment model.StatusResolveMoment // 在什么时点触发结算（如 持有者下个 BeforeAction）
    ResolveMode   model.StatusResolveMode // Auto / Choice

    TriggerLimit  int                     // 最大触发次数（通常为 1）
    RemoveOnResolved bool                 // 结算完成后是否移除该状态牌
    TimeoutFallbackChoiceID *string       // Choice 模式下超时默认分支（可选）

    Choices       []StatusResolveChoice   // Choice 模式的候选分支
}

// 2) Choice 分支定义
type StatusResolveChoice struct {
    ChoiceID   string          // 分支ID（如 "draw_cancel"）
    Label      string          // 前端按钮文案
    Effects    []EffectNode    // 本分支执行的标准效果（可复用现有 EffectNode）
    SystemOps  []StatusSystemOp // 非数值型系统动作（如 跳过行动阶段）
}

// 3) 系统动作
type StatusSystemOp struct {
    OpType model.StatusSystemOpType // 如 SkipCurrentActionPhase
    Value  int                      // 预留参数（通常为 0）
}
```

五系束缚示例（建议录入为独立配置而非写死在技能逻辑里）：
```yaml
ConfigID: status_resolve_five_elements_bind
StatusType: FiveElementsBind
ResolveMoment: ResolveOnHolderNextBeforeAction
ResolveMode: Choice
TriggerLimit: 1
RemoveOnResolved: true
TimeoutFallbackChoiceID: skip_action
Choices:
  - ChoiceID: draw_cancel
    Label: 摸牌取消
    Effects:
      - EffectType: EffectDrawCard
        Target: TargetSelf
        Value: "2 + Min(2, State.CountElementalSealsOnField())"
  - ChoiceID: skip_action
    Label: 跳过行动阶段
    SystemOps:
      - OpType: SkipCurrentActionPhase
        Value: 0
```

# 第三部分：核心引擎动态实体字典 (Dynamic Entities & Runtime State)

**文档说明**：本文档定义了游戏引擎运行期间的“动态实体（Dynamic Entities）”。它们代表了游戏当前的真实状态（如谁在哪个房间、手里拿着什么牌、有多少血量）。这些数据在游戏过程中被高频读写，也是持久化（存档/断线重连）的核心数据。

---

## 1. 卡牌实例实体 (Card Instance)
区别于静态的 `CardTemplate`（卡牌模板），这是玩家游戏中真正抓在手里或盖在场上的那张“物理卡牌”。

```go
type CardInstance struct {
    UUID       string             // 每一局游戏中，每一张牌的绝对唯一全局ID（防止作弊和状态混乱）
    TemplateID string             // 指向静态配置表中的 CardTemplate (获取它的基础伤害、属性等)
    
    FieldMark  model.CardFieldMark // 当前在场上的特殊标记（默认 None。如果是盖牌，这里就是 Cover）
}
```

---

## 2. 玩家状态实体 (Player Entity)
记录单个玩家在对局中的所有实时数据。这是事件总线和技能结算时修改最频繁的对象。

```go
type Player struct {
    UserID       string                 // 玩家账号唯一标识
    Nickname     string                 // 玩家昵称
    State        model.PlayerState      // 网络状态（如 Ready, Playing, Offline）
    Team         model.Faction          // 所属阵营（Red 或 Blue）
    SeatIndex    int                    // 座位号（决定行动顺序，如 0~5）
    
    // —— 角色与状态数据 ——
    CharacterID  string                 // 选定的角色ID（指向静态 CharacterTemplate）
    Orientation  model.CharacterOrientation // 当前姿态（正常 / 横置）
    Form         *string                // 当前形态（如 "shadow"、"holy_glory"，nil 表示无名横置）
    
    // —— 游戏内资产数据 ——
    HandCards    []*CardInstance        // 当前手牌列表
    FieldCards   []*CardInstance        // 放置在面前的场上牌（包含基础效果、盖牌、影、茧等）

    // 可选：性能索引（派生缓存，不是主数据）
    StatusIndex map[model.StatusEffect][]string // value: FieldCardID 列表
    
    Energy       []model.StarStoneType  // 能量区（存放 Gem 或 Crystal）
    Heal         int                    // 当前治疗点数
    
    Tokens       map[model.TokenType]int// 专属指示物集合（如 { "BloodMark": 2, "Rage": 3 }）
    
    // —— 回合临时状态标记 (Turn End 时清空) ——
    HasStartup   bool                   // 本回合是否已发动过启动技
    ActionCount  int                    // 本回合已执行的普通行动次数
    AttackCount  int                    // 本回合已发动的攻击次数（用于剑魔、剑圣等判定）
}

type FieldCardInstance struct {
    ID         string
    CardUUID   string
    HolderID   string // 挂在谁面前
    FieldMark  model.CardFieldMark

    // 关键：状态语义挂在实体牌上
    StatusMeta *StatusMeta // nil 表示这张场上牌不是“基础效果”
}

type StatusMeta struct {
    EffectType model.StatusEffect
    Class      model.StatusClass // Basic / Exclusive
}
```

---

## 3. 房间大厅实体 (Room Entity)
用于管理 WebSocket 连接、对局匹配、选角BP阶段的大厅对象。

```go
type Room struct {
    RoomID       string                 // 房间全局唯一短号（如 "89757"）
    RoomName     string                 // 房间名称
    State        model.RoomState        // 房间当前生命周期（Waiting, Drafting, Playing, Finished）
    
    OwnerID      string                 // 房主 UserID
    MaxPlayers   int                    // 最大玩家数（通常为 6）
    
    Players      map[string]*Player     // 房间内的所有玩家集合 (Key 为 UserID)
    
    // 如果房间状态进入 Playing，则实例化并挂载核心游戏引擎
    GameEngine   *GameContext           // 正在运行的对局上下文状态机
}
```

---

## 4. 核心对局上下文 (Game Context / Engine State)
这是整个对局的“上帝视角”，维护着当前的回合轮转、公共资源区（战绩区/士气）以及微型状态机的流转。

```go
type GameContext struct {
    // —— 全局对局资源 ——
    RedMorale    int                    // 红方当前士气
    BlueMorale   int                    // 蓝方当前士气
    RedCups      int                    // 红方星杯数
    BlueCups     int                    // 蓝方星杯数
    
    RedStones    []model.StarStoneType  // 红方战绩区星石
    BlueStones   []model.StarStoneType  // 蓝方战绩区星石
    
    Deck         []*CardInstance        // 当前牌库（待抽取的牌）
    DiscardPile  []*CardInstance        // 弃牌堆
    
    // —— 状态机轮转控制 ——
    CurrentPhase model.GamePhase        // 引擎当前处于哪个核心阶段（如 PhaseCombatHitCheck）
    TurnPlayerID string                 // 当前大回合所属的玩家 UserID
    
    // —— 战斗结算微型上下文 (仅在 Combat 的 6 个阶段中存在) ——
    CurrentCombat *CombatContext        // 记录当前正在发生的攻击/法术的结算状态
    
    // —— 挂起与中断状态 ——
    PendingInterrupt *InterruptContext  // 如果引擎挂起，记录正在等待谁、做什么操作
}

// 战斗过程上下文（记录一次攻击/法术从发起到结算的完整生命周期）
type CombatContext struct {
    SourceID     string                 // 发起者 UserID
    TargetID     string                 // 承受者 UserID (多目标可改用数组)
    SkillID      string                 // 触发的技能ID（如果是普攻则为空）
    AttackCard   *CardInstance          // 记录打出的攻击牌/法术牌（用于判定系别、命格）
    
    BaseDamage   int                    // 初始伤害计算值
    ExtraDamage  int                    // 额外增减伤（如狂战士撕裂+2）
    FinalDamage  int                    // 最终将造成的实际伤害
    
    IsHit        bool                   // 是否命中（如果被应战、圣盾、圣光抵挡，则设为 false）
}

// 中断上下文（告诉前端现在要弹出什么框）
type InterruptContext struct {
    Type         model.InterruptType    // 挂起类型（如 WaitResponse, WaitDiscard）
    TargetUserID string                 // 正在等待哪个玩家的操作
    Timeout      int                    // 超时时间（秒，用于AI托管逻辑）
    
    // 动态限制条件下发给前端
    DiscardFilter *model.CardFilterConfig // 如果是 WaitDiscard，告诉前端只能选哪些牌
}
```
# 第四部分：核心引擎前后端通信协议 (WebSocket DTOs)

**文档说明**：本文档定义了前后端通过 WebSocket 进行交互的标准数据传输对象（DTO）。《星杯传说》采用**服务器权威（Server-Authoritative）**架构，前端（Vue）仅作为状态的展示层和操作的收集器，所有核心逻辑、状态变更及出牌校验均由后端（Go）完成并下发。

---

## 1. 基础通信信封 (The Envelope)
所有的 WebSocket 消息（无论上行还是下行）都必须包裹在此标准信封中，以便前端 Router 或后端 Handler 进行路由分发。

```go
// Go 结构体定义
type WsMessage struct {
    Cmd  string      // 核心指令：如 "SyncState", "RequireAction", "SubmitAction"
    Data interface{} // 具体的负载数据 (Payload)，根据 Cmd 的不同解析为不同的结构体
}
```

---

## 2. 下行协议：服务端 -> 客户端 (Server to Client)
后端主动推给前端的消息，分为“状态刷新”、“操作阻断”和“纯展示通知”三大类。

### 2.1 全局状态同步 (`Cmd: "SyncState"`)
用于断线重连、或者每个阶段/动作结算完毕后，全量刷新前端的 Vuex/Pinia 状态库。
**⚠️ 安全原则（战争迷雾）**：下发的数据中会自动屏蔽其他玩家的手牌 UUID 和具体 TemplateID，仅下发数量。

```json
// Data 负载示例 (前端接收到的 JSON)：
{
  "room_state": 2,              // 房间状态 (Playing)
  "current_phase": 4,           // 当前阶段 (ActionStart)
  "turn_player_id": "user_123", // 当前回合归属玩家
  "morale_red": 15,
  "morale_blue": 15,
  "cups_red": 0,
  "cups_blue": 0,
  "stones_red": [1, 2],         // 红方战绩区星石 (如：1宝石, 1水晶)
  "players": [
    {
      "user_id": "user_123",
      "character_id": "role_sword_emperor",
      "hand_count": 5,          // 其他玩家只发数量
      "hand_cards": [           // 只有当前玩家自己的视角，才会包含具体手牌数据
        {"uuid": "c-991", "template_id": "card_attack_fire_1", "field_mark": 0},
        {"uuid": "c-992", "template_id": "card_spell_heal", "field_mark": 0}
      ],
      "field_cards": [],        // 场上卡牌（如基础效果、影、茧）
      "energy": [1, 1],         // 能量区
      "heal": 0,
      "tokens": {"SwordQi": 2}  // 专属指示物（剑气: 2）
    }
    // ... 其他玩家数据对象
  ]
}
```

### 2.2 动作请求与中断弹窗 (`Cmd: "RequireAction"`)
当引擎状态机挂起（遇到 `PendingInterrupt`）时下发。前端收到后，必须立刻弹出对应的 UI 操作面板或解锁出牌按钮。

```json
// Data 负载示例 (例：要求玩家弃2张同系牌)：
{
  "interrupt_type": "WaitDiscard",  // 挂起类型：要求弃牌
  "target_user_id": "user_123",     // 要求谁操作（非该玩家的前端仅显示等待提示）
  "timeout": 30,                    // 倒计时 (秒)
  "msg": "发动技能需要弃2张同系牌，请选择：",
  
  // 核心：指示前端 UI 如何限制玩家的点选
  "valid_actions": ["Submit"],      // 允许的操作类型
  "card_filter": {                  // 卡牌过滤器（由前端据此将不符合条件的牌置灰禁用）
    "req_card_type": null,
    "req_element": null,
    "same_attribute": 1             // MatchElement (必须同系)
  },
  "require_count": 2                // 必须选中2张
  // 【全新升级：二级索敌规则】告诉前端是否需要弹出子菜单
  "sub_select_rule": {
    "sub_type": "FieldMark",        // 如需要玩家选完人后，接着选此人身上的基础效果
    "sub_min_count": 1,
    "sub_max_count": 1
  }
}
```

### 2.3 事件通知与动画播报 (`Cmd: "NotifyEvent"`)
不阻塞游戏流程，仅用于指导前端播放特效、飘字或更新左下角文字战报。

```json
// Data 负载示例 (例：承受伤害播报)：
{
  "event_type": "OnDamageTaken",
  "source_id": "user_456",          // 伤害来源
  "target_id": "user_123",          // 承受方
  "value": 2,                       // 变动数值（如：扣2血）
  "msg": "魔剑士对圣女造成了 2 点法术伤害"
}
```

---

## 3. 上行协议：客户端 -> 服务端 (Client to Server)
前端收集玩家在屏幕上的点选结果（选了哪几张牌、点了谁的头像），打包提交给后端。

### 3.1 玩家提交行动 (`Cmd: "SubmitAction"`)
这是前端发给后端的**唯一**核心操作结构。无论是攻击、交治疗、弃牌还是放技能，全部复用此结构。前端不做规则校验，只负责传参。

```go
// Go 接收端结构体定义
type ClientActionRequest struct {
    ActionType string   // 动作指令类型 (如: "Attack", "Magic", "Skill", "Buy", "Pass")
    
    // 玩家在手牌区或场上区选中的卡牌 UUID 列表
    // (例如：打出水涟斩的 UUID，或者选中2张准备弃掉的牌的 UUID)
	UsedCardUUIDs []string
    
    // 复合目标树
	// 允许前端不仅传回选中的人，还能传回选中的附属物（状态、对方手牌等）
	Targets []TargetNode
    
    // 如果 ActionType 是 "Skill"，此处必填技能的唯一 ID
    SkillID string 
}

// 复合目标节点
type TargetNode struct {
    TargetUserID   string   // 第一层：选中的目标玩家 ID

    // 第二层：在这个玩家身上选了什么附属物？（前端按需填入，不需要时为空）
	SelectedFieldCards []string // 传 FieldCardID
    SelectedHandCards  []string // 选中的对方手牌 UUID (用于看牌、偷牌等技能)
    SelectedTokens []string // 选中的专属指示物 (如需要移除某人身上的剑气)
}
```

#### 上行通信示例：
**场景 A：玩家放弃应战/放弃交治疗（点击跳过）**
```json
{
  "Cmd": "SubmitAction",
  "Data": {
    "ActionType": "Pass"
  }
}
```

**场景 B：玩家对 User_B 发起攻击（打出1张火系攻击牌）**
```json
{
  "Cmd": "SubmitAction",
  "Data": {
    "ActionType": "Attack",
    "SelectedCardUUIDs": ["uuid_card_001"],
    "TargetUserIDs": ["user_B"]
  }
}
```

**场景 C：玩家发动技能【治愈之光】给 User_B 和 User_C 加血**
```json
{
  "Cmd": "SubmitAction",
  "Data": {
    "ActionType": "Skill",
    "SkillID": "skill_saintess_heal",
    "SelectedCardUUIDs": [],
    "TargetUserIDs": ["user_B", "user_C"]
  }
}
```

**场景 D：玩家发动技能【治愈之光】给 User_B 和 User_C 加血**
```json
{
  "Cmd": "SubmitAction",
  "Data": {
    "ActionType": "Skill",
    "SkillID": "skill_angel_song",
    "Targets": [
      {
        "TargetUserID": "user_B",
        "SelectedMarks": ["MarkPoison"]
      }
    ]
  }
}
```

```markdown
# 第五部分：事件总线上下文与规则修饰符 (Event Context & Rule Modifiers)

**文档说明**：在复杂的卡牌游戏中，技能往往不仅是简单的数值加减，还包含对底层规则的“临时篡改”（如：本次攻击不可应战），以及极其严苛的触发责任人判定（如：必须是“你主动”移除标记时）。本部分定义了用于支撑这些高级逻辑的上下文实体与过滤器。

---

## 1. 规则修饰符 (Rule Modifiers) 

为了支持诸如“无视圣盾”、“不可应战”、“不掉士气”等效果，我们需要在动态战斗实体中加入特权标记，并在微观效果枚举中增加对应的修改指令。

### 1.1 战斗上下文升级 (`CombatContext` 补充)
在引擎的战斗状态机中，增加用于旁路（Bypass）标准规则的布尔值开关。

```go
type CombatContext struct {
    SourceID     string                 // 发起者 UserID
    TargetID     string                 // 承受者 UserID
    AttackCard   *model.CardInstance    // 记录打出的攻击牌
    BaseDamage   int                    // 初始伤害计算值
    FinalDamage  int                    // 最终实际伤害
    IsHit        bool                   // 是否命中
    
    InterceptTags map[model.CombatInterceptTag]bool  //劫持标记池
    OverrideElement *model.ElementType  // 强规则：强行改变本次攻击的系别（覆盖原卡牌属性）
}
```

## 2. 事件溯源机制 (Event Source Tracking)

当引擎通过 EventBus 广播事件时（如某个基础效果被移除），必须携带完整的“案卷信息”，以便具有严苛触发条件的被动技能（如天使的【天使羁绊】）进行合法性校验。

### 2.1 事件总线负载上下文 (`EventContext`)

```go
// 事件来源类型枚举：区分是系统自然流转，还是玩家主动操作
type EventSourceType int
const (
    SourceSystem EventSourceType = 0 // 系统自然结算（如：回合结束挑衅消失、中毒跳血后消失）
    SourcePlayer EventSourceType = 1 // 玩家主动行为（如：打出某张牌、发动某个技能）
)

// 事件总线派发时的核心参数包
type EventContext struct {
    CombatCtx   *CombatContext      // 关联的战斗状态（若在战斗阶段外触发，则为 nil）
    IsCancelled bool                // 事件是否已被阻断
    
    // ======== 【事件溯源字段】 ========
    SourceType  EventSourceType     // 触发来源类型（System / Player）
    OperatorID  string              // 如果是 Player 造成的，记录该玩家的 UserID
    CauseAction string              // 导致该事件的具体原因（如：打出的卡牌UUID，或技能的 SkillID）
    
    // ======== 【标记改变专用字段 (TimingOnFieldMarkChanged)】 ========
    MarkType    model.CardFieldMark // 发生变动的标记（如：HolyShield, Poison）
    MarkAction  string              // 变动动作："Placed"(放置) 或 "Removed"(移除)
    
    // ======== 【伤害摸牌/士气结算字段 (TimingOnDamageTaken + CombatDraw)】 ========
    PendingMoraleLoss int           // 当前窗口待扣士气值（>0 时，允许神之庇护等“X点抵御”技能响应；CombatDraw 收尾时一次性落地）
}
```
