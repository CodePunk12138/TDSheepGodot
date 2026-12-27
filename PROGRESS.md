# 每日进展

项目整体方向见 [项目计划](PROJECT_PLAN.md)。

> **暂停自动续跑／最终冻结（2026-12-27）**：用户已要求暂停，lead 已暂停自动续跑。这是本轮最后一次更新，**最后可信正式基线为 221（W4 最终冻结）**；此后不再启动新的验证、修改或自动续跑，既有待办不因本次记录而视为完成。

## 2026-12-27

### 更正：本轮受管噩梦实现已回滚

- 经用户决定，本轮新增的“受管噩梦模式”实现已整体回滚，仅保留正常前线工作。公开每日进展同步撤回相关噩梦功能条目：这些内容不再是当前版本的功能，原条目记录的测试通过数字只代表回滚前状态。本次只更正当前文档，不重写 git 历史。
- 撤回范围包括：噩梦整局模型、局间与结算服务、大本营噩梦入口／状态面板／票券与宝箱流程、噩梦专用存档字段与独立存档命名空间、独立噩梦币与五种 fresh 噩梦塔表、即时建塔／升级、独立噩梦 HUD 与美梦点动画、塔份额／击杀归因及升级经验需求调整、受管真实战斗接线（只读记录器、会话、固定波次、离线重放、自动结算回写）及其专项测试。
- 正常前线的每日进展继续保留（见 2026-12-25 及更早）。噩梦规则与数据的只读调研仅作内部研究资料，不代表可玩的噩梦模式。

### 正常前线进展（2026-12-27 更新）

