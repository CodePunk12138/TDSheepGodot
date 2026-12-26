# 每日进展

项目整体方向见 [项目计划](PROJECT_PLAN.md)。

## 2026-12-26

今天主要推进噩梦模式的本地规则、整局框架和真实战斗接线，同时补齐金币与塔经验相关的几处可验证差异。

### N1 · 噩梦规则整理与金币公式

- 梳理梦境的开局、回合、退出、宝箱与奖励规则；确认普通漏怪每只扣1美梦点、Boss每只扣3点，Boss完胜回1且上限10。特别修正失败扣点的统计口径：`failed_num`按权重计总扣点，不是漏怪数组长度。
- 美梦点可以扣成负值，再由`<=0`判断结束；服务结算结束后不改写为0。`NightmareRun`已按此修正并补回归。
- 用本地`LevelConfig.gold_at_score()`适配噩梦金币：逐波人口取刚完成波次、读取回合前score、整点取整且不再除以2。m2A核验：
  - 最初15轮逐整数吻合；
  - 扩展到无写操作的直接样本后32轮吻合；
  - 最终对41个干净直接正收入轮41/41吻合。
- 修正一个高段数值偏差：Boss50金币实测159，原按旧默认人口19会算175；有效人口校准为17后得159。现在Boss与普通波分别使用适合的人口口径，未知波次缺数据时安全返回0。
- 明确金币公式目前是m2A实测匹配，不宣称已拿到服务端源码；其他地图尚未同强度核验。

### N2 · 塔经验、奖励与份额规则

- 确认每回合`exp`是下一波待分配的塔经验总池；回合上报`exp_tower`后，回包塔经验等于升级扣除后的经验加本波份额，下一池另存于回包`exp`。
- 升级按旧等级`expMax=round(buildValue(level+1))`扣除塔经验，同时消耗噩梦币；支持连续多级升级换算。
- 修正塔份额统计：每次实际发射调用加1，散射、分目标、连击额外弹及光塔每个命中目标分别累计；不再按面板弹数提前一次性加总。
- 击杀+20只归实际致死伤害来源塔；若先前被塔命中、最终由毒／火／诅咒等状态伤害或陷阱杀死，不给塔击杀份额。独立归因变量避免旧`last_hit_tower`误领。
- 噩梦塔的升级经验需求改为原版fresh成长公式。实际界面曾显示17，查明它是`普通升级银币费÷10`的旧临时估算；对存在的梦境塔ID现按`buildValue`计算，例如波动塔Lv1→2需要85，而非17。
- 仍未完成：真实梦境界面升级时的噩梦币扣除尚未完整统一到同一规则；经验总池生成公式仍未解出，离线仅使用明确标注的重复放样本表与缺失分数插值。

### N3 · 本地噩梦整局与服务

- 新增`NightmareRun`：新局10点、4000噩梦币、初始六色4级精华各1与魔铲3；逐回合换波、Boss周期、成功/失败扣点、回点、经验、升级、gift、结束和状态序列化。
- 新增`NightmareService`：周期首次新进免费；已有进行中局继续不耗票；免费名额已用后经真实`ItemInventory.use_item("rmbbt",1)`扣1根棒棒糖；库存不足不建局。
- 接Profile v3 `nightmare`字段与真实SaveCoordinator写盘／恢复；重启后能续同一活动局，不重复扣免费名额。
- 大本营≡菜单新增“噩梦模式”入口、状态面板与开始按钮；真实按钮经Router切到`TowerDefenseGame.tscn`并自动绑定活动局。结束局可确认把未开启噩梦箱带入现实库存，魔铲／宝石／机关／已开箱不随包带出；无箱结束局另行确认清理。

### N4 · 受管真实战斗与体验规则

- 新增真实战斗采集器：旁听漏怪事件记录狼种与Boss标记；只读塔offer、等级与经验；从真实Trap本回合使用次数生成位置→次数的`spend`。
- 新增受管战斗会话，唯一持有当前局、真实运行时与采集器；允许显式结算、镜像塔经验回写与消费offer。相同格、相同塔ID才写回，写回前真实塔不改，成功后清零已结算offer，避免重复分配。
- 受管离线测试模式中，真实开波采用原版噩梦有序狼种组成，不再被主线WaveProgram重新按权重抽取；普通与Boss波均按观测序列构建固定有序`WaveEntry`。
- 真实受管场景验证：9只真实Enemy节点按正确顺序全部出生；真实Tower来源致死伤害→真实死亡生命周期→波次计数自然归零→清波只走一次受管结算，真实塔经验1018、offer0，下一池1048。
- 连续两波夹具成功经验累计、第三波dp耗尽后真实结果走失败而非主线Boss胜利；受管分支跳过旧`distribute_tower_exp`、主线金币／玩家经验及主线通关。
- 当前完整关键回归：**178通过／0失败／共178，ERROR行0**。覆盖真实入口到战斗、自然清波、经验归因、自动托管、服务与存档等全部既有功能。

### 仍待完成（不冒称已可验收）

- 让真实塔自行按射程／冷却／弹道完整打完一波，而非测试直接给真实Tower来源致命伤害。
- 真实Boss波实战回点、宝箱与继续下一波；真实陷阱踩触发→spend同场景端到端。
- 噩梦专用敌人等级、血量、速度与出生时序精确对齐。
- 完整结束返回大本营、暂离恢复与最终人工实玩验收；离线经验池／礼物仍标注为近似，不是原服务器公式。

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

- **线上服务器查证回执与脱敏配置入库**：已给具备浏览器通讯抓取能力的另一个会话发任务并读取结果（原始目录 `D:\desktop\tds_raw\server_probe_5dcb`，只取游戏公开/全局规则，不含凭据）。复核38个音效/音乐常量：36个线上200，仅crit、beatBack（含小写）404；这六个未被导出业务引用的常量（含burn/cold/poison/teleport）确认没有playSound/预加载引用；脚本真正使用的战斗曲只有fight001/004/005/010/011/012，与已还原映射一致。另取得授权只读的签到/活动/挑战配置全局子集，并脱敏复制到`data/server_20261226/`：everyday_gift9档权重、active_dmaps17张、umaps解除链47图、pass_map_gift46项、level_up_gift51项、dmap 17张/11规则/16难度段等。旧缓存与新抓配置一致；未包含账号数据。签到界面/权重发奖和挑战玩法尚未因此自动完成，仅完成数据核实与入库。

