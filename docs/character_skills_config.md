# 《星杯传说》角色技能配置说明文档 (Skill Configurations)

**文档说明**：本文档基于 `data_model.md` 与 `static_classes_dictionary.md` 定义的数据模型，将 `character.md` 中的自然语言技能文案拆解、提炼为面向后端开发（如 Go 结构体实例化）的强类型属性配置说明。

---

## 🔖 技能开发配置模板 (Strict Go-Struct Aligned Template)

```markdown
### 【技能名称】 (Skill Name)
* **技能描述**：[填入 character.md 中的原始文案，用于对照]

#### 1. 主干配置 (Main Definition)
* **SkillID**: `[例如: skill_saintess_heal]`
* **Category**: `[SkillCategory: Normal / Unique / Exclusive / Ultimate]`
* **Type**: `[SkillType: Passive / Startup / Magic / Response]`
* **Timing**: `[TriggerTiming Enum: 例如 TimingActive / TimingOnHitCheck，若为主动技通常为 TimingActive]`

#### 2. 前置条件 (Condition Config)
* **PhaseLimit**: `[GamePhase 数组: 例如 [ActionStart, ActionExecution]，若无限制则填 None]`
* **RequireOrientation**: `[CharacterOrientation: Normal / Tapped，无要求填 None]`
* **HandLimit**: `[例如: MaxHandLimit: 3 / MinHandLimit: 2，无要求填 None]`
* **RequireFieldMark**: `[CardFieldMark: 例如 SwordSoul，无要求填 None]`
* **IsTurnLimited**: `[bool: true/false (是否为回合限定)]`
* **RequireSelfAct**: `[bool: 被动技专用，true 表示须由技能持有者本人操作触发]`
* **FieldMarkChangeFilter**: `[当 Timing=TimingOnFieldMarkChanged 时：AcceptBehaviors, AcceptTypesWhenPlaced, AcceptTypesWhenRemoved]`
* **CustomExpression**: `[基于 Player / CombatContext 等动态实体的自定义表达式]`

#### 3. 目标选择规则 (Target Rule Config)
* **SelectType**: `[TargetSelectType: None / Self / Teammate / TeamOther / Enemy / EnemyOther / Any]`
* **MinCount**: `[int]`
* **MaxCount**: `[int]`
* **SelectedValueRule**: `[可选；用于 X 值技能，示例: 1 <= Action.SelectedValue <= Event.PendingMoraleLoss]`
* **Filters**: `[附加过滤条件: 如 RequireHeal >= 1, RequireStatus == "WindHole"]`

#### 4. 费用消耗 (Cost Config)
* **Stones**: `[格式: {Type: StarStoneType, Amount: int}，例如 {Type: Gem, Amount: 1}]`
* **Tokens**: `[格式: {Type: TokenType, Amount: int}，例如 {Type: Rage, Amount: 1}]`
* **HealCost**: `[int: 需要移除的治疗点数]`
* **HPCost**: `[int: 对自己造成的法术伤害值]`
* **Discards**: 
  * `Count`: `[int: 需要弃牌的数量]`
  * `Filter`: `[格式: ReqCardType / ReqElement / ReqDestiny / SameAttribute，例如: SameAttribute: MatchElement]`
  * `Visibility`: `VisibilityPublic`  (卡牌是否可见)

#### 5. 战斗与结算劫持标记 (Combat Intercept Tags)
* **Tags**: `[CombatInterceptTag Enums, 用逗号分隔。例如: Unrespondable, IgnoreHolyShield，若无则填 None]`

#### 6. 执行效果序列 (Effects)
*(挂载到 SkillDefinition.Effects 数组)*
* **Effect[0]**:
  * `EffectType`: `[EffectType Enum: 如 EffectDamage, EffectHeal, EffectAddAction]`
  * `Target`: `[EffectTargetType Enum: 如 TargetSelected, TargetSelf]`
  * `Value`: `[数值或基于上下文的动态表达式，例如: 2 或 Player.Tokens[Rage]]`
  * `Visibility`: `VisibilityPublic` (必须向全场展示)
  * `Ref`: `[指向 TokenType 或 StatusEffect 的关联，例如 TokenRef: Rage，无则填 None]`
  * `备注`: `[EffectChangeMorale 用于直接改士气；EffectReducePendingMoraleLoss 用于修改本次结算窗口的待扣士气]`
* **Effect[1]**: ...

#### 7. 延后结算配置 (Status Resolve Config, 可选)
* **StatusResolveConfigID**: `[可选；若技能只负责“放置状态牌”，真正效果在未来时点触发，则填写对应状态结算配置ID]`
* **示例**: `status_resolve_five_elements_bind`
```