- **回归基线（2026-12-27 08:53 更新，最终冻结正式221）**：回滚后正常清单 `tools/verify/run_key_tests.ps1` 正式全量（**-Workers 4，WALL 253.650s**，dispatch 253.223s；worker 各56/55/55/55项，elapsed 合计999.247s）**221通过／0失败／共221，runner exit0；SCRIPT ERROR 0**（隔离临时 APPDATA，每 worker 独立 TEMP／APPDATA／日志，221份逐项日志全部 PASS；**逐日志实际扫描 SCRIPT ERROR=0，无 exit0 带 SCRIPT 假PASS**）。在正式218基础上新增 `cuss_silence_targets_check`（PASS35／0ERROR）、`enemy_hover_glow_check`（PASS38／0ERROR）、`tower_hover_aura_highlight_check`（PASS34／0ERROR）；更新既有 `tower_hover_range_check` PASS44（本轮0ERROR）、`field_attack_integer_order_check` PASS1（本轮带1条退出resources ERROR）等。**最后可信正式基线=221；用户已要求暂停自动续跑，由lead暂停，此为最终冻结记录，此后不再启动新验证或改动。** **不是 ERROR-free**：逐项日志 `ERROR:` 共 **49行／34个测试** = 29条 resources-still-in-use（29测试）＋4条 RID leaked（4测试：burn_cold_math、tower_skill_behavior、prop_blocker、flying_path）＋16条非泄漏（7测试：projectile 4、save_coordinator 负例1、m0e 1、tower_skill_package 3 共9条旧稳定＋`save_boundary_check`／`battle_run_context_injection_check` 各1条 P1-1 拒绝预期＋`battle_upgrade_quote_check` 5条 P2-1a 坏报价负例；类别有重叠）；**SCRIPT ERROR 0**；WARNING 478行；退出资源告警待清理。与正式218相比 ERROR45→49（resources25→29）、errorful31→34、WARNING468→478、rows218→221；新3项均0 ERROR／WARN2。
- **隔离口径说明（2026-12-27，最终冻结221）**：正式全量 runner 使用独立临时 APPDATA／TEMP（221份逐项日志在隔离目录；Workers4 各 worker 独立 TEMP／APPDATA／日志）；本轮真实 userdir 指纹前后完全相同（24文件／最新03:36:00、无新增），runner 未改写它。此前03:32–03:36的 GUI 写入已由用户确认是其本人手动启动测试造成，不是隔离失败、不作污染；正式 runner 仍写独立临时 APPDATA。本次文档更新不改动真实存档。
- **回归加速（opt-in，最终冻结221已采用）**：188项串行基线约603s；`tools/verify/run_key_tests.ps1` 支持显式 **`-Workers N`（1..16，默认仍1）**。正式221全量用 **`-Workers 4`**：**WALL 253.650s**（dispatch 253.223s；worker 各56/55/55/55项，elapsed 合计999.247s），221通过／0失败／0 SCRIPT ERROR；每 worker 独立临时 TEMP／APPDATA／日志。更早正式218 250.799s、215 242.256s、211 215.371s、208 214.402s、204 207.083s、201 219.112s、清理后最终200 216.647s（不同集合）、清理前旧200 198.179s、199 192.657s、197 195.219s、193 189.265s、191 193.032s；两轮188 184.8s／187.4s；串行188约603s。本轮较218慢，机器波动，无FAIL/SCRIPT，不作性能结论、不称 ERROR-free；默认仍1。**最终冻结后不再运行新验证。**
- **回归清单清理阶段1＋阶段2已完成并纳入最终基线**：阶段1移除 `nightmare_exp_check`（独有 flags 断言并入 `save_boundary_check`，旧文件留历史）；**阶段2退役 `gem_effect_check`（`light_chance` 不变量并入 `gem_combat_behavior_check`）与 `wave_logic_check`（`Summon_Z5` 真实召狼死亡集成迁 `summon_wave_clear_check`、弱→强毒迁 `status_tiers_check`），旧文件保留历史**；新增 `game_info_wolf_stock_hover_check`、`wave_interval_check`；正式201追加 `trap_wall_persistent_target_check`；正式204追加 `hud_progress_tooltip_check`、`shengdan_cold_data_check`、`link_order_check`；正式208追加 `game_info_grade_hover_check`、`hit_damage_integer_order_check`、`enemy_hp_number_check`、`damage_float_check`；正式211追加 `dot_damage_gate_check`、`enemy_click_flash_check`、`game_info_no_difficulty_label_check`；正式215追加 `item_wave_gate_data_check`、`item_chain_gate_check`、`game_info_start_tooltip_dynamic_check`、`enemy_hover_aiming_check`；正式218追加 `enemy_hover_hp_slot_check`、`field_attack_integer_order_check`、`tower_hover_range_check`；**最终冻结221再追加 `cuss_silence_targets_check`、`enemy_hover_glow_check`、`tower_hover_aura_highlight_check`**。**最终冻结221=清理后最终200新集合＋21项后续新增，manifest仍不含 nightmare_exp_check／gem_effect_check／wave_logic_check**；此前可信递进为191→…→清理后最终200；无效190轮（并发写入污染）未纳基线。清理后最终200迁移W4为 gem_combat PASS1、status_tiers PASS16、summon_wave PASS12 均0 ERROR；正式221中gem_combat PASS1/0ERROR、status_tiers PASS16/0ERROR、summon_wave PASS12/0ERROR。**旧非manifest `cursor_hover_check` 已于218退役为SKIP（exit0/SKIP1/PASS0/0SCRIPT；旧假PASS带SCRIPT错误不采），不纳manifest、不计PASS。** `contracts_check`／`battle_entry_check` 已随 G 改 fail-closed；其他审计候选（`hud_skin_check` 等保留）待另批，不称审计全面结束。**用户已要求暂停自动续跑（lead已暂停）：本轮之后不再启动新验证、修改或自动续跑。**
- **黑宝石 ComAP 时序**：连击追加弹不再与主射堆在同一 tick，改为按 0.08 秒（40ms 逻辑步长下 2 步）逐发追加，且每发后重置冷却。新增 `combo_attack_timing_check`，以真实 `hei3` 哨塔和手推 tick 验证主射、追加弹时点及末发后下一轮主射。近似边界：单次推进 `steps>1` 时批量补发与冷却重置较原版逐 tick 有 ≤1 tick 差，目标提前失效时会取消剩余追加弹，不宣称完全逐帧等价。
- **怪物离地阴影**：阴影 alpha 与 scale 改按原版 `LayerShadow` 高度公式 `clamp((4000-height)/4000, 0, 1)` 随离地高度衰减，落地恢复；`flying_path_check` 旧固定系数断言同步更新，新增 `enemy_shadow_height_check`。
- **隐身时阴影同步淡出**：原版 `LayerShadow` 的 `resourceObj.alpha` 也包含 HideSkill 隐身淡出；`systems/enemy_view.gd` 的 `shadow_render_metrics()` 现将 `presentation.invisible_alpha` 乘入阴影纹理缩放与透明度，保留既有出场通道与离地 `height/4000` 衰减。地面、飞行（Fly）、空降（Airborne）阴影随隐身约 1 秒线性淡到 10%、解除后约 1 秒恢复；不改 EnemyPresentation、计时、伤害、数值或资源。`invisible_fade_check` 更新旧“仅狼身/气球”契约，覆盖地面 .55→.1→恢复、Fly1100×隐身、Airborne2000→0 叠加、HP/状态/通道隔离。Round175 改用原版共享阴影贴图后，`invisible_fade_check`、`enemy_shadow_height_check` 在正式221中各 **30行 PASS、0 ERROR**；整体回归口径仍不是 ERROR-free，见上。
- **陷阱配置对齐**：`data/traps.json` 对照原版 `properties.snarp` 对齐 18 处字段——16 处 `cooldown`（含补齐缺省 0.1 秒，`dicicao1-4` 改 0.5 秒、`bushoujia1/2` 0.1 秒、`bushoujia3/4` 3.0／3.5 秒等），加 `bushoujia1.stun` 0.4 秒、`guoqing1.knockback_cells` 0.5 格；新增 `trap_data_check` 校验 20 条陷阱的冷却／次数／伤害／控制及商店目录引用。陷阱近似映射等其他数据缺口未动，不宣称全部原版化。
- **狼群空仓 HUD**：正常前线普通波备战且 `WaveGather.available<=0` 时，右下狼群面板改显问号狼（`set_grade(6)`），Start／Auto／Pay 三键禁用并显示既有灰态，Start tooltip 沿用 `WaveGather.status_text` 倒计时；只读现有库存数据，不调用 `consume`、不改价格／自动调度／存档，Boss、战斗中、auto_waves、已结束等原分支不变。新增 `wolf_stock_empty_hud_check`（18 条断言）。口径：空仓判断与倒计时用项目现有 `WaveGather` 数据，不是重做原版狼群刷新或库存算法。
- **模式架构 P1-0：纯契约、零热路径**：新增 `systems/modes/` 的 `BattleRunContext`、`BattleModeRegistry`、`BattleModeDriver`、升级报价／清波事实及前线委派壳等纯 `RefCounted` 契约，注册表只登记正常前线；P1-0 切片本身不接入现有战斗 Runtime／热路径，不改既有业务、存档、UI 或事件顺序，nightmare 未注册（后续 P1-1 注入见下）。新增 `battle_mode_contract_check`、`frontline_mode_driver_check`。这只是后续接缝的契约骨架，不代表模式迁移已完成或噩梦可玩。
- **狼群新波徽章 0.2 秒入场缩放**：正常前线每次真实开波（`runtime.events.wave_started`）后，狼群信息面板的难度徽章按原版 `showWaveInfo` 从 0.4 倍以 0.2 秒二次 easeOut 回到目标尺寸；普通波、Boss、随机 Boss 均适用。首次进入、同波刷新、金币刷新、空仓问号切换／到账恢复、`stop_wave` 回退不触发；撤波后同波重开仍播。只改 UI 的 `ui/game_info_panel.gd` 与 `systems/battle_hud.gd`，不改难度数值、贴图、文字、战斗规则或存档。新增 `game_info_grade_pop_check`：**31行 PASS、0 FAIL、0 ERROR**（32→31：删旧 DifficultyLabel 断言后；其余真实grade／pop断言保留）；正式221中0 ERROR（215为0、218曾带1，逐轮波动），不称整体无错。
- **散弹塔 DivAP 多目标语义修复**：真实 `sandanta` 基础弹改回 1 发，DivAP 的额外弹只分给未被主弹选中的不同目标，最多合计 3 个目标；目标数为 1／2／3／4 时实际发射数依次为 **1／2／3／3**，不重复瞄准同一目标，未被瞄准者不掉血，被瞄准者各受一次等量伤害。展示与战斗解耦：`display_projectile_count=3` 让 HUD 仍显示「弹3」、剪影仍为 `SCATTER`，不把展示弹数再当作战斗弹数；非 DivAP 的主弹扇形、Combo、ScaAP、ThoAP、宝石加弹路径保持原样。新增 `divap_target_shortfall_check` 已纳入正式221清单且该项 0 ERROR（215为0、218曾带1，清理前旧200曾带1，逐轮波动）；相关14项回归复跑全部通过。
- **EndMap 静态只读数据目录**：新增只读 `data/endgame_score.json` 与 `EndgameScoreCatalog`，只收录可静态证实的 `EndMap="m11"`、既有 `pass_score`（47 图已在 `data/levels.json`，m11=2400）及原版狼难度 `wolf_hard_ness` 6 档 `add_score/desc`；提供终点图判定、奖章档位夹取与分数上限等只读查询。**不填 `unlimited_award` 或累计 `score`**：前者只有动态玩家数据样本、没有 m11 的真实值，不能把别的图取到的 1 当默认；后者无法从静态表恢复。缺失时返回 null，绝不伪造进度、奖章或 `unlimited_award`。无生产调用、不改 UI／存档；新增 `endgame_score_catalog_check`（269 项断言）在正式221中通过且 0 ERROR。
- **模式架构 P1-1：每场 Runtime 注入自己的 context**：在 P1-0 契约之上，`BattleSceneRoot._init` 仅在每场入口调用一次 `GameSession.issue_run_context()`，成功才 `BattleRuntime.new(self, ctx)`；Runtime 构造时即持有本场独立、不中途更换的 `run_context`／driver／`run_id`，新场景或重试各自新建。前线旗标下的既有非噩梦路径（普通、挑战、防线、回看等）签发 frontline context；**nightmare 旧旗标／旧入口在 SceneRoot 直接拒绝**（`push_error` 记录原因，不建 Runtime、不进入 setup、不写存档），`nightmare_exp_check`、`save_boundary_check` 同步改为拒绝契约。**该切片仍零 driver 业务热路径调用**：当时升级报价／清波结算等事件都未迁给 driver（后续 P2-1a 只迁普通升级报价，见下）。经济、波次、结算、存档规则未改；旧的全局读取仍在，不称战斗已完全去 `GameSession` 化，也不代表模式迁移完成或噩梦可玩。新增 `battle_run_context_injection_check` 已入正式221清单（正式221中含 1 条预期拒绝 `ERROR`，属有意负例）。
- **怪物阴影改用原版共享贴图**：阴影不再用近似硬边圆，改绘制原版 65×50 的 `assets/shared/shadow.png`；纹理统一缩放为 `width/1000 × effective_alpha`（`effective_alpha` 由离地高度、出场、隐身系数共同决定），`modulate` 只乘 `effective_alpha`，并保留死亡时原版的放大淡出；缺 `width` 时按现有体型半径回退。`shadow_metrics()` 改为 `shadow_render_metrics()` 返回（纹理缩放，alpha）；不改伤害、计时或资源规则。既有 `invisible_fade_check`、`enemy_shadow_height_check` 更新后正式221各 **30行 PASS、0 ERROR**。
- **狼群满仓时狼头停首帧**：`wolves_left >= WaveGather.capacity(map_id)` 时右下狼群面板的狼头动画停在首帧；未满或空仓恢复循环播放，未满刷新不重启计时。只读现有 `WaveGather` 数据做 UI 投影，不改消费／补货／容量／存档，也不动难度入场缩放与空仓问号／三键灰态。新增 `game_info_wolf_head_stock_check`（25 子断言＋汇总）正式221中 **26行 PASS、0 FAIL、0 ERROR**。
- **ThoAP 穿透总命中＝throughoutNum＋1**：按原版 `Bullet.hitMonster` 首目标计入命中列表的语义，保留 `pierce_count=throughoutNum` 原值，把收弹条件由 `>=` 改为 `>`（首目标之外再穿 N 个）。真实波动塔 ThoAP1（skillLevel10，`pierce_count=10`）对一线上的 10／11／12 只真实敌人实测命中 **10／11／11** 个，第12个不掉血；未改弹速、命中半径、方向、衰减或其它弹道。新增 `thoap_pierce_total_check` 正式221中 PASS，但带 **1 条退出 resources ERROR**（218为0，215曾带1，208为0，201曾带1，清理前旧200为0，逐轮波动）。
- **架构 P2-1a：普通升级报价迁至 FrontlineLegacyPort**：把普通塔升级规则报价从 `BattleBuild` 移入 `FrontlineLegacyPort.quote_upgrade(tower)`（非攻击／满级返回原拒绝原因；允许时给金币费用、0 经验与旧计时秒数；报价只读无副作用）。`BattleBuild.upgrade_selected` 一次命令只取一份 `runtime.run_context.driver.quote_upgrade(tower)` 并校验，允许后仅 **一次 `economy.spend()`、一次 `tower.begin_upgrade()`**，保留原音效／replay／refresh／save 顺序；坏报价 `push_error` 且零副作用。不改升级数值、经济公式、WorkerPool、胜败、波次、存档；当时清波等其它业务仍未迁给 driver（后续 P2-3 见下）。新增 `battle_upgrade_quote_check` 正式221中 PASS，其中 **5 条故意坏报价拒绝 `ERROR`**（1条 null 报价＋4条不支持报价）为预期负例；本轮另带 **1 条退出 resources ERROR**（合计 ERROR 6行＝5条预期＋1条资源噪声；218为无资源泄漏），逐轮波动。P2-1a 仅完成平台侧报价与执行，当时的 UI 自读旧价／Wallet／经验分支作为遗留过渡，已由 P2-1b 收口（见下）。
- **架构 P2-1b：升级报价的 UI 投影收口**：`BattleHud.setup()` 把本场 `runtime.run_context.driver.quote_upgrade` 作为 provider 注入 GameHUD；HUD 与塔详情每次可见显示刷新（选塔、金币变化、读价刷新、调试升级等）只取当次只读 quote，并用 `hud.gold` 镜像合成价格与可点灰态，不再自行调用 `can_upgrade/get_upgrade_cost/Wallet.gold` 或旧经验分支，也不自算费用／资格／时长。金币足额显示「升级 N 金币」并可按、差 1 金即灰；`allowed=false` 显示拒绝原因；null／非 gold／经验成本非0／负费用／非有限时长等坏报价 fail-closed（禁用、不显示价格、提示不可用）。点击升级仍只发原来的 `upgrade_requested` 信号，由 `BattleBuild` 重取该场唯一 quote 后做唯一一次扣款与 `begin_upgrade`，UI 不传 quote、不扣款；`×10` 保持发 10 次信号并各自独立成功。只改 `systems/battle_hud.gd`、`ui/hud.gd`、`ui/tower_detail_panel.gd`，未改规则／数值／存档。新增 `tower_upgrade_ui_quote_check`：正式221中 **35行 PASS、0 FAIL**（34子断言＋汇总），带 **1 条退出 resources ERROR**（218为0；清理前旧200曾带1、188／191亦曾1、199为0，逐轮波动）；串行验收0 ERROR。旧16项相关回归通过。**P2 升级报价的 UI 投影现已收口**；当时其它模式与清波等接缝尚未迁移（后续 P2-2／P2-3 见下）。
- **敌人 HP 默认确定**：`EnemyData.hp_variance` 默认 0.1→0.0；`enemy.gd` 仅在显式 `hp_variance>0` 时才用 `BattleRng` 随机浮动，默认／0 时 factor=1，不改变 max_hp 或 RNG 序列；`data/enemies.json` 现无显式 hp_variance 条目。普通与 Boss 默认均按原版确定 HP 公式（难度、等级、Boss 0.8、召唤／变身／转生路径未改）。新增 `enemy_hp_determinism_check`：正式221中 PASS，但带 **1 条退出 resources ERROR**（218为0 ERROR，215曾带1，208为0，204曾带1，清理后最终200为0，199曾1，193为0，逐轮波动）；真实 spawn 的普通怪与 Boss 各12只同难度 max_hp 全相等并与公式吻合。
- **敌方血条 BloodSlot：原版米金边框、灰阶双色CT主条与暗琥珀尾mask**：主条为原版 **shape152 灰阶双色 CT 纹理**（`assets/shared/hp_slot_block_source.png` 原字节 26×5 RGBA，派生 `hp_slot_block_green/yellow/red.png` alpha同源；高光204→绿 `(82,255,82)`／黄 `(255,255,42)`／红 `(255,82,82)`，暗部51→`(6,226,6)`／`(206,206,0)`／`(226,6,6)`）；按血量严格 `>2/3` 绿、`>1/3` 黄、否则红三档选纹理，`draw_texture_rect` 按真实HP比例宽×6高缩宽（旧平涂 draw_rect 已删）。**暗琥珀尾**改原版 CT mask：新增 `assets/shared/hp_slot_cut_amber.png`（26×5 RGBA，非透明像素 RGB 固定 `(91,62,0)`、alpha逐像素同source，128非零／19档alpha；**仍单色暗琥珀、不是渐变，只恢复原版圆角／抗锯齿软边**）；tail由纯色 draw_rect 改 `draw_texture_rect`，按 `cut_width×6`、白RGB仅fade_alpha，位于主条之下。层序仍 **tail→双色主条→米金／受击红27×6 frame最后覆盖**，内部透明不补黑、modulate只alpha；不改时序／宽度／状态／HP规则；来源 `assets/shared/hp_slot_block_SOURCE.md`／`hp_slot_frame_SOURCE.md` 已更新并import。`enemy_hp_slot_style_check` 正式221 **35行 PASS、0 ERROR**（34断言＋汇总）；`enemy_hp_slot_visibility_check` 见下。
- **架构 P2-2：终局与结算的唯一门**：`BattleResult.on_victory/on_defeat` 统一进入原子终局门——若已 ENDED 直接返回；用原 overlay 得出 `scope`／`was_boss_phase`，`set_ended()` 先封 phase，构造唯一 `BattleRunEndedFact`（含本场 `run_id`）并只调本场 driver 的 `on_run_ended(port, fact)` 一次；driver 返回后才发出 `level_ended` 作为 after-commit 纯通知。旧胜利／失败结算体迁入 `FrontlineLegacyPort`：挑战沿用旧策略，防线按 `LEGACY_AS_TODAY` 保持原行为，回看不产 fact 也不调 driver；旧奖励／进度／档案等 Meta 服务仍照常执行。`BattleSceneFlow.persist_and_leave` 在已终结后只 flush BattleSave／Wallet／GemInventory，不二次保存或重写余额；未终结离场保持原保存流程。`BattleResultPort` 仅新增 `freeze_enemies`／`build_clear_record`／`build_outcome` 三个窄方法。未改伤害／死亡／波次触发、奖励数值、Meta／Waves／Economy／Save／Registry 等；该切片只迁终局，当时波次结算与其它接缝仍未迁（后续 P2-3 见下）。新增 `battle_run_end_ownership_check`（fake legacy ownership：driver 恰收一次 fact、after-commit 顺序、默认无额外奖励保存、重复终局无副作用、生产 port 只结算一次等）正式221中 PASS，但带 **1 条退出 resources ERROR**（215为0 ERROR，208曾带1；清理后最终200为0，199曾1，197为0，逐轮波动）；关键31项相关回归通过。
- **普通 Slow 只按 slow 抗性缩放幅度**：`systems/enemy_status.gd` 的 `apply_slow` 仅将 `resistance_multiplier("slow")` 应用于减速幅度，状态时长保持传入的原始 duration（不再被 frost 抗性缩短）；ResistFrost／WeakFrost 不再影响普通减速。当前数据没有 slow 抗性技能，带 ResistFrost 的 `H_xtxl` 与 WeakFrost 的 `baozul` 均按 `apply_slow(0.5,2.0)` 获得 0.5 幅度／2.0 秒且速度减半；BurnCold 的 frost `cold_slow`／冰伤路径、`slow_tiers` 等结构未改。新增 `slow_resistance_kind_check` 正式221 PASS、0 ERROR。
- **BloodSlot 血条生命周期、延迟尾条与受击帧**：血条初始隐藏；实际 HP 变化立即显示主彩条，0.4 秒受击保持→5 秒等待→0.2 秒线性 alpha 淡出到 0；等待或淡出中再次受伤重置整窗。暗琥珀尾mask `(91,62,0)`（原版cut轮廓软边，单色非渐变）仅尾宽>主宽才露出；普通变化延迟 0.1 秒后以 0.4 秒从当前尾值线性追新，hp≤0 无延迟；中途伤／治从当前尾值接管不跳回，首次以变化前比例为起点（半血出生／分身不从满条误追）；回血尾增长被主条遮住。**受击 0.4 秒红框**复用既有 HIT_HOLD 相位（不新计时，不改 .4／5／.2、尾条、写入、输入或伤害）：真实 HP 变化／治疗／复活即切红色原版 frame，0.4 秒后进等待自动换回米金原帧并熄灭，等待／淡出再触发重置；隐藏／reset／无效路径不亮，满血治疗不重置已亮窗口。主条为原版灰阶派生CT三档纹理，尾条为原版CT mask暗琥珀纹理，米金／红 frame 最后叠在主条与尾条之上并按槽宽×6拉满，透明内部不补黑；alpha 继承 appearance×slot、hp_hidden、隐身与 Fly。显式通知只在真实写 HP 后（damage 实际掉血、heal after>before、_revive 实际变化，传 old/new 比例）；无效／免疫／未掉血／Burst -1／满血或死亡治疗／新建 spawn 不触发。未改 `enemy.gd`、伤害／血量／计时规则；点选怪物数字HP readout见下。`enemy_hp_slot_visibility_check` 正式221中 **91行 PASS**（90断言＋汇总），带 **1 条退出 resources ERROR**（218为0 ERROR，215曾带1；204为91行／0ERROR；201为90行／0ERROR；清理后最终200为90行／1ERROR；199为87行／1ERROR；197为88行／0ERROR，逐轮波动）。
- **兑换／日志浮窗改为玩家向文案**：`ui/hud_skin.gd` 的兑换浮窗空态改为「暂无可兑换项」并列出当前持有的金币、宝石、粉碎锤、神奇的起子（仍读真实钱包／库存）；日志空态只显示「暂无日志。」（无脚注），有日志时仍倒序保留原列表与「只保留最近…」脚注；删除无调用的 `_slave_info_text`，相关菜单及提示气泡的开发术语、类名、路径与 roadmap 改为玩家短句，实际 `SlavePanel` 未动。未改兑换／日志功能、数值或存档。新增 `ui_popup_player_text_check` 正式221 **15行 PASS**（14断言＋汇总）、0 ERROR。
- **陷阱原始范围数据补全（仅数据，不是行为修复）**：`data/traps.json` 20条陷阱仅新增 `raw_*` 只读字段，原 `radius_cells`／`kind` 等已对账字段未改：raw 正 range 记 `raw_range_subgrid`、负 range（`dicicao1-4`、`shengdan1`）记 `raw_range_grid`；另冻结 `raw_effect_range_subgrid/grid`（缺省=range，`chunjie1`=2000、`guoqing1`=1500 例外）及 `raw_effect_kind`／`raw_effect_type`。`trap_data_check` 扩展冻结这20条 raw 字段并校验互斥。**数据补全本身不是行为修复**：当时 raw 字段无运行时消费者；随后9条 raw effectKind=1 单目标入口、`guoqing1` 两阶段 ALL 入口、`dicicao1-4` 同格格入口、`chunjie1` 延时两阶段入口与4条 wall 持久目标入口开始读取 raw 字段（见下），余下1条（`shengdan1`）仍走旧路径；range≥2／canWalk 阻断、其它 effectKind2 两阶段、`shengdan1` 四向冷弹等语义仍待办，不称全部已修。
- **架构 P2-3：普通清波唯一 driver 门**：`BattleWaves.on_wave_cleared` 先设每波一次性 `claim`（已 ENDED 或已 claim 直接返回），在消费任何奖池前清 pending、按本场 `run_id` 构造唯一 `BattleWaveClearedFact`（含波号／名称／resolved_members／`wave_tier`／`scope`）并无条件调用本场 `driver.on_wave_cleared(ctx, fact)` 恰好一次；driver 返回后才发 `wave_cleared` 作为 after-commit 纯通知。旧清波奖励／进度／表现收尾体整体搬入 `FrontlineLegacyPort`，旧热路径不再直接 add_progress／economy.earn／ExpService.add／enter_build_phase／drop；旧噩梦塔经验早退 `distribute_tower_exp` 从热路径删除且不搬迁，普通前线清波不发塔经验、不改塔 exp／offer／wave_exp。终局后迟到／排队／重入清波一律拒绝；claim 仅在真正接受的新波次（含 restore 重建）或 stop／撤销时重置。进度／金币／玩家经验等奖励公式、回 build／focus／bubble、挑战与防线旧政策、回看不给玩家经验均保持；不改终局门、Meta 奖励、经济、存档。新增 `battle_wave_clear_ownership_check`（fake driver：恰一次 fact、after-commit 通知、无默认副作用、重复与终局后拒绝、claim 代次、生产 port 只结算一次）正式221中 PASS、0 ERROR（201曾带1条退出 resources ERROR；清理后最终200为0，清理前旧200曾1、199为0、193曾1，逐轮波动）；相关旧测通过；仍不称全部模式迁移完成。
- **raw effectKind=1 陷阱单目标切片**：仅对满足 raw 窄入口的9条陷阱（`baozhatong1-4`、`bushoujia1-4`、`yuanxiao1`）生效：只取严格在 raw 范围内（中心距−width/3 `< raw_range_subgrid`）的最近1只合法地面敌人——4夹／元宵仅1只被 stun／slow，4炸弹仅1只受伤；飞行、已死、传送等过滤，隐身因 isAoe=true 可中，同距保留遍历顺序。本切片仅覆盖这9条；`guoqing1` 两阶段、`dicicao1-4` 同格、`chunjie1` 延时两阶段与4条 wall 持久目标另见下，余下1条仍走旧路径。不改 data、触发／伤害／眩晕口径、`trap_bullet`／UI；其他 effectKind2 两阶段等仍未改。新增 `trap_effect_kind_single_check` 正式221 PASS1、0 ERROR（215曾带1条退出 resources ERROR，211为0，201曾带1，清理后最终200为0，逐轮波动）。
- **塔出售确认框**：正常前线塔详情点卖出不再立即拆除，先弹原版 `UI_panel_tips_yes.png`（405×307）确认框，显示塔名、等级、真实返还金币额；有宝石时追加「镶着的宝石会退回仓库」。取消／Esc／关闭零副作用，重复点不叠框；换塔／失效／移除／切只读时确认被拒或自动取消。确认只发原 `sell_requested` 一次，由 `BattleBuild.sell_selected` 唯一执行退款、释放格与宝石退回，防过期／重复 emit／read_only。改动仅 `ui/hud.gd`＋新 `ui/sell_confirm_popup.gd`（未改宝箱确认／`TowerDetailPanel`／退款规则／数值／存档）。新增 `tower_sell_confirm_check` 正式221 **36行 PASS、0 ERROR**（35断言＋汇总）。
- **架构 P2-4：敌方 resolved 唯一门**：`BattleSpawn.on_died/on_reached_core` 不再直接结算，改为每敌一次性 claim（`instance_id→WeakRef(enemy)`；已 ENDED、空对象、同存活实例重复／重复泄漏拒绝；旧实例释放后 id 可复用），快照 `BattleEnemyResolvedFact{DIED|REACHED_CORE, run_id, enemy_instance_id, was_boss_phase, is_boss}` 并只调本场 `driver.on_enemy_resolved(port, fact)` 一次。旧死亡／随机 Boss／漏怪结算体整体搬入 `FrontlineLegacyPort`，`enemy_died`／`enemy_leaked` 保留在旧事务内原时序发出（不是 after-commit）；Boss 全灭经 P2-2 终局门，普通最后成员真死先嵌套 P2-3 清波再终局、收益不双计；漏怪事件后才扣进度且 `is_ended` 后不再扣。移除 Spawn 内旧噩梦直接分支，挑战／防线旧政策不变；不改 Enemy／Tower／Combo／伤害／经济／存档／Waves／Result 等，普通塔 exp／offer 不变。新增 `battle_enemy_resolved_ownership_check`（fake／生产 port、DIED／REACHED_CORE、零默认、重复及终局后拒绝、WeakRef 释放复用、随机 Boss drop／Task／DropState 一次、事务内事件时序与终局嵌套）正式221中 PASS、0 ERROR（211曾带1条退出 resources ERROR，208为0，199曾带1，193为0，逐轮波动）。
- **guoqing1 两阶段范围切片（raw effectKind=2／type=3）**：仅命中唯一 raw 两阶段 ALL 陷阱 `guoqing1`：先以 raw **trigger 400** 检查合法目标（`d=中心距−width/3`，严格 `<`；d=400 不触发、399.9 才触发；飞行不筛、隐身可中、传送等排除），有触发才耗 uses／热 CD，再对全部 `d<effect 1500` 目标逐个施加击退（各自按方向／距离与 beat 抗性重算）。无触发不耗不热；触发但效果为空仍耗一次。未命中该窄入口的其余19条不走本切片（其中9条走已有单目标入口、4条走 `dicicao1-4` 同格入口、1条走 `chunjie1` 延时入口、4条走 wall 持久目标入口，余下1条仍走原路径）；该切片不改伤害／眩晕／冷却／uses 口径，其他入口另见各自切片。新增 `trap_two_stage_area_check` 正式221 PASS1，但带 **1 条退出 resources ERROR**（218为0 ERROR，208曾带1；正式204为0、201曾带1，逐轮波动）。
- **塔出售悬停实时返还**：`ui/tower_detail_panel.gd` 悬停 HotSell 时通过现有 `HoverTipLayer` 动态显示标题「卖出」与正文「拆掉它，返还 N 金币」，N 每次悬停现取 `get_sell_refund()`；真实镶有宝石时追加「镶着的宝石会退回仓库」。`read_only` 只显示通关回看提示、无卖出／金额承诺；失效／未选塔返回中性文案。悬停只读，不改塔、金币／Wallet、spent／refunded／earned 或信号；升级后、换塔、镶宝石后悬停即时更新；点击仍走原确认框与 `sell_requested`。仅改 `ui/tower_detail_panel.gd`（未改确认框流程／规则／数值／存档）。新增 `tower_sell_hover_check` 正式221 **21行 PASS、0 ERROR**（20断言＋汇总）。
- **G 入口 fail-closed**：`BattleRequest` 的模式规范化不再把未知／空／空白／畸形值回落 normal，`create`／`from_dict` 返回 `null`（缺 mode 键仍默认 normal）；已知 `nightmare` 仅保留为旧请求数据可构造／序列化往返，不可受理。`GameSession.start_battle` 先拒 null，仅接受精确 `NORMAL`／`CHALLENGE` 且关卡存在；所有校验先于任何字段赋值／`selection_changed`，nightmare、未知、缺关请求返回 false 且不改任何既有状态（在非默认哨兵态验证）。保留 `start_defense`／`begin_review` 等正规 API 及语义，删除 start_battle 的 nightmare 接受支。`contracts_check`／`battle_entry_check` 的旧宽松断言同步改 fail-closed。新增 `battle_request_guard_check` 正式221 PASS1、0 ERROR。
- **dicicao1-4 负 range 同格格模式**：仅对 kind=spike、raw effect_kind=2、type=1、range／effect grid=1 的四条 `dicicao1-4` 生效：按陷阱与敌人的格坐标是否相同选全部合法地面敌人（同格全伤，伤害20／80／250／800；不排序、飞行／死亡／传送排除、隐身 isAoe 可中），无同格不耗 uses、不热 CD。为局部贴合 AS3 `Math.round`（.5 向 +∞），`trap.gd` 临时用 `floori(sub/1000+0.5)` 算格：cell2 绝对同格区间为 [1500,2500)，相对 +500／-501 不入格、-500 入格。该切片只实现 grid=1 同格；range≥2 射线／阻挡、shape、wall、`shengdan1` 等未动（`chunjie1` 延时另见下）。**全局 `MapGrid.sub_to_cell_round` 仍用 `roundi`，绝对负半格与 AS3 `Math.round` 不同，已登记架构／规则待办**（未改 MapGrid）。新增 `trap_grid_same_cell_spike_check` 正式221 PASS1、0 ERROR（218曾带1，215为0；清理前旧200曾带1，199为0，逐轮波动）；`trap_effect_kind_single_check` 的 spike 夹具据同格边界改为450。
- **移除怪物旧四色状态方块**：真实 Enemy 实跑确认原版 BuffEffect 已完整可见且播放中——burn→`statusBurn@buff_bot`、poison→`statusPoison@buff_mid`、slow→`statusSlow@buff_bot`、stun→`statusVertigo@buff_top`，各1个、逐项移除只摘自己，Fly 四图标随 height1100 上移。已删除 `systems/enemy_view.gd` 的 `_draw_status_marks` 及调用／旧 mark_color 路径，不再叠橙／绿／蓝／黄方块，仅保留原版状态图标；未改 FX 同步／资源／状态规则／HP／阴影。新增 `enemy_status_art_single_check` 正式221 **18行 PASS、0 ERROR**（17断言＋汇总）；相关回归 wolf_skill_fx119、animation_geometry20 等通过。
- **四箭头建造分页器（原版 UI_panel_build）**：按原版行角色**上排 `bar_one_mc` 单项 ±1、下排 `bar_mc` 整页 ±5**（纠正上下相反误述），四键用原图区域；分类独立 cursor（切塔类／辅助类保留各自指针，金币／选塔／切卡不重置，离开建造页隐藏），塔类 N5 四键可见但禁用置灰、辅助 N7 可双向翻。按住连发间隔原版 **200→120→80ms**，松开／移出即停，到边界停。新增 `build_four_arrow_pager_check` 正式221 **41行 PASS、0 ERROR**（40断言＋汇总）；`build_cards_layout_check` 旧两键断言更新为四键新契约，正式221 **41行 PASS、0 ERROR**。仅改 `ui/hud.gd`＋两测试，不改业务／购买／经济／存档／资产。
- **每场 scope 冻结**：新增权威枚举 `BattleRunScope.Kind{FRONTLINE,CHALLENGE,DEFENSE,REVIEW}`；`GameSession.issue_run_context()` 一次按 review＞defense＞challenge＞frontline 定 scope，`BattleRunContext` 签发时冻结且只读、拒绝非法值。`BattleResult`／`BattleWaves`／`BattlePersistence`／`BattleRuntimeSetup` 改读 `context.scope`，不再读 live `GameSession.is_defense/is_challenge/review_mode`：事后翻转全局旗标不影响本场终局／清波 fact 的 scope、存档跳过规则或 review_mode。旧 `Scope` 别名与权威枚举同源（终局／清波 fact 不含 REVIEW）、旧存档字段兼容；REVIEW 不产 fact。全策略不改奖励／账户；不改 driver／ports／G／奖励／经济。新增 `battle_run_scope_freeze_check` 正式221 PASS1、0 ERROR；106项关键相关旧测串行通过。
- **chunjie1 延时两阶段地雷**：仅命中当前唯一 raw 延时地面炸弹 `chunjie1`（kind=bomb、effect_kind=2、type=1、delay>0、正 range/effect、无 grid/shape）：先用 raw **50**＋width/3（严格 `<`）只对合法地面目标 arm，**arm 不耗 uses、不热 CD、不伤**；arm 后第150个40ms后续 tick 才爆炸，到期按当时 raw **2000**＋width/3 重新选全部合法地面目标（飞行排除、隐身可中、传送等排除）逐个结算，即使目标为空也扣 uses、热 CD0.1并播 fx；炸弹伤害改 `Math.round` 对齐 `floor(x+0.5)`。未命中该 guard 的其它陷阱走各自既有路径／切片；不改 timer／帧规则等。新增 `trap_chunjie_delay_area_check` 正式221 PASS1、0 ERROR（201曾带1条退出 resources ERROR、199为0，逐轮波动）。
- **建造页顶部原版装饰与页签定位**：补原版 `UI_panel_build.png` 左建造图标区域 `(22,11,50,54)`（`BuildPanelIcon`，50×54 TextureRect 非按钮、mouse_filter IGNORE、focus none、不吃点击、仅建造页可见）。两分类页签改按 normal/active 帧的真实 alpha bbox（tower／support 各 80×37／80×34）与 target bbox 中心对齐、中心距 **93×stage_scale**，不再用菜单 pitch／top offset；保留棕／蓝帧切换、禁用、z、返回隐藏，四箭头位置／尺寸不变。`stage_scale` 0.4／0.75／≈1／1.4 时图标、页签、四键均在760×650舞台×scale 内且图标底／页签底≤首卡顶。新增 `build_panel_header_check` 正式221 **21行 PASS、0 ERROR**（20断言＋汇总）；`build_tabs_check` 更新为新 bbox 断言并串行复验 PASS，**不在manifest**。仅改 `ui/hud.gd`＋两测试，不改资产／四箭头步进／购买／数值／存档。
- **W1 战内金币一致性**：活跃且未 ended 的普通战斗中，`Wallet` 为实际余额源，`BattleEconomy` 以 guard 做双向投影：economy 的 earn／spend／refund 写 Wallet 各恰一次且回声不再回环；Wallet 被战内正常操作（宝石合成、`WorkerPool.hire`、`LegacyRewardTarget` 等）外部改动时即时 adopt 到 economy（不回写 Wallet），减少计 `spent_this_battle`、增加计 `earned_this_battle`，`refunded_this_battle` 仍仅卖塔。修复真实战中宝石合成扣款不再被后续 earn／终局／离场退回、WorkerPool hire 扣一次、LegacyRewardTarget 金币不丢；非战斗纯 Wallet 行为不变。ended 后迟到 Wallet 变动不回吸、不改 outcome；Runtime `tree_exiting` 自动 `unbind` 防释放后写 HUD，bind 幂等。仅改 `systems/battle_economy.gd`、`economy.gd`（及测试 fixture `tower_upgrade_ui_quote_check.gd` 加正式 unbind／rebind，仍保留只读 `hud.gold` 断言，无生产测试后门）。新增 `battle_wallet_consistency_check` 正式221中 PASS1、**0 ERROR**（正式204曾带1条退出 resources ERROR；201为0，清理前旧200曾带1条（2 resources still in use at exit）＋18 ObjectDB leaked，逐轮波动）；SCRIPT ERROR 0；其他相关回归通过。
- **红球波数悬停情报**：`ui/game_info_panel.gd` 在红球波数区域加透明 `NumHoverZone`（mouse_filter PASS、无 gui_input／pressed、不聚焦、不抢迎战／自动／结束／驱散按钮点击）；`systems/battle_hud.gd` 注入只读 provider，悬停标题「狼群聚集」、正文每次现取 `WaveGather.status_text(map_id)`（与迎战按钮空仓 tooltip 同一数据源），不缓存、不调用 consume、不改库存／时间戳／周期／cap／存档。实测 0仓、部分仓7/20、满仓20/20 文案实时等于 helper；时间推进61秒后重悬显示新倒计时（24:00→22:59），切周期后即时更新；悬停前后数据／Wallet／economy／塔／BattleSave／replay 全不变，四按钮原 pressed 行为保持。新增 `game_info_wolf_stock_hover_check` 最终200 **27行 PASS、0 ERROR**（26断言＋汇总）；只改 `ui/game_info_panel.gd`＋`systems/battle_hud.gd`＋新测试。
- **出怪间隔 half-up 修正（m1／m4A）**：根因生成器 `frames_between` 用银行家舍入，原版 `GameMap.as` 是 AS3 `Math.round`（.5向+∞）；m1 raw interval2500→62.5→**63帧=2.52s**（原62帧=2.48s），m4A raw2100→52.5→**53帧=2.12s**（原52帧=2.08s）。`resources/level_spawn_m1.tres`、`resources/level_spawn_m4A.tres` 的 spawn_interval 更新，`docs/spawn_plan.json` 仅 m1／m4A 的 `frames_between` 与 `monsters[*].spawn_frame` 派生偏移（numstat 217/217行）；生成器 `spawn_logic.py` 仅 `frames_between` 改 `floor(x+0.5)`。其余45图（含另6个.5 tie）未变；47图逐图校验 interval×25＝AS3预期、plan frames／每wave帧／monster offsets 与同源索引不漂移。新增 `wave_interval_check` 最终200 PASS1、0 ERROR（**6210项断言**）；相关波次旧测串行通过。
- **4条 AIR 墙弹陷阱持久单目标（cuantiandan2-4／qixi1）**：仅对 kind=wall、raw_effect_kind=2、raw_effect_type=2(AIR)、bullet_id 非空、raw_range_subgrid>0 且 raw_effect_range_subgrid=raw_range_subgrid、无 raw_*_grid/delay/shape 的4条生效。`trap.gd` 新增 trap-local `_wall_order`，在 `enemy_container.child_entered_tree` 捕获真实加入序（WorldDepthSorter 的 move_child 会重排 Enemy.GROUP，不能用作 aliveList；每敌挂 `tree_exiting` 清退，失效元素不悬挂；hook 前已有敌人以 GROUP 序 seed，正常BUILD先布陷阱后才完整，战中建陷阱的等距 tie 仅近似）。冷却未到不重选；有效旧目标持续，不因更近新怪切换；仅死亡／隐身／出 raw range／传送／nonfly／awayAim等失效后重选。acquire 只取 AIR 飞怪、不排 awayAim，用 `int(中心距−width/3)` 与 raw range 比较（允许等于，平距留加入序先者）；valid 用严格 `int(d)<int(raw_range)` 并重查 AIR／可见／非awayAim等（awayAim 时 valid 失格但 acquire 可再选回同只，原版怪癖）；无候选不耗 uses／不热／不 fire。未改 Wall 导弹 launch／Bullet／速度／伤害／GuidedBul；其他未命中陷阱走各自原路径。新增 `trap_wall_persistent_target_check` 正式221 PASS1、0 ERROR；旧 trap 相关测试通过（部分带退出 resources 噪声）。
- **关卡进度徽章悬停显示真实分数**：`ui/hud_skin.gd::set_progress` 保留原始 value／max（按 max≥1、value夹到范围内），仍用原 ratio 驱动252°扇形／原 tier／奖章；悬停正文由百分比改为「关卡：<map name>」＋换行＋「当前分数 <value> / <max>」（关卡名空则只显示分数行），每次悬停现取、移出销毁。仅当 value≥max 且真实 `selected_level.level_id` 存在、且 `LevelProgress.is_cleared(level_id)` 为真才追加「已通关」；未满、满而 records 未通关、缺真实关卡 id（含 selected_level=null）均不编造完成。只读查询，不改 tier／奖章／进度记录／Wallet／economy／存档；mouse_filter PASS、无 pressed 连接不变。新增 `hud_progress_tooltip_check` 正式221 **37行 PASS、0 ERROR**（36断言＋汇总）；仅改 `ui/hud_skin.gd`＋新测试。
- **shengdan1 原始数据桥接（仅数据，不接 trap.gd 运行）**：`data/traps.json` 的 `shengdan1` 仅新增 `raw_kind_id:"50"`、`raw_value:["bullet212",-4,500]`（来自原版 kindId／value）；原 `kind:"slow",radius_cells:1.5,shape:"cross",slow:0.75,slow_time:3.0,uses:1,cooldown:0.1` 及既有 raw 范围字段未改；其它19陷阱／bullets／skills／trap.gd未改。新增只读 `shengdan_cold_data_check` 冻结并钉住 AS3 推导（非raw直抄）：4向0／90／180／270°、speed100子格/tick、`(abs(-4)-.5)*1000=3500`上限（末步可至3600命中后停）、bullet212.radii300、ThoAP01 level10→throughoutNum10／第11次命中后clear、BCC signed=-500→burnColdValue=-250000→cold≈0.670820、初速倍率≈0.329180；threshold4／decay0.5，第15次后−7.629仍有效、第16次后−3.814<4不再cold。**未把推导值写回JSON**；**未接trap.gd运行，旧slow75%／3s仍是粗略近似；trigger range=-1语义无实机样本不能定、不能宣称已还原**。新增 `shengdan_cold_data_check` 正式221 PASS1、0 ERROR（76项断言）；口径文档 `docs/architecture/shengdan1_cold_data_20261227.md`。
- **灵魂链接伤害结算顺序修正**：`systems/enemy_damage.gd::take_damage` 非direct路径先 `defense_scale`（目标护盾）→`StrSmooth`，之后才 `link_transfer_amount` 并转移；caster 的 `links` 伤害以 direct=true 注入，不再吃防御／护盾／再链接。非direct目标最终 `injured` 最低扣1（即使全额转移后余量0也扣1并返回true）；direct路径仍 amount>0时min1、<=0早退false。实测无防100/50%→caster50/target50；目标护盾50%→各25；目标减防50%→各100；真实 dio StrSmooth 100→1→link最低1→caster1/target1；无防1伤害/50%→caster1/target1且返回true；caster自身带护盾50%时 direct links 仍吃完整50不被缩。旧 `link_transfer_check` 的错误 target0 断言更新为1，更新后 PASS1、0 ERROR；新增 `link_order_check` 正式221 PASS1、0 ERROR。
- **难度狼图标悬停本波情报**：`BattleWaves.current_wave_intel()` 只读当前波编队并返回普通波难度标签／只数／平均HP，或正式／随机 Boss 的实际名称＋HP；`battle_hud.gd` 注入只读 provider，`game_info_panel.gd` 的透明 `GradeHoverZone`（覆盖难度狼两形态、与红球悬停区及按钮不重叠、PASS无pressed）每次悬停现取。普通波平均 HP 与真实 spawn 的 Enemy.max_hp 平均一致，正式Boss和随机Boss取实际编队／overlay替换数据与HP；波变化／停波后重悬更新，未开波或停波后仅诚实空态「当前没有进行中的波次」，不编造数量／血量／Boss。悬停／移出不改 RNG state／seed／敌人／进度／金币／Wallet／存档／replay／grade。新增 `game_info_grade_hover_check` 正式221 **25行 PASS**（24断言＋汇总）、0 ERROR（215曾带1条退出 resources ERROR，208为0，逐轮波动）；只改 `battle_waves.gd`＋`battle_hud.gd`＋`game_info_panel.gd`＋新测试。
- **普通子弹命中整数化顺序（仅 bullet 四路 opt-in）**：`bullet.gd` 的 `_roll_damage` 只返回 base 并记录实际 crit 倍率，四个命中路径（单发、splash、pierce、bounce）显式传 `bullet_integer=true＋_last_crit_mult`，倍率传一次不漏不双乘。伤害顺序改为：**防御后 `floor` 截 int → crit `ceil`（×实际倍率）→ `StrSmooth` → links → 非direct最低1**；直接伤害／DOT／trap／field／技能直伤／非 opt-in 调用保持旧 float（legacy 101×0.3仍70.7）。`enemy.gd` 仅转接可选参数。新增 `hit_damage_integer_order_check` 正式221 PASS1、0 ERROR（215曾带1条退出 resources ERROR，211为0，逐轮波动）；相关NER／防御／护盾／links等回归通过，architecture PASS（enemy.gd预算内）。
- **点选怪物显示放大数字HP**：仅真实指针点击成功触发——`try_focus_click→set_focus` 或 `Enemy.clicked→on_enemy_clicked`；程序化 `set_focus` 不触发。点选怪物（满血也）显示 BloodSlot 并放大整槽与独立数字 readout，**数字独立计时4.4秒**：0.2秒放大到1.8／3.6，保持到4.2秒，0.2秒缩回1，4.4秒仅隐藏数字／scale回1，**条继续原HIT_HOLD／HIDE_WAIT／FADE**，不借 hit 计时；重复点击从当前 scale 续放并重置。文本随伤／治实时更新为 `max(int(hp),0)`，白字套CT_PURE_*三档亮色 **绿(108,255,108)／黄(255,255,68)／红(255,108,108)**＋暗描边；字体用项目Noto粗体近似、**非原版字形**。整槽围绕中心随 readout_scale 缩放，逻辑／位置／碰撞不变；`clear_focus`／换目标不隐藏旧数字，死亡无额外即时清（沿原alpha/fade），`reset` 清数字／条。未改 `enemy.gd`／伤害／规则／存档；仅改 `enemy_presentation.gd`、`enemy_view.gd`、`battle_targeting.gd`。新增 `enemy_hp_number_check` 正式221 **51行 PASS、0 ERROR**（50断言＋汇总）；相关style35／visibility／presentation／shadow／invis／anim／FX等通过。
- **普通集火伤害飘字修复并首次纳管旧测试**：定位到 HEAD 既有潜伏缺陷——`enemy_damage.gd::show_damage_number` 条件误写 `manager.focus_target == self`（`EnemyDamage` helper 的 self 不是 Enemy，永假），导致非crit／非burn／非poison的普通受伤在被集火时不飘字；修复为 `manager.focus_target == enemy`，未改其它表现／技能／数值。旧 manifest 外 `damage_float_check` **首次纳入正式清单**：真实点狼身集火普通飘字恢复 `["10"]`，非集火不新增；burn／poison／crit 的独立颜色保持（burn `f24040`、poison `59d959`、crit `f2c733`）。正式221 PASS1、0 ERROR（WARN2）；相关回归通过。
- **DOT周期伤害的 floor 后≥1门**：`systems/enemy_status.gd` 的 Poison／BurnCold 每跳先按抗性计算并 `floorf` 取整，**仅 `dmg≥1` 才 `take_damage` 并飘字**；不足1只跳过伤害与飘字，不改状态计时／衰减／层数／到期。真实 ResistPoison_B(.29)：poison10→2.9→扣2；poison1→0.29→跳过不伤不飘，2秒后正常清层；无抗边界0.99→0不飘、1.0→1、1.99→1、2.0→2。真实 ResistFire_A(.05)：BurnCold600→sqrt后×.05=1.2247→扣1，value600→300衰减；BurnCold5→0.1118→跳过但value5→2.5、is_burning=false；无抗BurnCold57600→240整伤。未改通用take_damage、BurnColdState公式、抗性／间隔／状态值，仅该两DOT路径。新增 `dot_damage_gate_check` 正式221 PASS1、0 ERROR；burn_cold／status_tiers等回归通过。
- **点选怪物0.3秒原版ColorTransform白闪**：仅真实指针点击成功入口（`try_focus_click→set_focus` 或 `Enemy.clicked→on_enemy_clicked`）启动独立 `click_flash_left=0.3`，程序化 `set_focus` 不触发。t0 identity；0→0.1秒 strength线性升到1，mult=1→2、offset=+100/255；0.1→0.3秒线性回identity，结束归0 hidden。重复点击重置、`reset`清；与数字4.4s／HIT0.4s／cut／受击`_flash`独立互不重置；`clear_focus`／换目标不取消，死亡仍独立tick。GPU只在普通无滤镜且可见狼身走现有 `enemy_cast` shader 的新mode0加法公式；默认 `click_strength=0` neutral，alpha不变。CAST／DARK／gray／invisible原优先不叠白；血条／数字／FX／shadow／aura／位置不受影响。未改enemy.gd／伤害／规则／存档／输入。新增 `enemy_click_flash_check` 正式221 **45行 PASS、0 ERROR**（44断言＋汇总）；相关cast／dark／invisibility／HP number／visibility／architecture等回归通过。
- **移除自加常驻 DifficultyLabel，还原难度狼纯图标＋悬停**：`ui/game_info_panel.gd` 删自加 `DIFFICULTY_STATE_COLORS`、`_difficulty_label`、对应Label创建及 `set_difficulty` setter；`systems/battle_hud.gd` 仅删 `refresh_info_panel` 中 `panel.set_difficulty` 展示分支。保留原版 grade 六形态纹理／set_grade／入场 pop／原值／GradeHoverZone＋真实悬停情报／NumHoverZone／三按钮／空仓与结束状态／狼群动画。初始、普通波、正式Boss、随机Boss、结束均无DifficultyLabel节点或旧常驻文字；真悬停仍显示难度／数量／平均HP或Boss名／HP。旧测 `info_badge_check`、`game_info_grade_pop_check`（32→31 PASS）、`wolf_stock_empty_hud_check`、`game_info_grade_hover_check` 删除旧Label断言、保留真实grade／pop／hover断言。新增 `game_info_no_difficulty_label_check` 正式221 **38行 PASS**（37断言＋汇总），带 **1 条退出 resources ERROR**（211为0，逐轮波动）；本轮 info_badge_check PASS15、game_info_grade_hover_check PASS25、game_info_grade_pop_check PASS31、wolf_stock_empty_hud_check PASS19 均0 ERROR（逐轮噪声：215 info_badge／grade_hover曾各带1，218 grade_pop／wolf_stock_empty曾各带1），其余相关回归通过。
- **留声机／稻草羊前置档门禁数据层（仅数据）**：`data/shop_items.json` 仅对 `ybb/ybb1/ybb2/lqxfj/lqxfj1/lqxfj2` 六卡新增 raw `wolftime` 或 `dif_val`、`use_gate_kind`（`wave_period`／`wave_cap`）、`use_gate_required_current`、`use_gate_target`；info／price／currency／use_effect／use_params 未改。值为 ybb 24→20、ybb1 20→16、ybb2 16→12（req依wolftime），lqxfj 20→30（dif_val10）、lqxfj1 30→45（dif_val15）、lqxfj2 45→65（dif_val20，req=abs(wolf_max−dif_val)规范化推导）。`resources/item_data.gd` 增加只读导出三字段（from_dict读取，非六条默认空/0），**数据层本身不会拒绝越级**。新增 `item_wave_gate_data_check` 正式221 PASS1、0 ERROR（**266项静态**，冻结六卡值／只有六条有gate／target==use_params等，不调用运行服务、不扣库存）。
- **ItemUseService 严格当前档门禁**：`systems/item_use_service.gd` 的 `_use_wave_period`／`_use_wave_cap` 在扣库存前校验 `item.use_gate_kind` 对应、`WaveGather` 当前值 **严格 == `use_gate_required_current`** 且 target 方向有效；不满足则 `runtime.notify(…WARN)` 后 **return true（已处理拒绝）**，库存／WaveGather／文件全不变，不写「用掉」。满足才 `GemInventory.use_item(item.id,1)`一次，并用 `item.use_gate_target` 仅调一次 `WaveGather.shorten_period`／`raise_capacity`（删旧宽松 while／no-op分支）；库存0仍由原 use_item 返回 false，无状态变化。留声机链 **24→20→16→12需 ybb／ybb1／ybb2**；稻草羊容量链 **20→30→45→65需 lqxfj／lqxfj1／lqxfj2**；不能跳档／重复／用旧档，正确链每步恰耗1。新增 `item_chain_gate_check` 正式221 PASS1、0 ERROR；含6档×全状态矩阵与负例、通知拒绝无副作用验证。
- **迎战按钮动态悬停tooltip**：`ui/game_info_panel.gd` 的 StartBtn 从静态 `attach_text` 改动态 provider——`_start_tooltip_payload` 每次 `mouse_entered` 现取 `_btn_start.tooltip_text`（仍由 `BattleHud.refresh_engage` 写），title「开始」、非空正文即当前提示，空字段回静态兜底「开始迎战下一波」；移出销毁气泡、无缓存、不增加第二个HoverTipLayer。普通有货／空仓且时间推进后重悬／Boss／战斗中／自动／结束各态即时正确；不改白闪/瞄准、其它 auto/end/pay 按钮、红球／难度／GradeHoverZone、预演／规则／存档；只读且无状态写。新增 `game_info_start_tooltip_dynamic_check` 正式221 **47行 PASS、0 ERROR**（46断言＋汇总）；相关12项作者单跑通过，新测W4 PASS47/0ERR。
- **原版悬停瞄准圈**：原版 wolf `DefineSprite_158_aiming/1.png` 原字节导入 `assets/units/wolf/aiming.png`（35×35 RGBA，附来源SHA／import）。`enemy_presentation` 仅静态 `hover_aiming` flag（reset清、不参is_animating）；`enemy_view` 只读flag在 `MOUNT_BUFF_MID`（原 PADDING 锚点，含Fly／Airborne当前height）画原35×35，alpha=appearance×invisible，死／gray／vanishing／隐身不画，不改碰撞点击。`BattleInput` 对未消费 MouseMotion 与每帧真实viewport指针＋gui hovered对账更新独立 `hover_target`（不改focus／away_aim／塔／HP／点击白闪／数字），只选最近可瞄准活怪（非queued／非无敌／非隐身／非死亡等），HUD阻挡／离viewport／暂停／拖相机／BUILD／ENDED／review／非idle均清。**原切片当时未做 white glow、悬停血条、动画；随后 BloodSlot 显示与狼身白辉光均已补齐，动画仍未做**。新增 `enemy_hover_aiming_check` 正式221 **42行 PASS、0 ERROR**（41断言＋汇总）；相关 click_flash、hp_number、path_focus、visibility、architecture等回归通过。
- **悬停显示 BloodSlot 但不等同受伤**：presentation 拆 `hp_slot_red_frame`；真实伤／治／复活／点击 `show_hp_slot()` 仍置红并重启 .4／5／.2；新增 `show_hp_slot_from_hover()` **只重启窗口、不置红**。已有红剩 .1 时 hover 只延到 .4 仍红不提前清，新 .4 到 WAIT 才恢复米金；等待／淡出态重新 hover 不新造红；`hp_slot_hit_active=HIT_HOLD且red`，tick进HIDE_WAIT清red、reset清；hidden满血hover出米金条，无数字／白闪／cut。targeting新增独立 `mouse_over_enemy` 宽指针（活/非queued；无敌／隐身也显示条但不因此有准星），仅真实指针目标变化进入时触发一次、持续悬停不续命；移出／HUD阻挡／暂停只清指针、不隐藏旧条；不改focus／away_aim／数字／白闪／cut／HP。仅改 `enemy_presentation.gd`、`battle_targeting.gd`＋新测；`enemy_hover_aiming_check` 同步更新后仍 PASS42／0ERROR。新增 `enemy_hover_hp_slot_check` 正式221 **39行 PASS、0 ERROR**（38断言＋汇总）；相关回归通过。
- **ALLAP field attack 接入 Monster.hit 整数／暴击顺序**：`systems/tower_combat.gd::fire_field` 保留 `damage_mult:=ner` 作为预crit基数（ner已含light抗性×air/ground rate），crit时只保留 `ner*=crit_ner` 供后续 `apply_gem_bonus`／`HitResolver.apply`，**删除 `damage_mult *= crit_mult` 避免双乘**；每目标 `take_damage(stats.damage*damage_mult, …, crit, …, true, true, crit_mult)` 显式 `bullet_integer=true` 并传解析后crit_mult，一次走 defense_scale→floor→crit ceil→StrSmooth→links→min1。实测101护盾30%非crit→70（旧70.7）、同条件必暴×1.5→105（旧106.05），无防必暴→152、减防50%→202、真实dio（StrSmooth99%）余1；同次多目标独立roll，A护盾必暴→105、B不同抗性不暴→101，互不吃结果；crit_ner仍进入后续效果槽不丢。未改take_damage默认／enemy_damage／抗性／几率／范围／统计等。新增 `field_attack_integer_order_check` 正式221 PASS1，但带 **1 条退出 resources ERROR**（218为0 ERROR，逐轮波动）；相关回归通过。
- **塔悬停射程／最小射程光环**：独立第二预览 `TowerHoverRangePreview`（z-4，hidden，`battle_build_presentation`）与放置 ghost 的原 `BuildRangePreview` 互不清／互不覆盖；读塔当前真实 `get_current_stats()` 的 `range_subgrid／min_range_subgrid` 按原 geometry 画椭圆／内圈；光环建筑走 `show_aura_at`（arm、cell unit），无效墙不画假范围。升级、黑宝石改变 range/min 后立即更新，卖塔／切关清；UI阻挡／暂停／拖拽／结果打开／非idle清；放置ghost时ghost圈优先，退出后恢复。不改塔数值／outline／enemy hover／瞄准。新增 `tower_hover_range_check` 正式221 **44行 PASS、0 ERROR**（218曾带1条退出 resources ERROR，逐轮波动；串行0ERROR，**0 FAIL／0 SCRIPT ERROR**）；相关 build_presentation／battle_interaction／base tests／gem／sell／architecture等通过。
- **测试卫生：`cursor_hover_check` 退役为SKIP**：该旧非manifest测试仍调用已删除的 `battle_scene_root.gd` 光标API，曾 exit0 打印PASS却带SCRIPT ERROR（假绿）；按lead指示仅重写旧测试为明确 `SKIP`（不再加载游戏／构造假PASS），实测 exit0、SKIP1、PASS0、FAIL0、SCRIPT ERROR0。**不纳manifest、不计入正式PASS**；真实hover路径已由 `enemy_hover_aiming_check`／`enemy_hover_hp_slot_check`／`tower_hover_range_check` 等覆盖。
- **CUSS到期SILENCE目标集合**：`systems/enemy_status.gd::_apply_cuss_silence` 到期范围遍历 Enemy.GROUP，**不再排除施法者自身**；跳过 null／dead／queued、`is_invincible(false)`（含HIDE等）、`is_invisible()`、高度不fit者，并用真实 `collision_distance_to(enemy.sim_pos) < 1000.0`（含宽度/3、严格小于）。命中者（含存活的自己）获 SILENCE 2.0秒并 `interrupt_cast`，HIDE／传送／无敌地格／高度不fit／dead／queued／外圈排除；完整CUSS到期链仍先直接伤害100，存活受害本体亦被沉默2s。未改CUSS伤害／累计／触发时点、silence时长或其它技能数据。新增 `cuss_silence_targets_check` 正式221 **35行 PASS、0 ERROR**（含self／近邻／边界／过滤／真实到期链）；相关 cast_interrupt、enemy_state、hidden、invincible、enemy_can_cast 等回归通过。
- **狼身悬停白辉光**：`fx/enemy_cast.gdshader` 新增 `hover_glow` 默认0 neutral；启用时复用既有25tap／强度5近似得白h，置于现有 CAST／DARK／gray／普通／click 结果之后，straight合成 `an=a0+h(1-a0)`、`rgb=(rgb*a0+white*h(1-a0))/an`后clamp，原CAST／DARK／gray／click／click_strength不覆盖。仅狼身GPU，**不是父resourceObj整filter**；不改 BloodSlot／数字／FX／shadow／aura／碰撞／HP。`enemy_presentation` 静态 `hover_glow_white` 由宽 `mouse_over_enemy` 驱动：无敌可见可白glow但无准星；隐身flag可true但GPU不启用不叠白，隐身消退恢复可见后自动恢复glow；gray可叠mode3，真dead仍gate。离开／HUD／暂停／BUILD／拖拽／切目标清flag并uniform0；reset后同目标仅恢复glow／准星、不续BloodSlot。新增 `enemy_hover_glow_check` 正式221 **38行 PASS、0 ERROR**（37断言＋汇总）；相关回归通过；**真实屏幕白halo强度／宽度未截图**。
- **塔悬停来源光环墙黄染**：仅 `systems/battle_build_presentation.gd` 新增独立 hover 黄染字典（每源塔保存原 modulate）；对可攻击塔候选扫描现存源塔 `data.has_aura && aura_covers_cells(源.cell, candidate.cell)`（与refresh_aura_buffs同口径、排除自身），命中源墙设既有 `AURA_HIGHLIGHT_MODULATE=(1.2,1.2,0.6,1)`；换塔恢复旧源并按交集保留原值、再染新源；非攻击墙不黄染；hovered=false／clear／UI遮挡／暂停／拖拽／结果／释放／卖源／卖塔均恢复原色并清失效键。独立字典与放置ghost `_aura_highlighted` **互不串**：进入放置先还原hover黄染，placement期间clear_hover不碰placement，退出后恢复并按新hover重染；不改塔数值／光环／统计／outline／放置路径／存档。新增 `tower_hover_aura_highlight_check` 正式221 **34行 PASS、0 ERROR**（33断言＋汇总）；`tower_hover_range_check` 正式221仍 **44行 PASS、0 ERROR**；相关回归通过。