- **签到奖励表开始落地**：新增`DailyRewardCatalog`读取线上核实的`everyday_gift`9档（w和5.2，递增至1.0）：金币[min500,max1000]闭区间；高级宝石5种、3种陷阱、wexp_A、rmbbt、sl1..4、texp_A、mc及初级宝石5种按原表递增w作为累计概率阈值roll。新增`DailyService.claim_daily_reward(rng)`用RewardBundle/RewardApplier实际入账并沿用每天一次、连续天数；明确标注是离线权重近似，不等同原服务器下发的个人hit/miss结果。新增`daily_reward_config_check` 6 PASS（解析/类别/4000次种子分布9档全达/首日领取入账/同日幂等/完整恢复）；daily_service、profile snapshot+restore、inventory、texp及architecture回归通过。签到入口UI/奖励展示仍未做。完整关键清单加入该专项后从头重跑：**164通过／0失败／共164，日志无ERROR行**。

- **每日签到入口与领奖UI可用**：大本营≡菜单新增「每日签到」，打开新增的模态签到层（连续天数、今日可领/已领状态、领取按钮、本次奖励文字、关闭/Esc）。领取按钮真实调用DailyService.claim_daily_reward，成功后PlayerProfile.flush并刷新HUD金币；同日再次触发不加钱/不涨连续。新增`daily_signin_ui_check` 6 PASS，真实按钮链路产出本次获得lan1×1并恢复测试前存档；camp_hover/menu_bubble/profile_restore/architecture通过。当前为项目自绘简洁模态，不复刻原版签到逐帧美术。加入后完整关键清单从头运行：**165通过／0失败／共165，日志无ERROR行**。

- **签到连续天数补漏签重置**：原DailyService跨天只清claimed，却保留旧streak，玩家漏签多天后仍继续累加，不符合“连续签到”。现_refresh用真正领取日last_claim_date与今天UTC日差：gap>1把streak归零；次日仅打开界面不领（gap=1）不会提前清零，连续领取保持+1，断签后重新从1开始。daily_service_check扩充这些断言并通过，daily_reward_config/daily_signin_ui/profile_restore/architecture通过。完整关键清单从头重跑：**165通过／0失败／共165，ERROR行0**。

- **签到奖励显示本地化名称**：DailyRewardCatalog标签不再直接显示lan1/rmbbt等内部ID；宝石走GemCatalog.display_name、卡片/物品走ItemCatalog.display_name，缺名称表时安全回退ID。daily_signin_ui_check实际结果由“lan1×1”变为“魔铲×1”且全部通过；daily_reward_config_check通过。完整关键清单加入后从头重跑：165通过/0失败/共165，日志ERROR行0。

- **更正签到概率解释**：初版把everyday_gift的w当普通权重除以总和5.2，导致首档约3%、末档约19%；但w严格递增且末档恰为1.0，是累计概率阈值。已改为rng.randf()后取首个w>r的档，理论各档15%/5%/15%/15%/10%/5%/15%/15%/5%。4000次固定种子实测[623,212,576,566,412,210,570,610,221]全达且接近期望；仍属离线近似，不能证明服务器内部实现。daily_reward_config_check6 PASS并更新测试标题。随后从头运行完整关键清单：165通过/0失败/共165，日志ERROR行0。

- **挑战/梦境线上配置变为可读目录**：新增只读`ChallengeConfigCatalog`消费`data/server_20261226/dmap_cfg_fresh.json`与`config_fresh_extract.json.activity.active_dmaps`。可读17张dmaps（名称剥离dmaps_n^本地化占位、难度/收益/间隔/规则），17张active集合与dmaps完全一致；每图6档活动奖励；dm_opt_cfg如pk_gold_factor=2/defeat_boss=1/tower_exp_limit=5；16个狼等级难度段查表（399→25、400→default100）；dm_building wall/tower模板。新增`challenge_config_catalog_check` 8项PASS。仅只读数据目录，尚未生成可玩挑战关卡/奖励UI/完整挑战规则，不把目录接入冒称玩法完成。完整关键清单加入该专项后从头运行：**166通过／0失败／共166，日志ERROR行0**。

- **挑战配置目录扩到解锁链并纠正报告数字**：ChallengeConfigCatalog新增umaps_pass_by47项、maps_order实际46项（前后报告/入库说明曾笼统写47，已用原始JSON核实并更正README/问题清单）、前置列表/要求分数/显示名剥离前缀/dangling前置检查。样本m2Bw4前置m2B、pass_score700、枫威瀑布；47条所有pass_by引用均存在，无悬空边。`challenge_config_catalog_check`从8项扩至11项PASS，architecture PASS。仍是只读目录，未把这些解锁规则接到主线解锁或挑战入口。 首次全量出现audio_config_check重开音乐位置仍为0的调度型假失败（Dummy音频线程在负载下未在固定80ms内更新seek位置）；改为最多2秒轮询等待位置反映seek，产品恢复逻辑未弱化。复跑完整清单：**166通过／0失败／共166，ERROR行0**。

- **签到9档全部经过实际RewardApplier分发测试**：此前专项只验Bundle构成和随机领取中的一个档；新增ProbeTarget，对9档逐一调用RewardApplier.apply并逐项比较金币/宝石/物品结果与Bundle一致。daily_reward_config_check扩至7 PASS；覆盖所有类别，不再只靠被抽中的单档入账。

- **挑战/活动奖励转为可入账Bundle**：ChallengeConfigCatalog新增gift_bundle(map,tier)读取17张活动图dmap_gifts；102个档全部生成非空RewardBundle，gem进gems、card/snarp进items。实测m0G第1档：hei4×3、ybb×1、dalic×5、lqxfj×1；越界档返回null。新增initial_bundle解析dm_opt_cfg.init_properties：初始金币4000、mc×3及六类4级宝石。challenge_config_catalog_check由11项扩至14项PASS。仍未真正发放这些奖励或生成可玩挑战/活动界面。完整关键清单加入该扩充后从头运行：166通过/0失败/共166，日志ERROR行0。