---

## 📦 角色技能配置列表 (第一批次)

### 01. 天使 (Angel)

#### 【天使羁绊】 (Angel's Bond)
* **技能描述**：（每当你移除一个基础效果或是使用［圣盾］时）目标角色+1［治疗］。
* **1. 主干配置**：
  * **SkillID**: `skill_angel_bond`
  * **Category**: `Normal`
  * **Type**: `Passive`
  * **Timing**: `TimingOnFieldMarkChanged`
* **2. 前置条件**：
  * **PhaseLimit**: `None`
  * **RequireOrientation**: `None`
  * **HandLimit**: `None`
  * **RequireFieldMark**: `None`
  * **IsTurnLimited**: `false`
  * **RequireSourceType**: `SourcePlayer` (防 Bug 核心：必须是玩家主动造成的变动，过滤掉系统回合结束自然结算的移除)
  * **RequireOperator**: `OperatorSelf` (阵营溯源：这个主动行为的肇事者，必须是天使本人)
  * **CustomEventFilter**: `(MarkAction == 'Placed' && MarkType == 'HolyShield') OR (MarkAction == 'Removed')` (逻辑分支：只监听放置圣盾，或是移除任意基础效果)
* **3. 目标选择规则**：
  * **SelectType**: `Any`
  * **MinCount**: `1`
  * **MaxCount**: `1`
  * **Filters**: `None`
  * **【架构批注】**: 因为是 Passive 技能且 MinCount > 0，引擎在此处必定会触发 FSM 中断（WaitTarget），向玩家索要目标后，才会继续向下执行 Effect。
* **4. 费用消耗**：
  * `None` (被动触发，无额外消耗)
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectHeal`
    * `Target`: `TargetSelected` (此处提取的是刚刚中断索要到的目标，而非触发事件时的原始目标)
    * `Value`: `1`
    * `Ref`: `None`

#### 【天使祝福】 (Angel's Blessing)
* **技能描述**：（弃1张水系牌［展示］）指定目标玩家给你2张牌或指定2名角色各给你1张牌。
* **1. 主干配置**：
  * **SkillID**: `skill_angel_blessing`
  * **Category**: `Normal`
  * **Type**: `Magic`
  * **Timing**: `TimingActive`
* **2. 前置条件**：
  * **PhaseLimit**: `[ActionExecution]`
  * **IsTurnLimited**: `false`
  * **CustomExpression**: `None`
  * **RequireOperator**: `None` (【架构批注】：主动发动的技能不需要溯源监听，因为操作者必定是玩家本人)
* **3. 目标选择规则**：
  * **SelectType**: `Any`
  * **MinCount**: `1`
  * **MaxCount**: `2`
  * **Filters**: `None`
* **4. 费用消耗**：
  * **Discards**:
    * `Filter`: {ReqElement: Water} (要求水系)
    * `Count`: 1
    * `Visibility`: `VisibilityPublic` (必须展示牌面)
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectTransferCard` *(注: 将选定目标的牌转移给自身)*
    * `Target`: `TargetSelected`
    * `Value`: `Action.SelectedTargetCount == 1 ? 2 : 1` *(如果选了1人则给2张，选了2人各给1张)*
    * `Ref`: `None`
    * `Visibility`: `VisibilityHidden` (玩家给你牌的时候是暗给的，不需要向全场展示具体给了什么牌)

#### 【风之洁净】 (Wind Cleansing)
* **技能描述**：（弃1张风系牌［展示］）移除场上任意1个基础效果。
* **1. 主干配置**：
  * **SkillID**: `skill_angel_wind_cleansing`
  * **Category**: `Normal`
  * **Type**: `Magic`
  * **Timing**: `TimingActive`
* **2. 前置条件**：
  * **PhaseLimit**: `[ActionExecution]`
  * **CustomExpression**: `State.HasAnyStatusOnField() == true`
  * **RequireOperator**: `None` (【架构批注】：主动发动的技能不需要溯源监听，因为操作者必定是玩家本人)
* **3. 目标选择规则**：
  * **SelectType**: `Any`
  * **MinCount**: `1`
  * **MaxCount**: `1`
  * **Filters**: `RequireStatus != None`
  * **SubSelect **：
  * `SubType`: `FieldMark`
  * `SubMinCount`: `1`
  * `SubMaxCount`: `1`