## 2026-12-26

本日曾集中记录受管噩梦模式的整局、独立货币与塔表、HUD、存档和战斗接线进展；这些内容已按 2026-12-27 的更正整体撤回，不再属于当前功能，回滚前的测试结果也不再对应当前代码。正常前线相关进展见 2026-12-25 节中的音频、每日签到、挑战配置只读目录等记录。

## 2026-12-25

今天主要做原版战斗表现与旧 UI 的收尾对账：补齐几项玩法/动画规则，清理 HUD 旧节点，并把技能、隐身和塔状态的颜色处理从项目自拟近似改回原版语义；能用引擎着色的部分已迁到 GPU。

### C1 · 战斗状态与规则补齐

- **击退按真实方向与距离落地**：按弹道/陷阱方向向量推进，0.2 秒分 5 步处理；不改变狼的路径索引。非法落点按 D→D/2→D/4 降距，全失败只保留 0.2 秒眩晕。`knockback_vector_check` 8 PASS。
- **减速、中毒、护盾、减防恢复多档并存**：按原版数组，同类取最高档，各档独立倒计时，不同状态互不覆盖。`defense_tiers_check` 15 PASS。
- **Boss 波血量折扣只给初始成员**：只有 Boss 波初始名册中的 Boss 吃原有 0.8 折扣；后续召唤、变身、复生的单位保持 1.0。补专项断言覆盖这条边界。
- 任务自动奖励沿用既有实现并复核，文档里的过期“未接自动领奖”记录已删除。