- **梦境/挑战追加只读查证并纠正数据语义**：另一会话报告已读并入`data/server_20261226/dream_readonly_20261226/`（无凭据）。确认开局user.get_dmap→dmap.pk_wolfs→dp<=0结束；退出set_dmap_status；免费标记dmap_free/rmbbt门票；dmap_gifts是名次6档展示、客户端无领取按钮；真实周轮换来自get_dmap_top每图周四04:00Z起7天，active_dmaps大窗口双套时间需区分。纠正ChallengeConfigCatalog.difficulty_multiplier：原版Wave.difficultRate索引是地图score/killed_sum，不是狼等级，仅改参数语义/文档，区间结果测试仍11+3=14 PASS。报告列出需用户决定的实现设计（周轮换基准、门票消耗、本地服务端推断字段）；真实会改状态的开局/交波请求未调用，本轮没有假装挑战可玩或发放奖励。

- **挑战规则开始从只读目录进入实际行为**：读原版Monster.invasion/GameMap/Wave/Tools源码确认后，battle_spawn噩梦漏怪不再硬编码3/1，改由ChallengeConfigCatalog.trespass_loss读线上trespass_boss=3/trespass_wolf=1；non-nightmare主线不受影响。新增dream_mixture_cost复现ToolsPanelFun.getMixGemGold：base100+min(n,19)*100，0→100、1→200、19/99封顶2000、负数按0；目前仅数据helper回归，未冒称接通梦境合成UI。challenge_config_catalog_check扩2项共16 PASS，nightmare_exp_check/architecture通过。完整关键清单加入后从头重跑：**166通过／0失败／共166，ERROR行0**。

- **修正随机Boss漏过时只扣1点的错误**：接trespass_boss后发现旧nightmare逻辑用EnemyStats.is_formal_boss(pop>=100)判Boss，但原版Monster.isBoss直接取monsterData.isBoss，项目EnemyCatalog注释明确is_boss=true含正式+随机共101只，正式pop>=100仅80只；随机Boss因此被误当普通狼扣1而不是3。battle_spawn现改用enemy.is_boss()交给ChallengeConfigCatalog.trespass_loss。nightmare_exp_check新增随机Boss实例，实扣3点通过；architecture通过。完整关键清单从头重跑：**166通过／0失败／共166，ERROR行0**。

- **梦境排行名次→六档奖励展示映射**：按原版DreamListAwardPanelFun.check_whichSpace与线上dsort["1","2","3","4-10","11-20","21-30"]，ChallengeConfigCatalog新增dream_rank_tier/gift_for_rank：第1名→档0，第2→1，第3→2，4..10→3，11..20→4，21..30→5，0/31未入榜→-1且Bundle null。实测m0G第21名→第6档(hei1×3+dalic×2)。challenge_config_catalog_check扩2项共18 PASS；仅排名奖励只读展示映射，不是手动领取，也未伪造本地排行榜。完整关键清单加入该扩充后从头重跑：166通过/0失败/共166，日志ERROR行0。

- **一次受控梦境开局采样完成并入库**：用户明确授权一次免费采样；另一会话先只读确认dmap_free0/dmid null，再仅对本周开放且已通过的m2A调用一次user.get_dmap（空default_properties，HTTP200/rc0/574B），随即且仅一次dmap.set_dmap_status(status7,m2A)放弃退出。脱敏证据入`data/dream_sample_20261226/`。真实开局：gold4000（与init_properties一致）、dp10（与项目NIGHTMARE_POINTS_MAX=10一致）、exp1018（来源未知）、killed_sum0、mix_gem0、status1、buildings{}、properties={gem,card}（内层计数/ wolfs子树未保留，脚本缺口，不补采）；退出后dmid null、dmap_free由0变1，card.rmbbt19未消耗、其他采样库存未变。未调用pk_wolfs/建设/合成/购买/领取。回合dp/exp公式仍缺，不冒称挑战可玩。新增证据文件已检查无凭据。

- **真实开局样本固定为回归，防证据漂移**：新增`dream_sample_consistency_check` 7 PASS，读取脱敏样本交叉断言rc0/m2A、gold4000=initial_bundle.gold、dp10=项目NIGHTMARE_POINTS_MAX、properties仅gem/card与Bundle非空类别、killed_sum0/mix_gem0/status1/buildings空、dmid null→m2A→null/dmap_free0→1/rmbbt19未扣/mc未变、明确标记mc3/六色4级宝石内层未确认不虚报。仅核对数据，不新增线上请求。完整关键清单加入该专项后从头重跑：167通过/0失败/共167，日志ERROR行0。

- **公开资料核对噩梦规则（源头仍为源码/实测优先）**：读取用户指定wiki的公开SPA包`10-modes`及社区攻略，记录`docs/dream_community_rules_20261226.md`。补充：美梦点初始10、完胜Boss全清恢复1至上限10、归零结束、未开噩梦箱自动转现实；塔经验每发子弹/光塔每目标+1、击杀+20、满级塔份额清零；噩梦无苦工/无建造时间、战斗中可建可移动不能卖、塔用打狼经验；当前玩家指南称排行奖励已取消只余宝箱，与旧dmap_gifts静态配置需区分。发现项目offer只在开火时加stats.projectile_count，未必等于逐发+实际散射/额外弹/光塔多目标命中，列为下一项源码核对候选，本轮未改。

- **玩家逐条确认噩梦规则并整理参考**：新增`docs/dream_rules_reference_20261226.md`，保存21条玩家实测口径+用户PDF《萌新噩梦入门读本by.左辙2025.11.20》摘录。确认：每新局10点/4000币；开局另送六色4级精华各1+魔铲3；每周期首次新进免费，主动放弃后再进耗棒棒糖，暂离可免费续；5槽按个数；普通漏1/Boss漏3无其他改动；完胜Boss波=一只都不进恢复1上限10；输波不结束只扣点；放弃后普通物品作废仅未开箱带回；升级耗噩梦币，实测1级波动塔74币/85经验；Boss每10波，完胜才掉箱；每波结束给若干噩梦币+1随机道具；排行奖励官服取消、单机奖励待另行设计。PDF列六档噩梦箱波数区间与内容、份额机制/非直接伤害击杀不计、满级不分、经验5倍饱和说、波数难度系数0.9..15与配置吻合；未实测处标待验证，包括6倍/5倍冲突与能否卖塔冲突。未改运行时公式，避免把自述攻略冒充服务器实证。