* **4. 费用消耗**：
  * **Discards**: `Count: 1, Filter: {ReqElement: Wind}`
  * * `Visibility`: `VisibilityPublic` (指定为全场展示)
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectRemoveStatus`
    * `Target`: `TargetSelected`
    * `Value`: `1`
    * `StatusRef`: `Action.Targets[0].SelectedFieldCards[0]` （通过复合目标树的通用路径，精准提取玩家在二级菜单里选中的具体选择的基础效果对应的手牌)
    * `Visibility`: `VisibilityPublic`

#### 【天使之歌】 (Angel's Song)
* **技能描述**：［回合限定］［水晶］（在你的回合开始前发动）移除场上任意1个基础效果。
* **1. 主干配置**：
  * **SkillID**: `skill_angel_song`
  * **Category**: `Ultimate`
  * **Type**: `Response`
  * **Timing**: `TimingOnTurnStart` *(对应"回合开始前")*
* **2. 前置条件**：
  * **PhaseLimit**: `[TurnBeforeStart]`
  * **IsTurnLimited**: `true`
  * **CustomExpression**: `State.HasAnyStatusOnField() == true`
* **3. 目标选择规则**：
  * **SelectType**: `Any`
  * **MinCount**: `1`
  * **MaxCount**: `1`
  * **RequireStatus**: `null`
  * **SubSelect **：
  * `SubType`: `FieldCard`
  * `SubFilter`: `FieldCard.StatusMeta != nil && FieldCard.StatusMeta.Class == Basic`
  * `SubMinCount`: `1`
  * `SubMaxCount`: `1`
* **4. 费用消耗**：
  * **Stones**: `[{Type: Crystal, Amount: 1}]`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectRemoveStatus`
    * `Target`: `TargetSelected`
    * `Value`: `1`
    * `RefKind`: `FieldCardID`
    * `Ref`: `Action.Targets[0].SelectedFieldCards[0]`
    * `Visibility`: `VisibilityPublic` (法术大招明牌结算，全场可见)

#### 【神之庇护】 (Divine Protection)
* **技能描述**：X个［水晶］为我方抵御X点因法术伤害而造成的士气下降。
* **1. 主干配置**：
  * **SkillID**: `skill_angel_divine_protection`
  * **Category**: `Ultimate`
  * **Type**: `Response`
  * **Timing**: `TimingOnDamageTaken`
* **2. 前置条件**：
  * **PhaseLimit**: `[CombatDraw]` *(法术伤害结算摸牌/爆牌判定士气时)*
  * **CustomExpression**: `Combat.IsMagic == true && Event.PendingMoraleLoss > 0`
* **3. 目标选择规则**：
  * **SelectType**: `None`
  * **SelectedValueRule**: `1 <= Action.SelectedValue <= Event.PendingMoraleLoss`
* **4. 费用消耗**：
  * **Stones**: `[{Type: Crystal, Amount: Action.SelectedValue}]` *(动态消耗玩家选取的X值；由 SelectedValueRule 限制上限)*
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None` *(该技能使用数值抵消，不使用全免型 Tag，避免部分抵御被误实现为全部抵御)*
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectReducePendingMoraleLoss`
    * `Target`: `TargetCurrentEvent`
    * `Value`: `Action.SelectedValue` *(将待扣士气减少 X；引擎内部执行 `PendingMoraleLoss = Max(0, PendingMoraleLoss - Value)`)*
    * `Ref`: `None`

---

### 02. 狂战士 (Berserker)

#### 【狂化】 (Berserk)
* **技能描述**：你发动的所有攻击伤害额外+1。（攻击命中时②，若你的手牌>3）本次攻击伤害额外+1。
* **1. 主干配置**：
  * **SkillID**: `skill_berserker_berserk`
  * **Category**: `Normal`
  * **Type**: `Passive`
  * **Timing**: `TimingOnAttackDeclared` / `TimingOnHitCheck`
* **2. 前置条件**：
  * **PhaseLimit**: `None`
  * **CustomExpression**: `Combat.SourceID == Self.UserID` *(攻击来源是自己即可，覆盖主动攻击与应战攻击)*
* **3. 目标选择规则**：
  * **SelectType**: `None`
* **4. 费用消耗**：
  * `None`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]** *(对应"所有攻击伤害额外+1")*:
    * `EffectType`: `EffectAttackDamageModifier`
    * `Target`: `TargetCurrentCombat`
    * `Value`: `1`
    * `Condition`: `Event.TriggerHook == TimingOnAttackDeclared`
  * **Effect[1]** *(对应"命中且手牌>3额外+1")*:
    * `EffectType`: `EffectAttackDamageModifier`
    * `Target`: `TargetCurrentCombat`
    * `Value`: `1`
    * `Condition`: `Event.TriggerHook == TimingOnHitCheck && Self.HandCount > 3 && Combat.IsHit == true`