### R1 · 显示深度、升级脚手架与战斗表现

- **狼不再用 Godot 内置 YSort，改回原版显示深度**：新增统一显示深度排序，公式为 `subY × 10000 + subX × 0.0001 + height` 加稳定尾项，只调整绘制顺序，不改变模拟坐标；战斗单位位于世界 z0，前景 z80、Overlay z81 的层级保持不变。`world_display_depth_check` PASS。
- **升级脚手架接回原版完整动画**：使用 26 帧 `upgrade_tower` 素材，施工阶段 24fps 升架到第 13 帧定格；完工从第 14 帧收架到第 26 帧，另有原版白闪。修正注册点偏移，使脚手架可见底边对齐塔脚。`upgrade_scaffold_check` 17 PASS。
- **金币／经验数字更贴近原版**：入账延迟 1.7 秒提交顶部显示，并用正弦亮度脉冲；支出立即更新。经验飘字与经验条继续使用原版金色数字精灵和浅绿染色。`gold_delta_style_check` 25 PASS。
- **陷阱贴图与动画统一**：地雷等陷阱使用原版 `item_trap_r2` 帧，背包／鼠标预览用 `icon` 帧，落地播 `prepare→ready`，触发播 `attack`，耗尽后进入 `draff`；按原版 `pivot_1x` 定位，世界放置 scale=1。`trap_fx_check` 通过。
- **五种机关换回原版贴图**：不再绘制调试圆/方块/进度条；火山、反应炉、核电厂爆发表现分别接原版帧动画，并给核电厂补上 `effectHedian` 帧资源与原版注册点。`mechanism_art_check` 13 PASS。
- **地图道具贴图全部绑定**：13 张原版障碍/可移除物贴图 `zhangai_*` 已接入地图道具资源，`map_props_texture_check` 13/13 PASS。