- **收集wiki Dream Maps刷怪参考并从源码确认塔经验分配**：从用户给的公开SPA资源和静态bundle提取内置15图数据到`data/wiki_dream_maps_20261226/`：原始dream_waves JSON、配置旧样本、可读MD、285行CSV；注记普通波wolf1..9按波数个位循环、Boss每10波按((n-10)%100)+10在10..100循环、popu同索引；该wiki默认数据旧于fresh（缺m0H/m8B、旧初始1级精华/旧hardness段），只作大概刷怪参考不覆盖线上真值。原版GameMap.getExpLib/Tower.fire/Monster.injured源码查清：每次有效fire调用offer+1（含散射/Divided/Light每目标/Combo额外弹），直接致死bullet.srcTower.offer+20，满级塔不分母；floor份额后余数按塔顺序逐1分配；梦境towersExp来自服务端开局/回合响应而非客户端kill自增。记录到docs/dream_rules_reference_20261226.md，发现项目现按projectile_count一次加份额、kill用last_hit_tower可能含DoT的偏差待改。

- **真实游玩6波脱敏抓包入库，经验结算首次实证**：用户授权被动抓取的真实通讯19:11快照（70事件/6组pk_wolfs/7次upgrade；zip及脱敏事件）入`data/dream_live_capture_20261226_1911/`，笔记`docs/dream_live_capture_20261226_1911.md`。6/6 sign success、spend{}、dp10→10、killed_sum5→11；exp是下一波总池：sum(exp_tower)==本轮before.exp且回包after.exp==下轮总池；每塔无升级+份额，有升级先扣旧级expMax再加份额6/6吻合（4_0 Lv7 exp812升8扣491＋份额572→893等）。Boss k10礼物baoxiang_A=1在完胜后进properties；wolfs给下一波，prev_wolfs刚打key。升级回包data{}，金币波奖用fresh build_cost推算约138/146/160/151/112/119属推导非实测公式。仍缺漏怪/失败dp、非空spend、Boss回点（dp满10未观察）、下一波exp池与金币精确公式；被动抓包继续，未改用户代理/游戏，不宣称完整公式已得。

- **真实漏怪失败与战斗造墙样本确认规则**：冻结19:18 88事件/7组pk入`data/dream_live_capture_20261226_1918/`，笔记`docs/dream_live_capture_20261226_1918.md`。玩家故意漏2只weisuol：请求sign failed、failed_num2、failed_wolfs两只、spend{}、exp_tower总1320；回包rc0 dp10→8（普通各扣1），killed_sum11→12（失败也计波），status1继续给下一波wolf3。失败波仍完整分经验：4_0已升Lv13先扣1149再+816→1067；8_3 2070+504→2574；exp1320→1335下一池。wall9_5先remove data:true再create qiang wall data:{}；回包仍保留该墙。用户澄清：拆9_5发生在点击开始前，重建发生在战斗中→本样本只实证战前拆墙/战中建墙，未实证战中拆墙或卖塔。源码Wall.sendSell无战斗拦截且梦中不退款（仍待实机验证）、Tower.sendSell有战斗拦截；新建wall按buildCost扣10。由升级172+新墙10推算R7波次金币约115（自动报告105漏算墙费，已笔记纠正），仍推导待直接前后快照。properties不变；下一波gift card.mc1尚未入账，失败样本验证gift随下一波待得而非立刻发。

- **三轮无升级实测直接金币奖励并确认物品gift入账**：冻结19:24 106事件/10组pk（9成功1失败）到`data/dream_live_capture_20261226_1924/`，笔记`docs/dream_live_capture_20261226_1924.md`。R8-R10无任何花费：gold2703→2851(+148)→2994(+143)→3146(+152)，三轮成功均正向但非固定；exp池1335→1478→1498→1567且逐塔入账10/10成立（4_0 Lv13：1067→2138→3460→4881；8_3 Lv3：2574→2838→2994→3071），dp8普通成功不变。修正“每波都送随机道具”：gift在上一回包随下一波预告，可能为空；R7失败后下一波wolf3 gift card.mc1，R8完胜后实入账card.mc4→5；R8回包下一波wolf4 gift snarp.dicicao2(初级地刺草)1，R9完胜后实入账0→1；R9/R10回包下一波wolf5/6 gift{}，R10后properties不变。成功pk回包直接更新properties无额外领取；金币/经验/掉落概率公式仍待更多不同样本。

- **真实游玩10轮经验/金币/奖励资料总表并入参考**：`docs/dream_rules_reference_20261226.md`新增§七，逐轮列gold/dp/killed_sum/exp池/exp_tower/塔等级经验/升级扣费/下一波及gift入账，并把旧“未知”改为实测后剩余缺口。已实证：10/10满池分配、成功失败都结算塔经验、升级先扣旧级、Boss完胜给箱、普通漏2实扣2、三轮无花费直接金币+148/+143/+152、gift提前随下一波且可能空，成功才入账。仍未实证Boss漏扣3/dp不足10完胜回1/dp0结束/非空spend/战中拆塔卖塔/魔铲/合成/开箱；金币与经验池公式、gift概率只有有限样本不能硬猜，排行替代奖励需产品设计。

- **真实战斗道具spend/Boss回点实测，参考升至15轮**：冻结`data/dream_live_capture_20261226_1934/`（142事件/15组pk），参考新增§八/笔记`docs/dream_live_capture_20261226_1934.md`。R11放库存dicicao2(5_1每击80共50次)与baozhatong1(4_3菜鸟单兵雷)，create_building snarp回data{}只扣背包、不扣金币；pk spend{"5_1":1,"4_3":1}，回包场上dicicao2 use_times49、单兵雷耗尽消失；R15 spend{"5_1":13}→use_times49→36，三次空spend期间保持49；确认spend是塔位→本回合触发次数，非金币，freezes/use_mc/mix仍0。三次连续升级4_0实际Lv13→16：扣expMax1315/1493/1683、费183+194+206=583，exp4881→390+份额1323=1713吻合；R11金币3146−583+波收入=2723→160推算。R15完胜boss20实际dp8→9并入账第二箱；直接金币R12-R15=+168/+183/+172/+127，累计7轮直接金币。仍缺Boss漏具体扣点/结束收尾/失败非空spend/魔铲合成等。