#### 【撕裂】 (Tear)
* **技能描述**：［宝石］攻击命中后发动②，本次攻击伤害额外+2。
* **1. 主干配置**：
  * **SkillID**: `skill_berserker_tear`
  * **Category**: `Ultimate`
  * **Type**: `Response`
  * **Timing**: `TimingOnHitCheck`
* **2. 前置条件**：
  * **PhaseLimit**: `[CombatHitCheck]`
  * **CustomExpression**: `Combat.SourceID == Self.UserID && Combat.IsHit == true` *(攻击命中即可，覆盖主动攻击与应战攻击)*
* **3. 目标选择规则**：
  * **SelectType**: `None`
* **4. 费用消耗**：
  * **Stones**: `[{Type: Gem, Amount: 1}]`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectAttackDamageModifier`
    * `Target`: `TargetCurrentCombat`
    * `Value`: `2`
    * `Ref`: `None`

#### 【血腥咆哮】 (Bloody Roar)
* **技能描述**：作为主动攻击打出时发动，若攻击的目标拥有的［治疗］为2，则本次攻击强制命中。
* **1. 主干配置**：
  * **SkillID**: `skill_berserker_bloody_roar`
  * **Category**: `Unique`
  * **Type**: `Response`
  * **Timing**: `TimingOnAttackDeclared`
* **2. 前置条件**：
  * **PhaseLimit**: `[CombatDeclare]`
  * **CustomExpression**: `Combat.SourceID == Self.UserID && Combat.IsActiveAttack == true && Combat.AttackCard.TemplateID == "card_berserker_roar" && Target.Heal == 2`
* **3. 目标选择规则**：
  * **SelectType**: `None`
* **4. 费用消耗**：
  * `None`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `ForceHit`
* **6. 执行效果序列**：
  * `EffectNone` (通过 Tag 劫持系统状态)

#### 【血影狂刀】 (Blood Shadow Blade)
* **技能描述**：作为主动攻击打出时发动●若命中后②对手的手牌为2，本次攻击伤害额外+2。●若命中后②对手的手牌为3，本次攻击伤害额外+1。
* **1. 主干配置**：
  * **SkillID**: `skill_berserker_blood_blade`
  * **Category**: `Unique`
  * **Type**: `Response`
  * **Timing**: `TimingOnHitCheck`
* **2. 前置条件**：
  * **PhaseLimit**: `[CombatHitCheck]`
  * **CustomExpression**: `Combat.SourceID == Self.UserID && Combat.IsActiveAttack == true && Combat.AttackCard.TemplateID == "card_berserker_blade" && Combat.IsHit == true`
* **3. 目标选择规则**：
  * **SelectType**: `None`
* **4. 费用消耗**：
  * `None`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectAttackDamageModifier`
    * `Target`: `TargetCurrentCombat`
    * `Value`: `Target.HandCount == 2 ? 2 : (Target.HandCount == 3 ? 1 : 0)`
    * `Ref`: `None`

---

### 03. 封印师 (Sealer)

#### 【法术激荡】 (Spell Surge)
* **技能描述**：（［法术行动］结束时发动）额外+1［攻击行动］。
* **1. 主干配置**：
  * **SkillID**: `skill_sealer_spell_surge`
  * **Category**: `Normal`
  * **Type**: `Response`
  * **Timing**: `TimingOnActionEnd`
* **2. 前置条件**：
  * **PhaseLimit**: `[ActionEnd]`
  * **CustomExpression**: `Action.CurrentType == Magic`
* **3. 目标选择规则**：
  * **SelectType**: `None`
* **4. 费用消耗**：
  * `None`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectAddAction`
    * `Target`: `TargetSelf`
    * `Value`: `1` *(表示 1 次)*
    * `Ref`: `Action_Attack` *(标记额外行动的类型为攻击)*

#### 【封印破碎】 (Seal Break)
* **技能描述**：［水晶］将场上任意一张基础效果牌收入自己手中。
* **1. 主干配置**：
  * **SkillID**: `skill_sealer_seal_break`
  * **Category**: `Ultimate`
  * **Type**: `Magic`
  * **Timing**: `TimingActive`
* **2. 前置条件**：
  * **PhaseLimit**: `[ActionExecution]`
  * **CustomExpression**: `State.HasAnyStatusOnField() == true`
* **3. 目标选择规则**：
  * **SelectType**: `Any`
  * **MinCount**: `1`
  * **MaxCount**: `1`
  * **Filters**: `RequireStatus != None`
* **4. 费用消耗**：
  * **Stones**: `[{Type: Crystal, Amount: 1}]`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectRemoveStatusToHand` *(注: 将基础效果回收到手牌)*
    * `Target`: `TargetSelected`
    * `Value`: `1`
    * `Ref`: `Target.SelectedStatus`