### I1 · 物品与存档边界

- `texp` 塔经验书接入每日 10 本上限，使用 `DailyService` 每日计数，跨本地日期清零并随档案快照恢复；第 11 本零副作用。`texp_daily_limit_check` 5 PASS。
- 背包普通堆叠恢复与加物品都按 `ItemData.max_stack` 截断（默认上限 9999），不会加出超堆叠或恢复出超上限快照。`item_stack_cap_check` PASS。
- 经济模块移除已废弃的 lives 字段、信号、扣命方法和旧场景里内嵌的对应 UI；现行进度制流程不变。

### U1 · 旧 HUD 清理收口

- 删除 `GameHUD/HUD/TopRight` 整棵旧显示树：`WaveRow`、`WaveLabel`、旧 `WaveButton`、`HintLabel`、`EnemyLabel`、`GemStockLabel`、`EnemyLegendLabel` 都不再创建。
- 删除运行时由 `HudSkin` 生成的 `ArtLayer/WaveButton`，同时清掉 `_wave`、`wave_pressed`、`wave_anchor`、`wave_pos` 等旧引用；保留键盘和其他既有开波入口。
- 删除 `HUD/BuildBar/Content/BarHint` 整棵旧标题/提示及着色逻辑，保留仍在承载动态建造卡的 `BarScroll/Entries`。
- `HUD/DebugButton` 保留；`HUD/UpgradePanel` 仍作为新塔面板宿主。主场景更早的旧 CanvasLayer 已不存在。
- 新增 `hud_legacy_cleanup_check` PASS：目标节点均不存在，DebugButton、BuildBar Entries 与底部菜单正常；HUD 皮肤、图标气泡、Morph、战斗交互等回归通过。
- **复核纠正：不把战场镜头回正冒充原版舞台缩放开关**。曾临时把右侧`Switch_zoom`接到已有`BattleCamera.reset()`；进一步对照`SystemPanelFun.onChangeStage→MainStage.autoZoom`确认原版右侧`scaleMax/scaleMin`是整舞台自动缩放切换，并在切换后换图标，不是战斗镜头回正。该临时接线、信号和测试已全部撤回；右侧scale/min开关仍应等原版舞台切换完整实现，现有左下/F镜头回正本来可用，不受影响。