- **用户拍板噩梦实现口径，停止追问已明确项**：参考新增§九。每个漏过Boss扣3（特殊多Boss支持时按每只各3，不封成整波3）；结束/放弃暂离/箱带回等已明确规则不再实测追问；失败且本回合用了道具仍按实际使用扣次数、不返还。成功spend样本仅作计数实证，失败同口径为用户确认；后续工作转向实现与仍缺的公式/动作。

- **本地既有金币公式成功适配噩梦，m2A15轮零偏差**：用LevelConfig.gold_at_score但按真实规则取hardA=yield_val15/hardB=hard_ness1.2、p=刚完成波次key的wiki逐波popu、score=killed_sum_after−1、整点round不除2，公式round((2+1.07p)(sqrt(15+1.2(score))/.39)^(2/3))对15轮实测/原版扣费反推奖励全部逐整数吻合（含失败轮115、Boss10 112、Boss20 127、各普通148/143/152/168/183/172/160等）。不能直接调普通wave_gold：其固定map人口/除2给约半值75而非148。新增ChallengeConfigCatalog.dream_wave_population/nightmare_gold_prediction只读helper，明确是单图有限样本适配非服务端源码；新dream_gold_formula_check 15轮+参数/反例/缺失安全全PASS，详docs/dream_gold_formula_20261226.md。经验池公式仍不能直接套exp_at_score（比值不恒定），保留未知。完整关键清单加入该专项后从头重跑：168通过/0失败/共168，ERROR行0。

- **开始编写噩梦整体本地框架**：新增`NightmareRun`纯内存模型及`nightmare_run_framework_check`：m2A新局10点/4000币/初始mc3+六色4级；按score决定普通或Boss键及popu；黄金适配预测；finish_wave成功/失败入账、普通逐个−1/Boss逐个−3不封顶、失败仍score+1发钱分经验、Boss成功回1封顶10、dp0结束拒结算；gift下一波预告与成功入账；upgrade_tower逐级扣expMax和噩梦币（连续13→16实算583/4491）；整局dict往返。`docs/nightmare_framework_20261226.md`列明：纯模型尚未驱动真实BattleRuntime/未接入口存档，exp池与下一波gift由调用方传入，gift失败不入账是设计假设待样本。专项通过、架构通过；完整关键清单现169项从头重跑：169通过/0失败/共169，ERROR行0。

- **修正实际开火份额计法（不含DoT归因）**：按原版Tower.fire每次实际invocation offer+1。`Tower._tick`不再开火前按stats.projectile_count一次加总；改到`TowerCombat.spawn_bullet`每发实际子弹+1（含基础弹/分目标/散射/连击额外弹），`fire_field`每个有效目标+1；`Tower.add_offer`仍屏蔽满级塔。源码确认散射/Divided/Light/Combo分别多次fire。相关nightmare_exp_check、gem_tower_no_gem_fire_check、hidden_immunity_check、architecture均PASS。DoT击杀是否误给last_hit_tower+20仍待改。

- **DoT/陷阱击杀不再冒领塔经验击杀份额**：原版+20归属直接致死子弹；项目旧on_died按last_hit_tower，会被之前命中留下的塔在毒伤随后致死时误领。Enemy新增kill_offer_tower，EnemyDamage在HP首次<=0瞬间冻结归因：仅source是塔、非direct、damage_kind空（直接弹/范围）才非空；毒/火/诅咒direct状态伤害、链接、陷阱、环境致死清空。battle_spawn.on_died只用kill_offer_tower.add_offer(20)，last_hit_tower保留给其它统计。enemy.gd行数约束已调整回1000内。nightmare_exp_check、normal_death_fade_check、death_delay_check、burst_death_check、burn_cold_damage_check、architecture均PASS；随后已补`kill_offer_attribution_check`真实战斗行为回归：塔打伤但毒伤收尾→塔offer保持0；塔直接致死→获+20；测试PASS并加入关键清单（现170项，本轮未重新完整跑全量）。

- **被动抓包扩展至47轮，金币公式复核并修正Boss高段人口**：新快照`data/dream_live_capture_20261226_2008/`（316事件/47组pk；含后续塔建造/镶嵌等新动作原始记录）。用干净无动作轮核对金币模型：32轮中31轮吻合，仅Boss50(score50)实测+159而预测175；wiki默认m2A popu[50]=19，按17预测159精确。已在nightmare_gold_prediction对m2A Boss键采用实测校准人口17（Boss10/20/50均验证），dream_gold_formula_check加Boss50案例通过、nightmare_run_framework_check通过；待以后真实Boss高段样本继续验证30/40/60等。全量170本轮被启动但长时间停在前段，已终止不报全量成功。

- **噩梦框架/份额归因修正后完整全量通过**：重启完整关键清单从头跑完，170通过/0失败/共170，日志ERROR行0。覆盖NightmareRun框架、真实金币公式16案例（含Boss50校准）、实际fire份额与毒杀归因、DoT死亡及既有功能。此前一次全量停滞已终止，不算通过；本次为完整重跑实测结果。

- **最终真实抓包912事件/103回包入库，修正负dp与failed_num口径**：冻结`data/dream_live_capture_20261226_2100/`，笔记`docs/dream_live_capture_final_20261226.md`。抓包已停、代理证书恢复；99success/4failed完整回包+2次断连无回包(seq645/815)。failed_num是扣点总数不是漏狼个数：末轮列3普通+1Boss→failed_num6，dp4→-2；dp不clamp0，<=0结束并自动user.get恢复dmid null/dmap_free1。AMF3原始jsonl dp为U29需符号还原。金币公式对最终41个无dmap写动作直接正收入轮41/41吻合。NightmareRun修为允许dp负值并更新断言通过。新原始动作含塔建造、embed_gem等已冻结未全接。

- **噩梦局间服务与Profile持久化落地**：新增`NightmareService`（当前局快照、首进免费标记、继续局免费、免费用后付费需显式ticket_consumer成功、结束局保留待确认、begin_new_cycle重置免费、不暗扣真实库存）与`nightmare_service_check`；ProfileSnapshot/SaveCoordinator升v3新增nightmare字段，PlayerProfile快照/恢复接入，旧档默认兼容。专项service、profile_snapshot、player_profile、player_profile_restore、profile_bootstrap、nightmare_run_framework、architecture均PASS；关键清单增service测试（171项，本轮未重跑完整全量）。仍未接入口UI/真实战斗/现实奖励结算。