#### 【五系束缚】 (Five Elements Bind)
* **技能描述**：［水晶］将五系束缚放置于目标对手面前，该对手跳过其下个行动阶段。在其下个行动阶段开始前他可以选择摸（2+X）张牌来取消五系束缚的效果。X为场上封印的数量，X最高为2。不论效果是否发动，触发后移除此牌。
* **1. 主干配置**：
  * **SkillID**: `skill_sealer_five_elements_bind`
  * **Category**: `Exclusive`
  * **Type**: `Magic`
  * **Timing**: `TimingActive`
* **2. 前置条件**：
  * **PhaseLimit**: `[ActionExecution]`
  * **CustomExpression**: `None`
* **3. 目标选择规则**：
  * **SelectType**: `Enemy`
  * **MinCount**: `1`
  * **MaxCount**: `1`
* **4. 费用消耗**：
  * **Stones**: `[{Type: Crystal, Amount: 1}]`
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectPlaceStatus`
    * `Target`: `TargetSelected`
    * `Value`: `1`
    * `Ref`: `Status_FiveElementsBind`
* **7. 延后结算配置**：
  * **StatusResolveConfigID**: `status_resolve_five_elements_bind`
  * **ResolveMoment**: `ResolveOnHolderNextBeforeAction` *(在持有者“下个行动阶段开始前”触发一次)*
  * **ResolveMode**: `Choice` *(由持有者二选一)*
  * **Choice[A]**: `DrawToCancel` -> `EffectDrawCard(TargetSelf, 2 + Min(2, State.CountElementalSealsOnField()))`
  * **Choice[B]**: `SkipAction` -> `SystemOp: SkipCurrentActionPhase`
  * **RemoveOnResolved**: `true` *(不论选 A/B，结算后移除五系束缚牌)*
  * **TimeoutFallbackChoice**: `SkipAction` *(倒计时未选择时默认执行跳过行动)*

#### 【水/火/地/风/雷之封印】 (Elemental Seals)
* **技能描述**：（将对应封印放置于目标对手面前）该对手获得（直到他从手中打出或展示出对应系别牌时强制触发）对他造成3点法术伤害③，触发后移除此牌。
* **1. 主干配置**：
  * **SkillID**: `skill_sealer_elemental_seal` *(可统一处理或分系别配置)*
  * **Category**: `Unique`
  * **Type**: `Magic`
  * **Timing**: `TimingActive`
* **2. 前置条件**：
  * **PhaseLimit**: `[ActionExecution]`
  * **CustomExpression**: `Combat.AttackCard.TemplateID == "card_sealer_seal_water"` *(等)*
* **3. 目标选择规则**：
  * **SelectType**: `Enemy`
  * **MinCount**: `1`
  * **MaxCount**: `1`
* **4. 费用消耗**：
  * `None` (打出此牌作为动作本身)
* **5. 战斗与结算劫持标记**：
  * **Tags**: `None`
* **6. 执行效果序列**：
  * **Effect[0]**:
    * `EffectType`: `EffectPlaceStatus`
    * `Target`: `TargetSelected`
    * `Value`: `1`
    * `Ref`: `Status_ElementalSeal_Water` *(等)*
* **7. 延后结算配置**：
  * **StatusResolveConfigID**: `status_resolve_elemental_seal`
  * **ResolveMoment**: `ResolveOnHolderCardPlayedOrRevealed` *(在持有者打出/展示手牌时监听)*
  * **ResolveMode**: `Auto` *(满足条件后强制触发，无玩家选择)*
  * **TriggerCondition**: `PlayedOrRevealedCard.Element == Status.BoundElement`
  * **OnResolved**: `EffectDamage(TargetSelf, 3)` *(以状态持有者为结算对象，造成3点法术伤害③)*
  * **TriggerLimit**: `1`
  * **RemoveOnResolved**: `true` *(触发后移除此牌)*

---
*注：由于全部角色（>30个）与技能（>150条）数目庞大，为了确保每一条配置都精确对齐Go结构体定义且不产生截断，本文件暂录入了【模板】以及【第一批次：天使、狂战士、封印师】的范例。您可以基于该文档进行评估或开发测试。如果需要，后续可通过脚本提取或分批次补充剩余角色的技能配置！*