### FX1 · 技能特效：先补调用，再对原版语义

- 静态审计 57 个原版攻击特效入口，确认业务代码与 JSON 写出的 effect/status/sign id 都有烘焙资源，无资源 id 断链。
- **补齐 Boss 出场特效 `effectBoss`**：原版在 Boss／随机 Boss 的 `aliveStep == 25`、非镜像时，于朝向前方 `lastSpeed × 18`、`focusHeight` 高度播放一次。现接入 Boss 与随机 Boss，普通怪和镜像不播，同单位只播一次。`boss_arrival_fx_check` 9 PASS。
- 修正 `effectHedian` 的 pivot 漏项：重新运行原版 pivot 提取，注册表从 56 更新为 57 项，`wolf_skill_fx_check` 恢复通过。
- 完整关键清单又暴露 `effectHedian` 只有1x：现从原版8个SVG补烘2x(382×266)、3x(573×399)各8帧及对应SpriteFrames，重新导入后57个特效×三档的尺寸/pivot几何全部通过。
- 逐项对照镜像、乌云、治疗、闪烁、嘲讽、召唤、诅咒、复活、链接等调用点，确认多目标各播一次／施法开始与完成时机等；`effectCrit` 由独立暴击动画通道使用，不属于缺失。
- **接回传送全流程表现与规则伴随项 `teleport`**：原版只在非 m6 地图的传送入口和出口各播一次。现实际跳转时在入口格、出口格中心各播一次原版帧动画，z0 世界单位层；首次到达传送点后狼身 alpha→0.1、双轴 scale→0.7 各用 0.4 秒线性淡出，出口再用 0.4 秒从当前值恢复到 1。原版`isTeleporting`还让单位暂时无敌，现同步：传送接近期间普通/AOE均免伤、塔不可选中，到出口清状态立即恢复。原版`Monster.eventSkill`的局部`_canCast`也在眩晕、施法和传送中禁止触发技能：项目原只打断正在施放，却仍可能在眩晕剩余期间触发新技能；现技能tick与只读`can_cast_now`同步门禁。对照原版循环又确认：禁施法时仍逐个调用`warmupAndCooldown()`，因此沉默/眩晕/传送/施法中cooldown与预热仍每拍递减0.2秒，不是暂停计时；项目原silence直接return会冻结冷却，已统一补上。另按原版开头`resHeight>0 return`区分离地：弹簧跳跃/空降下降时整个eventSkill跳过，连冷却与预热都保持不变，落地后恢复。`teleport_effect_check` 11 PASS、`enemy_can_cast_gate_check` 18 PASS；传送规则、隐藏免疫、Airborne、弹簧、狼技能触发/技能与架构回归通过；不改寻路/落点/移动时间。
- 剩余未定项：`effectSneerOne` 及编号 `effect201..204`／`220..223` 尚未从原版调用点确认归属；不把“有资源”直接当必须播放。

### FX2 · GPU 颜色处理：施法、隐身、塔状态

- **施法狼身恢复原版暖灰白＋黄色外光**：原版 `STATUS_CAST` 用 `dawnFilter`（`R'=G'=B'=R+G+0.8B`）加 `filterGlowYellow`，不是普通置灰。项目新加独立 GPU 绘制层和 `enemy_cast.gdshader`，用 25 个邻域采样近似黄色外光，只处理狼身，不把血条、状态标记和阴影染灰。修复了 shader 把 fragment `COLOR`（已乘贴图）误当纯 tint、再次乘回原色导致看不见的问题，真实窗口渲染已确认灰身＋黄光生效。
- **隐身恢复原版1秒淡出到0.1并淡回**：原版 `HideSkill.HIDE_ALPHA=0.1`、`HIDE_TIME=1s`，对 `resourceObj.alpha` 做线性 Tween。项目旧实现是 `self_modulate alpha=0.35` 瞬间变化，还连 HP 条／状态标记一起透明。现改独立 `invisible_alpha` 通道，1 秒按当前值线性到目标，自然到期和提前清除都淡回；只乘狼身与腾空气球。实际窗口截图见 `alpha=0.1` 只剩淡影、HP 条保持原亮度。`invisible_fade_check` 12 PASS。
- **塔状态滤镜迁 GPU并修正 SILENCE**：原版塔 `CLOUD→weakGrayFilter+darkGlow`、`COLD/COLD_SLOWF→blueFilter`、`SPEED_UP→purpleFilter`；`SILENCE`不在 autoFilter，只停火和显示状态图标。删除旧 `TowerView` 的 `get_image/get_pixel/set_pixel/ImageTexture` 逐像素滤镜和纹理缓存，改 `tower_status.gdshader` 的单塔 ShaderMaterial，只染主塔身，不染等级字、描边、施工架、完工白闪。实际截图对照 normal／cloud／silence／cold／speed：silence 塔区与 normal 像素差为 0，其余灰／蓝／紫生效。`tower_status_filter_check` 13 PASS。
- **补回炸弹陷阱／火山的DARK两秒黑化，并校正机关BurnCold、蓝染与范围缩放**：原版`Trap.attackEffect KIND_BLAST`在爆炸伤害前给命中狼挂`STATUS_DARK,2`；`Barrier`火山也对范围内狼先挂DARK再叠燃烧。此前项目只做直伤、没有该视觉状态。现炸弹bomb路径与火山机制均先挂2秒dark，反应炉/核电厂不误加；复用独立GPU狼身层增加`effect_mode=2`，按原版`darkFilter`三通道暗化加`darkGlow`黑色轮廓，优先级DARK>CAST，保留受击flash/alpha且不染HP条。真实窗口GL截图确认蓝紫狼变暗棕黑轮廓。继续对照原版发现火山不是直接扣血，而是把`min(hpMax×比例,上限)^2`写入BurnCold正值，由既有每秒√value跳伤/减半结算；现已改`apply_burn_cold(dmg²)`，实测小火山写入216.1且触发当拍不直伤。反应炉补上对狼`BurnColdStatus(-v2)`与`lastSpeed=0`，保留SLOW(v0时长/v1减速)、原v3直伤和塔COLD；核电厂不误加。又补原版反应炉/核电厂爆发BaseEffect的`blue2Filter`：R'=.1R+.2G+.1B+100/255、G'=B'=.5G+.5B+100/255，新GPU shader只挂该次AnimatedSprite实例，反应炉/核电厂1、2蓝染，火山保持原色；真实窗口两实例shader编译且显示。原版爆发缩放`_range/1000`也已补：火山/反应炉2000→2.00倍、核电厂2500→2.50倍，旧项目固定1.0把大范围爆发画小。原版本体`BaseBuilding.attackTween`也补：触发先0.1秒压到(.95,1.15)，再0.1秒回弹(1.05,1.05)，项目按Tower既有约定再0.08秒回1.0避免连续爆发累计变大；只影响本体绘制不改占位/范围。顺手修正播放器`effectHedian`只登记1x导致运行永远选低清的问题，现1x/2x/3x均登记。`dark_filter_check` 10 PASS、`mechanism_burst_tint_check` 14 PASS，mechanism_check、机关美术、BurnCold伤害、陷阱FX、cast滤镜、几何与架构回归通过。

### FX3 · 施法打断与最终规则收口

- **SILENCE／INTIMIDATE现在会立即打断施法中狼**：原版`BaseUnit.addStatus()`对Monster获得这两种状态会`breakCast()`。项目原先只有眩晕会打断，沉默/威吓只阻止下一次触发，正在读条的技能仍会放完。现`HitResolver`通用状态分支对目标有`interrupt_cast`时调用，覆盖塔命中的沉默/威吓；诅咒到期范围沉默`_apply_cuss_silence`也逐个打断。新增`cast_interrupt_status_check` 6 PASS。此前的传送免伤/门禁、`eventSkill _canCast`与warmup冷却区分、`resHeight>0`离地整段跳过均已按原版保留并有回归。
- **延时爆炸陷阱引信改回原版黄色外光**：原版`Trap.attack()`在delay>0首次等待时给resourceObj挂`getGradientGlowFilter(YELLOW)`，真正到期走expend清filter再播attack。项目此前用warm modulate把整张贴图乘黄近似。现新增`delay_glow.gdshader`只叠25tap黄光不改本体色，pending挂GPU材质，爆炸/耗尽/返还/复位均清除；`trap_fx_check`相关断言更新并全部通过，陷阱、机关与架构回归通过。
- **stopToDead死亡灰化改为原版系数并只染狼身**：原版grayFilter为`.3086R+.6094G+.082B`，作用于resMonster；项目旧实现给整个Enemy挂`.299/.587/.114`灰度material，会把HP条、状态标记和阴影一起变灰。现删除整节点material，复用GPU狼身层新增mode3，dead_gray优先于DARK>CAST，alpha不变且无外光。真实窗口探针蓝紫狼变纯灰、shader无错；`dark_filter_check`扩至12 PASS，death_delay、burst_death、cast/invisibility/architecture回归通过。
- **普通击杀补回原版延迟淡出**：原版普通死亡（无复活/转生/自爆）不灰化，die动画与延迟淡出是两条并行Tween：自死亡起`DEAD_TIME_DELAY=1s`后用`DEAD_TIME=.5s`把resourceObj.alpha淡到0再clear，淡出不等待die时长。项目原先die播完即queue_free；初版补法错误串行等待die完再补delay，现改为独立fade Tween固定从死亡起1秒开始、1.5秒释放，若die更长可重叠淡出。即时退出战斗/掉落奖励结算不变。`normal_death_fade_check` 6 PASS（NORMAL无灰、alpha初始1、1秒后仍有效、淡出中段实测.814、无整节点material、满1.5秒释放）；death_delay/burst_death等回归通过。

### A1 · 音频配置流程接入首批原始音源

- 新提供`gameSound`目录26个MP3已复制到`assets/audio/game_sound`并由Godot导入。核对原版`SoundManager`/`GlobalString`后分类：25个是`SOUND_*`音效，`fight001`是`MUSIC_FIGHT_001`循环音乐；`burn/cold/crit/poison/beatBack/teleport`六个ID在本批确实缺源，没有伪造。
- 新增`data/audio_config.json`注册每个ID的文件、类型、bus、循环、音量，并单列missing原因。
- 新增`AudioManager` autoload：启动读取配置、校验每个AudioStream真实存在且时长>0、自动创建`SFX`/`Music`总线、共享16路音效池、`fight001`循环MusicPlayer；`play_sound`对缺源ID返回null并记录`last_missing_id`。
- 原版右侧音效/音乐按钮不再禁用压暗：按AudioManager状态切原版`UI_btn_audio(_close)`/`UI_btn_music(_close)`图标；点击后总线静音/解除，音乐关闭时停播、重开恢复当前曲目，设置保存到`user://audio_settings.json`（默认开，对应原版ShareSave默认sound/music=true）。
- `audio_config_check`15 PASS：26源有效、6缺源安全、两总线、25音效实际池播放、fight001循环播放、静音恢复与HUD开关状态。完整关键清单加入后从头重跑：**162通过／0失败／共162**。
- 已接首批原版事件音效：Tower.fire按魔法塔→`magicFire`、重炮fallAcc→`bigFire`、其余→`smallFire`，范围光攻→`allAttack`；Bullet命中按魔法/重炮/普通→`magicHit/bigHit/smallHit`（light不误播），MISS→`miss`；Trap爆炸→`blast`、尖刺/击退→`stab`、夹具→`clamp`、减速→`slow`；Enemy死亡→`wolfDie`、漏羊→`sheep`、胜利→`passMap`、失败→`fail`。已加AudioManager退出停播释引用。专项音效/HUD/塔、弹道、陷阱、死亡回归功能PASS；部分测试立即quit时仍有AudioServer资源退出提示待清理，不能称全量零告警。外围建造/升级/宝石/金币/奖励/倒计时与自动音乐切换仍未接线。

- **继续接音频外围事件**：建造成功开工播`build`，施工/升级倒计时完成及经验升级播`buildUp`；塔宝石镶嵌/取回播`gem`；战内金币spend/earn/refund播`gold`；进入战斗自动循环`fight001`，离场停止且受音乐开关控制。相关音效、塔、陷阱、普通死亡、战斗入场、建筑表现、升级脚手架、金币显示、宝石、工人、架构回归功能PASS。部分立即quit测试仍有AudioServer资源告警；`reward`、`countDown`和缺失六个音源/其他曲目未完成。