- **噩梦局经真实Profile落盘往返可恢复**：扩展nightmare_service_check，经SaveCoordinator.save/load真实user://文件到PlayerProfile.restore，恢复m2A进行中score1与免费用标记；13项PASS，临时文件清理。确认第71轮持久化不是仅字典往返；启动加载路径本来由ProfileBootstrap调用PlayerProfile.restore。仍未接UI/战斗。

- **噩梦棒棒糖接入既有真实库存API**：NightmareService.enter_with_inventory(map_id)仅在免费名额用完后显式调ItemInventory.use_item("rmbbt",1)，成功才开局、不足返回null；不绕过库存。为不消耗用户正式库存，测试未实际走消耗，仅服务回归/架构PASS（可注入回调仍由13项测试覆盖）。入口UI/战斗适配仍待做。

- **大本营新增噩梦模式菜单入口（只读状态层）**：≡菜单新增“噩梦模式”，打开NightmareStatusOverlay读取真实NightmareService当前局，显示m2A/美梦点/噩梦币/波数/免费资格，未开或已结束有对应提示，明确标注战斗入口尚在接入；不提前扣票、不假开战，关闭不丢局。新增nightmare_status_ui_check真实场景7项PASS并加入清单（共172项）；本轮未重跑完整全量。

- **噩梦结束局只结算未开噩梦箱**：NightmareService.pending_finished_boxes()仅对已结束局从properties.card取baoxiang_*产出RewardBundle，不带出魔铲/宝石/机关/已开箱；只生成包不清局，调用方入账成功后才clear_active。服务测试新增A×2+B×1仅两项入包、其他不入包且局仍保留断言；service/status_ui/architecture PASS。实际RewardApplier写现实库存与UI确认尚未接。

- **噩梦结束确认接入真实奖励：未开箱从UI带回现实背包**：NightmareService.claim_finished_boxes用RewardApplier.apply到LegacyRewardTarget只发pending box bundle，成功后clear_active。NightmareStatusOverlay对结束且有未开箱局显示“结算并带回未开启噩梦宝箱”，点击flush并提示物品×数量。nightmare_status_ui_check真实大本营点击：baoxiang_A+2/B+1入现实库存、mc/宝石不入、成功入账才清局禁用按钮；测试恢复flush原库存。service/status_ui PASS。仍未接实际战斗产出。

- **噩梦面板可开始本地局，并妥善清理无箱结束局**：无当前局显示“开始本地噩梦（m2A）”→NightmareService.enter_with_inventory（首周期免费不扣票，创建后flush），更新10点/4000币/免费已用并标注战斗未接；无未开箱的结束局显示“确认结束本局（无宝箱）”→acknowledge_empty_finish仅ended且box bundle空才清局，有箱仍只给宝箱结算。扩展nightmare_status_ui_check真实UI开始/确认结束均通过，测试恢复service+inventory并flush。service/architecture亦PASS。

- **付费噩梦入口真实库存行为测试通过**：nightmare_service_check暂存原背包并临时+1 rmbbt，free=false且无active经enter_with_inventory真实扣1并创建m2A局；置0时扣票失败返回null且不建白嫖局。测试末尾restore_items(original)+flush，不消耗用户真实库存。service PASS。入口开始与真实库存扣票现均有回归。

- **含噩梦UI/服务/模型的完整172项回归通过**：从头跑完172通过/0失败/共172，日志ERROR行0；确认dream_gold_formula_check、nightmare_run_framework_check、nightmare_service_check、nightmare_status_ui_check及全部既有功能通过。

- **开始真实战斗→噩梦适配：新增只读回合采集器**：`NightmareBattleRecorder`旁听真实BattleRuntime wave_started/enemy_leaked，记录漏怪wolf_id及enemy.is_boss标记；capture_exp_offers只读塔container中未满级offer>0塔为x_y→offer，不清offer不改战斗；snapshot附空spend由陷阱层以后补。新nightmare_battle_recorder_check在真实噩梦战斗夹具PASS、architecture PASS，加入清单共173项（本轮未全量）。仍只采集未接服务/未映射塔位到存档/下一池发奖。

- **真实战斗采集结果已能组装并驱动NightmareService结算**：NightmareRun.allocate_offer_exp按floor份额+顺次余数；Recorder.settlement_arguments只读组织漏怪/Boss flags、exp_tower、next池/gift；Service.finish_from_recorder真实夹具验证普通漏1→业务failed/dp10→9/score+1/金币入账/next池55/gift待得未提前。recorder/run framework/service/architecture PASS。仍缺真实塔位到存档映射(夹具exp_applied0)、陷阱spend采集、入口启动/状态回写；未冒称可玩。

- **真实塔→噩梦局镜像打通份额入账**：Recorder.capture_towers以%x_y键读TowerData.tower_id/current_level/exp；Service.sync_towers_from_recorder镜像或更新本地局塔。真实战斗夹具验证offer7→漏普通1→finish_from_recorder：exp_applied7、镜像塔exp原值+7、真实tower.exp仍0（只读不改runtime），dp10→9/score+1/金币/gift预告规则同时成立。recorder/service/architecture PASS。仍缺回写真实塔/战斗启用及关闭、spend陷阱等。

- **噩梦结算结果可显式回写真实Tower等级经验**：Recorder.write_towers_back/Service.write_towers_back_from_recorder按同x_y且同bid写lev/exp。夹具：镜像塔exp原值→服务结算+7→显式回写后真实tower.exp原值+7且等级一致；否则真实塔保持未改。recorder PASS。明确尚未自动启用/须避免旧distribute_tower_exp重复分配，offer清零与整场生命周期未接。

- **回写真实塔后消费已结算offer防重复经验**：write_towers_back匹配并回写成功后清该塔offer；夹具验证写回前7、结算+回写后真实exp+7且offer0。手动新流程不残留，旧distribute仍有；完整启用需统一所有权防旧自动流程重复分配。recorder PASS，未重跑全量。

- **噩梦整回合结算新编排入口打通回写闭环**：Service.settle_and_writeback_from_recorder一次完成finish_from_recorder→成功回写真实塔等级/经验/清offer→同步state。真实战斗夹具：塔exp0/offer7、新m2A局镜像→业务failed、服务exp入账7、真实塔exp7/offer0、下一池66、gift/spend透传成立。recorder PASS。仍手工显式入口，尚未挂自动波次事件或停用旧distribute；未重跑全量。

- **噩梦真实采集→镜像→服务→回写全桥完整173项回归通过**：从头跑完173通过/0失败/共173，日志ERROR行0；包含dream_gold_formula_check、nightmare_run_framework_check、kill_offer_attribution_check、nightmare_service_check、nightmare_status_ui_check、nightmare_battle_recorder_check及全部既有测试。

- **噩梦受管战斗会话第一版落地**：新增NightmareBattleSession.attach(runtime)仅活动run有效时持有同一run+已绑定recorder并镜像已有塔；settle_round仅在同run仍活动时委派服务结算回写清offer；detach失效拒绝。真实战斗夹具覆盖无局拒绝/同对象/扣点经验回写/失效，recorder PASS。仍显式调用，未自动挂BattleWaves/启动UI，旧distribute未切换。

- **为离线自动测试提供透明m2A经验池/gift重放表**：新增`NightmareOfflineSchedule`+`data/dream_offline_m2a_exp_pools.json`，从最终103回包记录各killed_sum后exp及非空下一波gift，score0经验池取实测1018；gift是样本序列确定性重放不是概率模型，缺分插值/缺gift空，其他地图返回0不混用。新nightmare_offline_schedule_check PASS并加入清单174项。仍仅显式离线工具，未冒称原服务公式，未自动切入战斗/默认生效。

- **离线重放调度器接成会话显式测试模式**：NightmareBattleSession.offline_test_mode默认false；仅已attach活动m2A新局enable_offline_test_mode才成功并写初始池1018；settle_offline_test_round用本轮run.exp_pool与重放表下一池/gift调真实settle_round，仍显式调用/传spend。未attach启用与结算均拒绝，schedule/architecture PASS。仍未自动挂真实波次。

- **离线重放模式跑通真实战斗夹具整轮端到端**：活动m2A新局attach真实runtime并显式启用离线模式（初始池1018），真实塔exp0/offer7、记录漏普通1，settle_offline_test_round传spend5_1:2；验证failed、唯一塔获整池1018、镜像与真实塔exp1018/offer0、score1、下一池1048、dp10→9。recorder PASS。仍显式手动调用，未自动挂Wave/UI。

- **受管离线噩梦真实波次清空钩子首次跑通**：Session静态唯一受管实例/active_for/detach；battle_scene_root在已有活动Service局+nightmare时自动attach并enable离线；BattleWaves.on_wave_cleared检测后只调settle_offline_test_round，成功跳过旧distribute/主线金银经验通关。真实runtime夹具直接rt.waves.on_wave_cleared()→塔exp1018/offer0、run score1/dp9/next1048，仅一次新结算；architecture/recorder/exp PASS。尚未把大本营Start按钮切真实场景，自动多轮/真实spend仍待。

- **大本营开始按钮已接真实战斗启动路径**：创建本地局成功后LevelLibrary.find("spawn_m2A")→GameSession.start_nightmare→Router.goto(TowerDefenseGame.tscn)，根场景自动attach并启用离线重放；提示明确离线近似非原服。UI测试用launch=false测试分支验证创建路径不跳场景；status_ui/architecture PASS。真实按钮整场启动→波次循环→结束返回尚未端到端验证，下一步需实际运行与修整。

- **真实TowerDefenseGame场景自动托管与新塔补镜像跑通**：activity service局+start_nightmare(spawn_m2A)→真实场景_ready自动attach并离线池1018；开局后建塔→rt.waves.on_wave_cleared自动走唯一钩子（结算前sync新塔）→真实exp1018/offer0、run dp9/score1/next1048、镜像exp1018；5项PASS。独立退出有2 resources still in use告警，不改写为全量零ERROR；Router按钮整链仍待真实验证。

- **自动托管真实场景钩子合入后完整175项全量通过**：从头运行175通过/0失败/共175，日志ERROR行0；新增nightmare_managed_scene_check与recorder/status_service/run框架/金币/归因全部通过。上一轮独立专项的exit resource告警在本次全量汇总未出现，不再复现或计ERROR；仍继续关注专项退出清理。真实Router按钮跳转整链与多波连续自动尚未验证，不冒称完整可玩。

- **真实受管TowerDefenseGame场景跑通连续三波与dp耗尽失败**：自动attach/离线池1018→真实建塔wave1普通漏1获1018、offer0、dp9/score1/next1048；同一塔wave2成功再+1048=2066、next1078、dp9、只一次新结算；设dp1后wave3漏1→dp0、塔再+1078并清offer、runtime last_outcome.victory=false真实失败结束而非主线胜利。7项PASS/exit0/此轮无资源告警。仍夹具直调on_wave_cleared非玩家实际三波，spend/自动节奏/UI全链待验。

- **真实大本营开始→Router切换→受管场景端到端通过**：新增常驻root观察者nightmare_router_e2e_check，实际点StartLocalNightmareButton触发Router淡出/change_scene_to_file(TowerDefenseGame.tscn)/淡入完成，current_scene自动attach同一本地局并离线，m2A/spawn_m2A/初始池1018。3项PASS exit0，测试恢复Service并flush Profile。菜单入口由status_ui_check另证。仍未打真实怪物多波/结束返回UI。

- **Router端到端回归修复测试污染**：首次并入全量时nightmare_router_e2e_check因大本营_ready恢复旧Profile使Start按钮没出现，同时进入spawn_m2A留下待续战存档导致world_map_marker_check误判该图未锁。修复：camp就绪后重置服务、顶部输出PASS、清理本测试产生的spawn_m2A BattleSave。router单独3项PASS exit0且world_map_marker 81项PASS；正重跑全量确认，未把首次失败隐去。修复后完整176项从头重跑：**176通过/0失败/共176，ERROR行0，runner exit0**。