- **补接奖励与自动倒计时两类事件音**：`RewardPopup.show_rewards`与`LevelUpRewardPopup.show_rewards`打开即按原版PanelAwardFun播`reward`；自动刷波在剩余整秒变化时按原版自动倒计时Timer播`countDown`（25逻辑步/秒去重，每阶段重置）。`auto_button_check`、`auto_wave_check`、`level_up_reward_check`、`reward_applier_check`、`audio_config_check`功能PASS。此前并发跑专项导致`clear_reward_check`读到另一进程改动的共享钱包/宝石数假失败，单独重跑PASS；功能断言失败不当作通过。全量关键清单从头执行为**162通过／0失败／共162**。仍待清理部分测试立即退出时AudioServer资源占用提示；随后补齐wolfComing（实际波次启动）、lightning（即时闪电，孤立目标0.5音量）与非Boss胜利win（Boss仍passMap）；为此给BattleResultPort补只读is_boss_phase。至此已提供25个音效+fight001音乐都有业务接线，原版音源层面的缺失仍是burn/cold/crit/poison/beatBack/teleport与fight001以外曲目。auto_wave、boss_invasion、clear_reward（修复中间一次缺port方法的失败后重跑PASS）、tower_skill_combat、architecture通过。


- **全量收口**：最后补接wolfComing/lightning/win后从头运行完整关键回归：**162通过／0失败／共162**，日志无ERROR行。提供的25音效+fight001音乐均已接线；仍缺六个原始音效源与其他音乐，逐事件音量/时机未完整实听验收，个别专项立即退出偶发AudioServer资源提示。

- **音频开关语义校正**：发现配置层只做总线静音，会把关闭前正在播放的一次性音效在重开后从半截续响，与原版`stopAllSound`不符；音乐重开原版按`currTime`续播，不是从头。现关音效stop全部池内SFX、重开不恢复旧一次性音；关音乐保存get_playback_position并stop，重开seek原位置继续；新play_music/stop_music清恢复点。`audio_config_check`扩至17 PASS（新增在途SFX全部stop、非零进度保存与恢复断言；headless Dummy实测.012s>0），battle_entry、auto_wave、架构回归通过。

- **音效恢复断言稳定性修正与全量收口**：开关语义修改后首次全量出现161通过/1失败，唯一失败为audio_config_check重开音乐位置断言：seek后立即读取，在负载下Dummy音频线程尚未混音仍读到0。实现未改，测试等待0.08s混音更新并按headless小步进容差断言；单独连跑3次均17 PASS，再从头全量：**162通过／0失败／共162，日志无ERROR行**。原版全量.playSound显式参数审计只见lightning两处(塔/陷阱)带音量0.5；项目塔即时闪电已按孤立目标0.5，当前项目traps.json无原版闪电陷阱KIND_LIGHTNING数据，未凭空加陷阱种。

- **修复空槽镶嵌塔仍开火的错误**：原版`Tower.checkFire`首先判本体无bulletId且无CHANGE_BULLET即return；镶嵌塔的子弹来自宝石技能包，空槽不应有任何开火动作。项目旧逻辑仍会索敌、消耗冷却、播magicFire、触发本体攻击Tween并打出默认弹。现`Tower._tick`在冷却扣减前判空槽直接return，`TowerCombat.fire`入口再加第二道保护；镶入真实宝石后恢复原攻击，取下再次禁止。新增`gem_tower_no_gem_fire_check` 12 PASS：有射程内活狼目标时空槽冷却保持1.0、scale保持1、无音无弹；装gem后实际冷却推进/形变；remove后再次全禁；直接fire也拦截。tower_gem_semantics、tower_effect、architecture（tower.gd 800行预算）通过。完整关键清单加入该回归后从头重跑：**163通过／0失败／共163，日志无ERROR行**。

- **补交四音效与整批fight曲目**：用户从gameUI/dynamic取得burn/cold/poison/teleport四个缺失源及fight002..012；已导入至assets/audio/game_sound（共41文件）。配置校验现41 AudioStream有效=29 SFX+12循环Music；missing只剩crit、beatBack（原名beatBack与脚本小写beatback上游都无文件）。四个新音效的导出ActionScript只有GlobalString常量，完整40处playSound均为其它常量，未见这四者调用点，因此只做配置/可播放，不编造战斗绑定。发现并还原原版GameMap.getMusicName映射：m2B/m0A→fight010，m4A/m3/m0B→fight005，m4B/m5/m6→fight004，m7/m8A/m8B/m8C/m0C/m0E→fight011，m9A/m9B/m9C/m10/m11/m0D/m0F→fight012，其余fight001；BattleSceneRoot按当前关卡地图选曲并停自身曲目。fight002/003/006/007/008/009已可播放但导出代码未引用，未自动分配。随后按用户指出“fight音乐只应在战斗时播”和源码复核纠正时机：原版MapTimer.startTimer只在GameMap.startFight（真正迎战）启动，endFight立刻stopTimer。初版误在进入战斗场景就播且到离场才停。现备战建造阶段静音，首次start_wave成功才按地图开始对应fight曲，后续波次不重启同曲，胜利/失败及离场都停止。audio_config_check扩至22 PASS（含41源、12曲可循环、映射断言、清理手工测试曲后进入m2B预备静音、实际start_wave才播fight010、离开停止）。另复核crit/beatBack：全部导出AS仅GlobalString声明，40处playSound全无引用，MapTimer.loadSound预载列表也无二者；上游原名/小写404，证据指向未使用的残留常量，保留missing不伪造。完整关键清单从头运行：**163通过／0失败／共163，ERROR行0**。战斗音乐时机纠正并稳定清空m2B测试存档后再次从头全量确认：163通过/0失败/共163，ERROR行0。

- **修复战斗结束音乐未自动停止**：复核原版MapTimer.stopTimer由GameMap.endFight最前调用。项目虽在BattleResult.on_victory/on_defeat调用stop_music，但用户实际仍遇到结束不停；不再只依赖结果方法某一条路径。现在BattleSceneRoot连接battle_runtime.events.level_ended，一广播立即stop_music；_process兜底发现phase ENDED且仍播本场track也立即stop；保留结果方法显式停止。`clear_reward_check`新增真实验证：通关前强行play当前地图track并确认playing，然后result.on_victory后断言current_music_id空且AudioManager.music_player().playing=false——PASS；audio_config_check22 PASS、architecture PASS。此次加固前全量163已通过，加固后直接相关专项通过。

- **修复“关音乐开战，再打开音乐无声”**：play_music原先在music_enabled=false时先return，MusicPlayer尚未创建但current_music_id已记下；之后点开音乐_apply_bus_state因player==null无法恢复。现关闭时仍创建MusicPlayer、装载并记住当前fight曲但不play；点开即play该曲。audio_config_check新增2项现24 PASS（关闭首次请求fight002→仅记住/不播→打开后playing且current=fight002）。含结束音乐三层保护与关音乐开局恢复的全量163项从头通过：163通过/0失败/共163，ERROR行0。


- **签到奖励表开始落地**：新增`DailyRewardCatalog`读取线上核实的`everyday_gift`9档（w和5.2，递增至1.0）：金币[min500,max1000]闭区间；高级宝石5种、3种陷阱、wexp_A、rmbbt、sl1..4、texp_A、mc及初级宝石5种按原表递增w作为累计概率阈值roll。新增`DailyService.claim_daily_reward(rng)`用RewardBundle/RewardApplier实际入账并沿用每天一次、连续天数；明确标注是离线权重近似，不等同原服务器下发的个人hit/miss结果。新增`daily_reward_config_check` 6 PASS（解析/类别/4000次种子分布9档全达/首日领取入账/同日幂等/完整恢复）；daily_service、profile snapshot+restore、inventory、texp及architecture回归通过。签到入口UI/奖励展示仍未做。完整关键清单加入该专项后从头重跑：**164通过／0失败／共164，日志无ERROR行**。

- **每日签到入口与领奖UI可用**：大本营≡菜单新增「每日签到」，打开新增的模态签到层（连续天数、今日可领/已领状态、领取按钮、本次奖励文字、关闭/Esc）。领取按钮真实调用DailyService.claim_daily_reward，成功后PlayerProfile.flush并刷新HUD金币；同日再次触发不加钱/不涨连续。新增`daily_signin_ui_check` 6 PASS，真实按钮链路产出本次获得lan1×1并恢复测试前存档；camp_hover/menu_bubble/profile_restore/architecture通过。当前为项目自绘简洁模态，不复刻原版签到逐帧美术。加入后完整关键清单从头运行：**165通过／0失败／共165，日志无ERROR行**。

- **签到连续天数补漏签重置**：原DailyService跨天只清claimed，却保留旧streak，玩家漏签多天后仍继续累加，不符合“连续签到”。现_refresh用真正领取日last_claim_date与今天UTC日差：gap>1把streak归零；次日仅打开界面不领（gap=1）不会提前清零，连续领取保持+1，断签后重新从1开始。daily_service_check扩充这些断言并通过，daily_reward_config/daily_signin_ui/profile_restore/architecture通过。完整关键清单从头重跑：**165通过／0失败／共165，ERROR行0**。

- **签到奖励显示本地化名称**：DailyRewardCatalog标签不再直接显示lan1/rmbbt等内部ID；宝石走GemCatalog.display_name、卡片/物品走ItemCatalog.display_name，缺名称表时安全回退ID。daily_signin_ui_check实际结果由“lan1×1”变为“魔铲×1”且全部通过；daily_reward_config_check通过。完整关键清单加入后从头重跑：165通过/0失败/共165，日志ERROR行0。

- **更正签到概率解释**：初版把everyday_gift的w当普通权重除以总和5.2，导致首档约3%、末档约19%；但w严格递增且末档恰为1.0，是累计概率阈值。已改为rng.randf()后取首个w>r的档，理论各档15%/5%/15%/15%/10%/5%/15%/15%/5%。4000次固定种子实测[623,212,576,566,412,210,570,610,221]全达且接近期望；仍属离线近似，不能证明服务器内部实现。daily_reward_config_check6 PASS并更新测试标题。随后从头运行完整关键清单：165通过/0失败/共165，日志ERROR行0。

- **挑战/梦境线上配置变为可读目录**：新增只读`ChallengeConfigCatalog`消费`data/server_20261226/dmap_cfg_fresh.json`与`config_fresh_extract.json.activity.active_dmaps`。可读17张dmaps（名称剥离dmaps_n^本地化占位、难度/收益/间隔/规则），17张active集合与dmaps完全一致；每图6档活动奖励；dm_opt_cfg如pk_gold_factor=2/defeat_boss=1/tower_exp_limit=5；16个狼等级难度段查表（399→25、400→default100）；dm_building wall/tower模板。新增`challenge_config_catalog_check` 8项PASS。仅只读数据目录，尚未生成可玩挑战关卡/奖励UI/完整挑战规则，不把目录接入冒称玩法完成。完整关键清单加入该专项后从头运行：**166通过／0失败／共166，日志ERROR行0**。

- **挑战配置目录扩到解锁链并纠正报告数字**：ChallengeConfigCatalog新增umaps_pass_by47项、maps_order实际46项（前后报告/入库说明曾笼统写47，已用原始JSON核实并更正README/问题清单）、前置列表/要求分数/显示名剥离前缀/dangling前置检查。样本m2Bw4前置m2B、pass_score700、枫威瀑布；47条所有pass_by引用均存在，无悬空边。`challenge_config_catalog_check`从8项扩至11项PASS，architecture PASS。仍是只读目录，未把这些解锁规则接到主线解锁或挑战入口。 首次全量出现audio_config_check重开音乐位置仍为0的调度型假失败（Dummy音频线程在负载下未在固定80ms内更新seek位置）；改为最多2秒轮询等待位置反映seek，产品恢复逻辑未弱化。复跑完整清单：**166通过／0失败／共166，ERROR行0**。

- **签到9档全部经过实际RewardApplier分发测试**：此前专项只验Bundle构成和随机领取中的一个档；新增ProbeTarget，对9档逐一调用RewardApplier.apply并逐项比较金币/宝石/物品结果与Bundle一致。daily_reward_config_check扩至7 PASS；覆盖所有类别，不再只靠被抽中的单档入账。

- **挑战/活动奖励转为可入账Bundle**：ChallengeConfigCatalog新增gift_bundle(map,tier)读取17张活动图dmap_gifts；102个档全部生成非空RewardBundle，gem进gems、card/snarp进items。实测m0G第1档：hei4×3、ybb×1、dalic×5、lqxfj×1；越界档返回null。新增initial_bundle解析dm_opt_cfg.init_properties：初始金币4000、mc×3及六类4级宝石。challenge_config_catalog_check由11项扩至14项PASS。仍未真正发放这些奖励或生成可玩挑战/活动界面。完整关键清单加入该扩充后从头运行：166通过/0失败/共166，日志ERROR行0。

### 更正说明（2026-12-27）

- 本节此前还列有一批噩梦模式条目：噩梦规则与数值核对、整局框架、噩梦币与专用塔表、独立 HUD、受管战斗接线、存档与入口等。它们属于本轮后来被用户决定回滚的受管噩梦工作，相关功能主张已撤回，专项测试通过数也不再代表回滚后的当前状态；噩梦规则与数据的只读调研如有留存，仅作内部研究资料。上方音频、每日签到、挑战配置只读目录等正常前线记录保留。

### 稳定性

（2026-12-27 注：以下“稳定性”与“接下来”为 2026-12-25 当晚的原始记录，当时测试数字不代表回滚后的当前状态；后续正常前线工作见本节上方。）

- 修正 `boss_invasion_check` 的过期假设：加入显示深度排序后，`enemy_container.get_child(0)` 是最前显示单位，不再是首个生成单位；测试现读取实际生成名单的槽位 0 验证“第一槽必须是 Boss”。复跑 PASS。
- 新测试已加入关键回归清单；全工程 headless 解析 0 错误。
- 收尾时从头运行完整关键回归清单：**156 通过／0 失败／共 156**。期间修复了 `run_key_tests.ps1` 在 Windows PowerShell 5 下因无BOM的中文被误解而无法执行的问题；补做 `effectHedian` 2x/3x 后才通过全量几何门禁。撤回误接的右侧scale按钮后已重新从头跑完156项，仍全部通过；随后新增`enemy_can_cast_gate_check`、`dark_filter_check`、`mechanism_burst_tint_check`、`cast_interrupt_status_check`、`normal_death_fade_check`并先后从头跑完整清单，最新为 **161 通过／0 失败／共 161**。

### 接下来

- 继续逐技能验证剩余原版特效语义；确认单体嘲讽与未知编号效果的真实调用。
- 继续对会影响游玩的原版战斗/界面差异做专项核对；补足可视化实机截图验收。
- 仍暂缓：音频（本地导出无音频源）、新手引导、本地化、设置界面、金币买经验、签到入口/奖励表、挑战关、狼群养成/编队、`drws`调任文书、`rmbbt`入梦棒棒糖；防线PvP、暂停、完整回放校验、Tower.power仍在范围外。

## 2026-12-24