- **从最终103回包提取噩梦真实下一波序列，供替换主线波次生成**：新增`data/dream_offline_m2a_observed_waves.json`，after_score→next_wolfs_type/key/data/gift共102个观测（score6..109缺断连90/100，score0..5开局前未知；例score9下一波boss20 10只，score10→wolf1 9只，score109→Boss key10 12只）。离线参考数据不是服务端生成公式，尚未接入运行波次生成。

- **新增噩梦波次资料源NightmareWaveCatalog**：读取最终抓包观测after_score→下一波type/key/data，真实例score8→wolf9十只、score9→boss10十二只、score109→boss10循环十二只；缺采score90/开局前分数明确回退wiki默认近似并标source，未知地图空。新nightmare_wave_catalog_check PASS并加清单共177项；architecture PASS，仅数据源尚未接到BattleWaves生成。

- **真实观测波次可构建固定有序WaveEntry**：WaveEntry新增scripted_enemy_ids，BattleWaves.compose_wave在该列表非空时按服务端观测顺序逐个EnemyData映射，不再主线权重抽取；NightmareWaveCatalog.build_wave_entry把score9→Boss10的12只真实列表构建为Boss WaveEntry(count12/order完整/唯一类型与等权备用池)；缺采score90回退wiki仍可构建。interval=3秒为显式离线近似，未逐帧核对实抓时机。catalog/architecture PASS；尚未拿这些Entry替换实际on_wave_requested开波。

- **受管噩梦开波入口切到真实观测固定序列**：BattleRuntime.start_normal_wave与BattleWaves.on_wave_requested在受管offline_test_mode下优先NightmareWaveCatalog.build_wave_entry(m2A,run.score)提交固定有序WaveEntry，不再用主线normal_wave_entry/权重池；旧普通流程未动。architecture、wave_logic_check、managed_scene_check均PASS；尚未新增真实start_normal_wave后的逐个生成断言，仍须实际验证敌人顺序/数量/难度倍率与Boss行为。

- **修正scripted普通波被主线WaveProgram绕过**：检查start_wave发现普通scripted WaveEntry仍会先走_try_start_program_wave导致固定序列无效；现在scripted_mode跳过主线program与tier!=BOSS拒绝，直接走compose_wave固定列表。Boss原本不走program也正常。architecture/wave_logic/managed_scene回归PASS；真实start_normal_wave后逐个生成断言仍待写。

- **真实start_normal_wave固定序列行为断言PASS**：managed_scene_check在自动attach后真实rt.start_normal_wave()（score0 wiki回退固定普通序列）→检查rt.waves._wave_composition所有EnemyData.wolf_id与实际构造的scripted_enemy_ids顺序/数量逐项相等、tier NORMAL，不为主线WaveProgram随机；stop_wave后继续建塔/三波结算全部8项PASS exit0。此前仅构造对象断言，现有真实开波实际组成验证；尚未逐只等待生成并实战击退。

- **真实受管开波首个Enemy节点出生验证**：managed_scene_check在start_normal_wave首拍后读真实enemy_container，有1只Enemy节点（9只序列第一只），其data.wolf_id顺序等于固定抓包序列前缀；再stop重新托管三波回归。现在9项PASS/exit0：从波次组成锁定到真实节点首只出生均符合。尚未等待完整9只生成/实战击杀/自动清波及精确血量时序。

- **固定抓包序列9只真实Enemy全部出生并按序验证**：managed_scene_check在rt.start_normal_wave首拍后按真实_spawn_beat推进（清wave_wait步），rt.enemy_container实际9个Enemy节点wolf_id序列与抓包固定序列完全一致；后续三波自动托管回归全过。当前10项PASS/exit0。仍为手动推进真实刷怪节拍+手动漏怪回调，不等于玩家真实攻击击杀/自然清波或已核对血量倍率。

- **噩梦spend开始读取真实陷阱本回合使用次数**：Recorder.capture_spend遍历runtime.trap_container的Trap.uses_used_wave>0按%x_y→次数；settlement_arguments/会话offline在未显式提供spend时用该真实采集，否则传参优先。managed_scene/architecture PASS仅代码编译与回归；尚未搭建真实触发陷阱用例验证spend与抓包一致，不冒称已实测。

- **真实Trap计数→spend坐标键采集断言PASS**：recorder_check在真实rt.trap_container添加Trap节点设cell2,3/uses_used_wave13→capture_spend()严格{"2_3":13}；设0→空表不写。原生陷阱触发计数累加本身由既有trap_behavior_check覆盖，本轮未新增实际敌人踩陷阱端到端。

- **固定抓包波次/真实生成/spend采集等改动后完整全量通过**：run_key_tests从头跑完，结果见本轮报告（脚本抓包波、真实9只生成、三波自动结算、Router端到端、spend采集均含）。

- **首次真实自然清波端到端通过**：新nightmare_natural_clear_check真实场景自动attach建塔、start_normal_wave生成9只固定序列Enemy、验证wave_remaining=9；逐只由真实Tower来源伤害击杀，等待真实死亡生命周期，不直接调on_wave_cleared。自然remaining归零触发唯一受管结算：run score1、dp10（全清不漏应保持10）、next1048，真实tower.exp1018/offer0正确，无双结算。6项PASS exit0（本轮最终无资源告警）。仍属单波普通实际死亡，不含Boss实战、真实塔全自动攻击过程、梦境数值倍率；已加入清单178，未重跑全量。

- **自然清波与全桥完整178项回归通过**：run_key_tests从头跑完178通过/0失败/共178，ERROR行0，runner exit0；包含真实tower伤害击杀9只真实Enemy→自然死亡计数→唯一服务结算、真实开波固定序列、三波夹具、Router、spend采集等全部。

- **纠正真实噩梦塔升级经验显示17而非85**：排查用户实测17来自TowerEconomy.exp_requirement provisional round(get_upgrade_cost()/10)，此前只有NightmareRun镜像升级用已验证fresh系数，实际战斗UI没使用。新增Catalog.dream_upgrade_exp_requirement(bid,current_level zero-based)用fresh build_val target=current+2；TowerEconomy.exp_requirement在 nightmare且塔id存在dm_building.tower时返回原版值（bodongta Lv1→2=85等），未知id arrow仍fallback旧估算。nightmare_exp_check用arrow所以仍显示旧3/PASS，真实bodongta UI行为尚需专项覆盖；尚未修复真实升级噩梦币扣除（battle_build仍只扣exp）。

### 稳定性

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