今天没有新增玩法，主要把战斗表现最后几处细节逐项对回原版，并做了一轮从实机截图、原版源码到素材帧的 UI 审查整改。

### C1 · 子弹、阴影与墙上陷阱弹对齐原版

- **确认出生缩放是原版机制**：原版 `Tower.as` 开火后把子弹从 `scale=0.4` 在 `0.1s` 内补到 `1.0`，项目原本实现一致，保留。之前怀疑“原版没有出生动画”是漏看了 `Tower.as`，已更正。
- **核对子弹显示大小**：PNG 里特别大的“哨塔弹”实际是一枚约 20px 的灰色 `bullet010` 与蓝灰齿轮形对象重叠。原版按地图画布整体缩放，项目已有同样的地图取景逻辑；在真实 m4B 地图中复拍了哨塔开火，子弹约 22×23 屏幕像素。
- **修正首帧与销毁顺序**：塔/陷阱开火当 Tick 先走完出生第 1 步，首次渲染不再停在新弹起点；命中、漏弹、穿透结束或落地时先隐藏弹体再释放节点，命中点不再多显示一帧飞行弹。
- **按原版重做子弹阴影**：改用原版共享的 65×50 阴影素材，按 `shadow` 倍率、`radii` 和飞行高度淡出计算，不再给所有子弹画固定半径的实心黑圆；同时修正了缺省 `shadow` 被错误读成 0 的问题。
- **墙上陷阱弹恢复原版弹道**：基础速度从错误的 150 子格/步改为 100 子格/步，恢复 2000 子格以内按距离减速、`GuidedBul02` 追踪（转向 0.25、倍率 1.0、每步 +1 子格加速度），并恢复 `cuantiandan → bullet110`、`qixi → bullet140` 的贴图、起始朝向和随机偏角。

### U1 · 分类按钮恢复原版两帧蓝色选中态

原版 `PanelBaseFun.typeChangeEnable()` 对分类按钮的做法是：全部先回第 1 帧棕色，选中的切到第 2 帧蓝色、禁用再次点击并提到最上层。原版 `material.swf` 里建造 2 类、背包 5 类、商店 5 类按钮都各有两张 PNG，之前只取了 `asset_index.still` 指向的第 1 帧，误以为没有选中图。

![建造菜单塔类蓝色选中态](images/progress/2026-12-24-build-blue-tabs.jpg)

*建造页：塔类为原版第 2 帧蓝色选中态，辅助类保持第 1 帧棕色；切到辅助类后蓝色跟随选中项。防御塔卡片随后也按舞台倍率放大并重新居中，见 U4。*

![背包五类蓝色选中态](images/progress/2026-12-24-bag-blue-tabs.jpg)

*背包：镶嵌、机关、特殊、狼卡片、狼道具五类恢复原版棕色/蓝色两帧切换，初始镶嵌类为蓝色。合成页下方的同一组分类也一致。*

### U2 · 商店恢复为当前画面的模态浮层

![商店悬浮在当前大本营画面上](images/progress/2026-12-24-shop-overlay.jpg)

*商店直接在当前大本营上叠 50% 黑色半透明遮罩；不是切到独立页面，关闭后原地返回。*

- 对照原版 `ShopPanelFun → openPanelFun(ShopUIBox) → MainTips.set_centerTips(panelBase, 0.5)` 与 `MainTips.setShield()`，恢复「当前画面 + 50% 遮罩 + 商城面板」的模态结构；底栏商店和「≡ → 商店」打开同一个原地浮层。
- 缓存的大本营/战斗画面保持不动；关闭只移除浮层并恢复遮罩下的 HUD。
- 按原版舞台换算：760×650 时面板左上 `(99,19)`、下缘 507，底栏上沿 515，留 8px；项目 `stage_scale=1.4` 时面板下缘 709.8、底栏上沿 721，留约 11.2px。
- 补回底栏之前漏掉的「商店」按钮，七按钮顺序恢复为：建造、背包、合成、兑换、苦工、商店、日志。
- 商店分类也改为原版蓝色选中帧，并修正原热区整体偏上约 30px 的问题；不再用项目自绘的橙色下划线或半透明压暗代替选中态。

### U3 · 其他 UI 清理与宽屏修正

- 六张不可点击的「邀请好友」占位卡改为居中的「暂无好友功能」文字；打开建造/背包/合成或大本营浮层时自动隐藏，返回后恢复。
- `+波`、`秒建` 调试按钮默认隐藏，仅调试参数或显式调试开关可见。
- 大本营驯化营/竞技场面板去掉泄漏到正式界面的开发占位说明。
- 修正宽屏下大本营 HUD 不跟随居中的 760×650 舞台的问题；顶栏、底栏、按钮与文字现在一起对齐舞台。
- 补上塔攻击动画回归的只读接口，去掉脚本错误和过期 HUD 预览夹具。

### U4 · 建造卡片随舞台放大并排整齐

实机复查又发现：底栏木纹和分类页签都随 `HudSkin.stage_scale=1.4` 放大了，但装防御塔的卡片、图标、文字和按钮仍是原版裸尺寸 `83×101`，所以五张卡挤在底栏中间，显得又小又空。

- 原版 `UI_panel_build_card` 为 83×101、卡距 103；现在外层卡槽按 `CARD_SIZE × s` 预留完整布局尺寸，内层原版卡面连同文字、图标、“建造”按钮统一乘 s。
- 1064×910 下每张卡从 **83×101** 放大到 **116.2×141.4**（线度 ×1.4，面积约 **1.96 倍**），相邻卡节距约 **145px**（=103×1.4 的整数取整）。
- 五张卡总宽由约 **527px** 增至 **696px**，占 721px 卡片视口的 **96.5%**（原来约 73%）；整排左右只留 **12.0 / 12.8px**，五张同 y、等距。
- 卡片在 182px 高视口内垂直居中，并把透明建造栏整体上提 6 舞台像素：卡面 y=`760.6..902.0`，距上方分类页签 3.2px、距木纹底 6.6px，不压页签也不贴屏幕底。
- 翻页键按原版 `UI_panel_build` 的位置独立挂在底栏两侧，不再占卡片 HBox 的宽度；塔类 1 页切到辅助类 2 页时，箭头出现但五张卡的 x/y/尺寸逐张不变，不再横向跳动。
- 新增 `build_cards_layout_check`：**20 PASS**；`build_tabs_check`、`buildings_check`、`hud_skin_check`、`build_presentation_check` 等相关回归全部通过。上方第一张建造截图已换成最终放大后的实机渲染。

### 稳定性

- 修复 `path_for_original()` 把未定型的出口数组传给 `Array[Vector2i]` 参数的真实寻路错误。
- 修复飞行寻路测试未初始化 `runtime.pathfinding` 导致关键断言被脚本错误跳过的问题；该测试现为 **55 PASS / 0 错误**。
- 敌人终点测试改为确定性推步并检查跨帧节点有效性，多次复跑均为 0 报错。
- 动画测试迁移到只读快照和公开预览接口，不再直接写动画私有字段。

### 验证

- 新增并通过：子弹生命周期顺序、阴影规则、墙上陷阱弹速度、UI 清理、分类选中态、商店浮层等专项回归。
- 建造 2 类、背包 5 类、商店 5 类分类选中态均有真机渲染复查；`ui_selected_state_check` 7 PASS，`ui_shop_overlay_check` 9 PASS；`build_cards_layout_check` 20 PASS。
- 子弹/贴图/加速、宝石、塔技能、狼技能、状态、死亡、Airborne、Morph、Reborn、建筑、路径、动画几何与架构相关回归全部通过。

### 接下来

- 继续做原版 UI 细节对账：右侧尚未接线的占位控件、其余面板与交互状态。
- 优先处理会影响实际游玩的一致性问题；音频、好友、部分营地面板交互仍按既有范围留待后续。

## 2026-12-23

今天没有新增玩法，主要把「看起来偏小的狼」一路追到了整条 SVG 素材烘焙链，修正了原版显示比例与纹理横纵比。

### R1 · 攻击特效：按 SVG 自然页面重新烘焙

![攻击特效修复前后对照](images/progress/2026-12-23-fx-bake-before-after.png)

*八个代表特效首帧的原生 1x 像素前后对照。左列旧图被强制拉到 FFDec 光栅画布大小；右列从原始 SVG 页面按比例直接栅格化。*

### R2 · 图标与陷阱：保留显示尺度，只修正形变

![图标与陷阱显示预算等比适配前后对照](images/progress/2026-12-23-r2-ui-before-after.png)

*图标为 1x 逻辑纹理放大 3 倍展示。`sl1/cloud/revive/shield` 与陷阱 `yuanxiao1` 此前被横向或纵向多拉了一截；现在在旧显示预算内等比拟合，不改变 UI 布局尺度。*

### 已完成

- **狼恢复原版原生 1:1 显示**
  - 原版稳定态是 `scale=1.0`，碰撞半径只负责占地，不用于缩贴图
  - 移除了工程自加的按碰撞半径缩小贴图公式；旧公式只保留给无原版数据的素材兜底
  - 145 只原版狼里此前有 142 只被缩小，中位约 0.655；现在 `renzhel/eljj/lysme` 等恢复 61/109/103px 原生宽度
  - 碰撞、速度、技能和伤害数值均未改动，血条跟随实际视觉高度
- **查明并修正 SVG 烘焙横纵比问题**
  - 根因：旧脚本把 FFDec 光栅 PNG 画布宽高同时当作 Inkscape 的 `export-width/export-height`；光栅画布与 SVG 页面比例不同时会非等比拉伸
  - 攻击特效采用 R1「SVG 自然页面」：共 **48 个攻击特效**（新烘 47 + 复查补迁旧 `allAttack`），1x 为 `round(Wsvg)×round(Hsvg)`，2x/3x 每档从矢量直接渲染
  - 图标/陷阱采用 R2「统一显示预算拟合」：保留旧纹理的显示尺度，只将 SVG 等比拟合进去；既不拉伸，也不把背包/技能图标无故缩小
  - 共修正 **48 个攻击特效、242 个图标、44 组陷阱动画**；攻击特效 1962 张、图标 240 张、陷阱 471 张纹理相对旧版实际改变
  - 重算攻击特效 pivot 表；旧 `allAttack` 从 61×57 恢复 41×37，pivot 同步更新；其余 8 个旧攻击特效仅整数取整量级差异
- **把经验固化为规则和工具**
  - 新增受控 SVG 烘焙器、三份验收基准、pivot 自动提取器；旧的强制双尺寸临时脚本已停用
  - 新增实际导入纹理尺寸门禁：校验 R1 48×3=144 条攻击纹理/pivot、R2 图标 726 个纹理尺寸及陷阱 132 个 SpriteFrames / 1725 个状态帧引用
  - 二次扫描了其余多分辨率素材：只发现 1px 级别的整数取整尾差，没有新的明显拉伸

### 验证

- 动画几何门禁 20 PASS / 0 FAIL（含 R1 的 144 条尺寸与 pivot 检查）
- SVG 烘焙基准门禁 6 项全过（攻击 R1、图标与陷阱 R2）
- 狼技能特效 119 PASS / 0 FAIL；狼技能、状态抗性、地图情报 UI、HUD、物品图鉴、背包、陷阱与图标气泡等回归全部通过
- Godot 重新导入全部变更纹理；未改碰撞、战斗数值或 UI 布局

### 接下来

- 继续做原版视觉与界面细节对账，并把已确认的素材口径纳入后续新素材烘焙

## 2026-12-22

![选关大地图重制后的四页预览](images/progress/2026-12-22-world-map.jpg)

*选关大地图重制后的四页预览（开发截图）。*

### 已完成

- **选关大地图重做**
  - 四页底图改为按原版 650×450 遮罩从原始 sprite 像素裁切，不再整页压缩到目标尺寸
  - 恢复原版木框比例与地图偏移关系，移除了旧场景里破坏比例的手调缩放
  - 状态标记按原版注册点设置 pivot；四页图名和 46 个地名逐字核对 `TheWorld.swf` 文本项
- **统一战斗交互模式**
  - 新增 `BattleInteraction`：常态 / 放塔 / 移塔 / 机关 / 移除障碍统一为互斥状态
  - 切换、取消、落点成功或失败、进入战斗阶段都会完整清理旧模式的幽灵、HUD 和字段
  - 建造预览改由模式机每帧驱动，幽灵预览和吸附恢复实时跟随
- **放塔表现层**
  - 进入放塔自动显示整图可建/不可建格，并纳入当前塔、机关、障碍的动态占位
  - 合法候选显示射程椭圆（含最小射程内圈）；候选变化时实时预览「假设此处建塔」后的新路线
  - 光环塔预览显示十字范围，并高亮会被光环加成的塔；普通塔候选落入已有光环范围时，也会高亮对应的光环源
  - 非法、取消、切模式或退出时，所有范围、高亮和临时路径都会还原
- **文档与素材整理**
  - 新增 UI 定位手册，整理 Anchor、Pivot、图形原点与标记落点的注意事项，并放入项目文档
  - 外置 SVG 素材按项目用途目录整理，旧工作区内容完成迁移并清理重复目录

### 验证

- 关键回归测试 106 项全部通过
- 新增战斗交互模式、放塔表现层和光环预览的回归检查

### 接下来

- 继续核对界面细节与原版表现，补齐剩余交互边界和系统验证

## 2026-12-21

### 已完成

- **地图情报功能**
  - 前线 HUD 右上角进度徽章下方新增「地图情报」入口按钮
  - 整理出当前地图的普通狼池、技能、正式 Boss、全部正式 Boss 列表和解锁宝石奖励
  - 还原地图情报弹窗：普通狼卡显示立绘、名称、技能图标和悬浮说明；Boss 卡使用原版卡片
  - 弹窗改为从原版 SVG 中分离图层，以 2 倍分辨率转换成 PNG，再在 Godot 中按结构重新拼装
  - 有解锁奖励的地图会显示奖励区；狼卡超过 7 张时支持横向滚动
  - 地图情报入口的位置和等比缩放已作为 HUD 编辑器参数，可在 Godot Inspector 中调整

### 验证

- 地图情报后端测试、UI 测试通过
- 关键回归测试 103 项全部通过

### 接下来

- 继续补齐界面细节，核对原版战斗与地图机制
- 推进剩余的系统功能和稳定性验证

## 2026-12-20

### 已完成

- 塔单位的通用状态与状态滤镜、原版状态特效
- 狼施法动画的起手、结束和取消/打断生命周期
- 大本营复用前线 HUD 布局
- 塔头顶等级气泡、宝石卡片提示与部分界面细节

### 验证

- 相关回归测试通过
