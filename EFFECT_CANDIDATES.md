# COUNTRY 作用域 Effect 全量清单（HOI4 1.20.*）

来源：游戏自带 `documentation/effects_documentation.md` 的 `Effects for scope COUNTRY` 目录，共 323 个，全量收录，不再分档。
核对日期：2026-12-26。作用与备注按文档正文转述；文档没写的上限和溢出行为不写进表里。
最后一列按模组 `common/` 与 `tools/lines/` 里的实际调用统计，只表示代码里用到，不代表已经做成生产线。

| effect | 作用 | 参数 / 备注 | 模组已用 |
| --- | --- | --- | --- |
| `activate_advisor` | 把角色放进对应的顾问槽位 | 参数为角色 token，示例 `activate_advisor = <角色 token>` |  |
| `activate_decision` | 直接激活指定决议 | 忽略常规触发条件，对当前作用域国家生效 | ✓ |
| `activate_mission` | 直接激活任务 | 忽略常规触发条件，已激活的任务不能重复激活 |  |
| `activate_mission_tooltip` | 只显示“将激活任务”的提示和名称 | 不会真的激活，激活逻辑要自己处理 |  |
| `activate_shine_on_focus` | 给指定国策加高亮效果 | 已完成的国策不能加，提示只在 debug 下显示 |  |
| `activate_targeted_decision` | 激活有目标决议或任务 | 忽略触发、冷却和 fire_only_once，界面里已激活的不能激活；参数 target、decision |  |
| `add_ace` | 增加一名空军王牌 | 文档仅此一句 |  |
| `add_advisor_role` | 给角色添加顾问职位 | 可带 `activate = yes` 直接聘用；参数 character、advisor{slot,cost,idea_token,traits,allowed} |  |
| `add_ai_strategy` | 给国家 AI 添加策略条目 | 文档仅此一句 |  |
| `add_autonomy_ratio` | 按比例增加自治度自由分数 | 参数 value（示例 0.005）、localization |  |
| `add_autonomy_score` | 按点数增加自治度自由分数 | 参数 value（示例 50）、localization | ✓ |
| `add_breakthrough_points` | 给某个或全部专精加突破点 | 参数 specialization（专精 id 或 all）、value，可为负 |  |
| `add_breakthrough_progress` | 给某个或全部专精加突破进度 | 参数 specialization、value（数值或脚本常量，示例 3 / -1） | ✓ |
| `add_cic` | 给国家的 CIC 银行加资金 | 负值可扣，余额低于 0 时置 0；示例 `add_cic = 200` |  |
| `add_civil_war_target` | 把某国加入内战目标 | 双方都会加入，参数为 TAG |  |
| `add_collaboration` | 对目标国增加合作进度 | 参数 target、value（示例 0.3） |  |
| `add_command_power` | 加指挥点 | 文档仅此一句 | ✓ |
| `add_contested_owner` | 给州添加争议所有者 | 国家或州作用域均可，参数给对方；本地化环境有 Country 和 State |  |
| `add_corps_commander_role` | 给角色添加军长职位 | 参数 character、traits、skill、attack_skill、defense_skill、planning_skill、logistics_skill |  |
| `add_country_leader_role` | 给角色添加国家领导人职位 | 参数 character、promote_leader、country_leader{ideology,expire,traits} |  |
| `add_country_leader_trait` | 给角色或国家领导人加领导人特质 | 参数 ideology、trait；角色有多个领导人职位时要给 ideology |  |
| `add_daily_mastery` | 一段时间内每天加学说精通 | 参数 amount、days，可选过滤 folder、grand_doctrine、sub_doctrine、track；不过滤则对全部已激活 track |  |
| `add_days_mission_timeout` | 增减任务的 mission_timeout | 参数 mission、days（示例 30） |  |
| `add_days_remove` | 增减决议的 days_remove | 参数 decision、days（示例 30） |  |
| `add_decryption` | 对目标国加破译进度 | 参数 target，然后二选一：amount 固定值，或 ratio 目标密码防御的比例 |  |
| `add_design_template_bonus` | 给指定装备类型加有限次数的免费设计折扣 | 参数 uses、cost_factor、equipment、name；数值可用脚本常量，可列多种装备 |  |
| `add_doctrine_cost_reduction` | 加有限次数的学说成本折扣 | 文档仅此一句，未列参数 |  |
| `add_dynamic_modifier` | 给所在作用域挂动态修正 | 参数 modifier，可选 days（临时）、scope（限定生效对象）；已存在则刷新冷却 | ✓ |
| `add_equipment_bonus` | 给国家加装备属性加成 | 参数 bonus={类型={属性=值}}，可选 project、instant=yes；描述用 loc key 或特殊项目名 |  |
| `add_equipment_production` | 新建一条装备生产线 | 参数 equipment{type,creator,version_name}、name、requested_factories、progress、efficiency、amount、industrial_manufacturer |  |
| `add_equipment_subsidy` | 给国家加装备补贴 | 参数 cic、equipment_type、seller_tags 或 seller_trigger（二选一） |  |
| `add_equipment_to_stockpile` | 增减国家装备库存 | 参数 type、amount（可变量，负数为移除）、producer 可选 | ✓ |
| `add_faction_goal` | 给本国阵营加目标 | 参数为 faction_goal_id |  |
| `add_faction_goal_slot` | 给阵营某类目标加额外槽位 | 参数 category（short_term、medium_term、long_term）、value |  |
| `add_faction_influence_ratio` | 按阵营总影响力比例加本国影响力 | 参数为比例，示例 0.1 |  |
| `add_faction_influence_score` | 给阵营里的本国加影响力点数 | 示例 100 |  |
| `add_faction_initiative` | 给本国阵营加倡议点 | 参数为数值 |  |
| `add_faction_power_projection` | 给阵营加力量投射 | 示例 100 |  |
| `add_field_marshal_role` | 给角色添加元帅职位 | 参数 character、traits、skill、attack_skill、defense_skill、planning_skill、logistics_skill |  |
| `add_fuel` | 加燃料 | 文档仅此一句 |  |
| `add_ideas` | 加国家精神 | 文档仅此一句 |  |
| `add_intel` | 对目标国加各类情报 | 参数 target，civilian_intel、army_intel、navy_intel、airforce_intel，值为 0 的可省略 |  |
| `add_legitimacy` | 加合法性 | 数值必须在 0-100 |  |
| `add_manpower` | 加人力 | 国家作用域加国家人力，州作用域加当地人力 | ✓ |
| `add_mastery` | 加学说精通 | 参数 amount，可选过滤 folder、grand_doctrine、sub_doctrine、track；不过滤则对全部已激活 track | ✓ |
| `add_mastery_bonus` | 一段时间内加学说精通获取加成 | 参数 bonus（0.1 = +10%）、days，可选过滤 folder、grand_doctrine、sub_doctrine、track |  |
| `add_mines` | 给战略区布雷 | 参数 region、amount（示例 100） |  |
| `add_mio_policy_cooldown` | 改 MIO 政策的基础冷却天数 | 参数 policy、value；改的是基础值，modifier 仍生效；可负，最终冷却最低 0 |  |
| `add_mio_policy_cost` | 改 MIO 政策的基础政治点成本 | 参数 policy、value；改的是基础值，modifier 仍生效；可负，最终成本最低 0 |  |
| `add_named_threat` | 加国家威胁度 | 文档只写 Adds country threat |  |
| `add_naval_commander_role` | 给角色添加海军司令职位 | 参数 character、traits、skill、attack_skill、defense_skill、maneuvering_skill、coordination_skill |  |
| `add_nuclear_bombs` | 加核弹 | 文档仅此一句 | ✓ |
| `add_offsite_building` | 给国家加场外建筑 | 文档仅此一句 | ✓ |
| `add_operation_token` | 对某国加行动 token | 参数 tag、token |  |
| `add_opinion_modifier` | 给目标加好感修正 | 文档仅此一句 |  |
| `add_political_power` | 加政治点 | 文档仅此一句 | ✓ |
| `add_popularity` | 加某意识形态支持率 | 参数 ideology、popularity（示例 0.05） | ✓ |
| `add_relation_modifier` | 在两国间加静态关系修正 | 参数 target、modifier |  |
| `add_relation_rule_override` | 给国家对他国的关系加规则覆盖 | 参数 target 或 trigger、usage_desc、规则如 can_not_declare_war = yes；多条正向规则按 AND、负向规则按 OR 合并；文档列出的规则有 can_send_volunteer、can_access_market |  |
| `add_research_slot` | 加科研槽，负值减槽 | 文档仅此一句 | ✓ |
| `add_resource` | 给州加或减资源产出 | 参数 type、amount、state（也可从作用域读）、days 可临时、show_state_in_tooltip | ✓ |
| `add_scaled_political_power` | 按与另一国的 IC 差缩放加政治点 | 文档仅此一句 |  |
| `add_scientist_role` | 给角色添加科学家职位 | 参数 character（或角色作用域）、scientist{desc,traits,skills}；通过 effect 创建的科学家不能带 visible trigger |  |
| `add_stability` | 加稳定度 | 示例 `add_stability = 5` | ✓ |
| `add_state_claim` | 给州加宣称 | 文档仅此一句 |  |
| `add_state_core` | 给州加核心 | 文档仅此一句 |  |
| `add_tech_bonus` | 加有限次数的科技加成 | 文档仅此一句 |  |
| `add_threat` | 加国家威胁度 | 文档仅此一句 | ✓ |
| `add_timed_idea` | 加限时国家精神 | 参数 idea、days、months、years（至少一个）；接受正整数或变量 |  |
| `add_to_faction` | 把指定国家加入阵营 | 文档仅此一句 |  |
| `add_to_tech_sharing_group` | 把国家加入指定科技共享组 | 参数为组名，如 commonwealth_research |  |
| `add_to_war` | 让国家加入指定战争 | 参数 targeted_alliance、enemy、hostility_reason、single_target_only |  |
| `add_trait` | 给角色加特质 | 参数 character、trait、slot（顾问）、ideology（领导人） |  |
| `add_unit_bonus` | 给国家加永久下属单位或单位类别加成 | 参数为 category_xxx 或具体单位，内部写属性加成，可选 name 本地化键 |  |
| `add_units_to_division_template` | 给师模板加单位 | 参数 template_name（师作用域可省）、regiments、support、regimental_support |  |
| `add_war_support` | 加战争支持度 | 示例 `add_war_support = 5` | ✓ |
| `ai_message` | AI 消息 | 文档正文只有 ai message... ?，含义与参数不明 |  |
| `air_experience` | 加空军经验 | 文档仅此一句 | ✓ |
| `annex_country` | 吞并国家 | 文档正文为空，无说明 |  |
| `army_experience` | 加陆军经验 | 文档仅此一句 | ✓ |
| `become_exiled_in` | 成为目标国的流亡政府 | 参数 target、legitimacy（0-100，可选） |  |
| `break_embargo` | 解除 ROOT 对指定 TAG 的禁运 | 只在禁运发起国作用域有效 |  |
| `capture_operative` | 俘获特工 | 参数为特工（单位领导人）或 {operative, ignore_death_chance}；从特工作用域写 {captured_by = TAG} |  |
| `career_profile_step_missiolini` | 职业档案的墨索里尼任务推进一步 | 文档仅此一句，名字里的 missiolini 是文档原样拼写 |  |
| `character_list_tooltip` | 在提示里列出满足条件的角色 | 可用 random_select_amount 限制随机数量 |  |
| `clear_division_template_cap` | 清除师模板的师数上限 | 参数 division_template |  |
| `clear_rule` | 清除 set_rule 加的规则 | 参数为规则名 = yes |  |
| `clr_country_flag` | 清除国家 flag | 文档仅此一句 | ✓ |
| `complete_national_focus` | 直接完成国策 | 文档仅此一句 |  |
| `complete_special_project` | 直接完成特殊项目 | 参数 sp:token、var 或关键字；忽略项目树前置；不经过设施，设施状态和科学家效果不生效 | ✓ |
| `country_event` | 触发国家事件 | 参数 id，可选 hours、days、months、random_hours、random_days、random、tooltip |  |
| `country_lock_all_division_template` | 在国家层面锁定全部师模板 | 参数 yes 或 {is_locked, desc}；解锁要用同样方式 |  |
| `create_colonial_division_template` | 给宗主国或所有者创建殖民地师模板 | 参数 subject（属国 TAG）、division_template |  |
| `create_corps_commander` | 为国家创建军长 | 文档仅此一句 |  |
| `create_country_leader` | 创建领导人并加入对应政党 | 参数 name、desc、picture、expire、ideology、traits 等；同 token 或同名角色已存在时只补领导人职位 |  |
| `create_equipment_variant` | 创建装备变体 | 参数 name、name_group、type（必须是 type 不是 archetype）、allow_without_tech、parent_version 等 |  |
| `create_faction` | 创建阵营 | 已弃用，建议改用 create_faction_from_template；参数为阵营名 loc key |  |
| `create_faction_from_template` | 按模板创建阵营 | 参数 template，可选 name、icon、color |  |
| `create_field_marshal` | 为国家创建元帅 | 文档仅此一句 |  |
| `create_import` | 在两国间建立贸易 | 文档仅此一句 |  |
| `create_intelligence_agency` | 建立情报局 | 已有时不重复建；可写 yes 或 {name, icon} |  |
| `create_navy_leader` | 为国家创建海军司令 | 文档仅此一句 |  |
| `create_operative_leader` | 为国家创建特工 | 参数 bypass_recruitment、available_to_spy_master、portrait_tag_override、gfx 等 |  |
| `create_production_license` | 创建装备生产许可 | 参数 target、cost_factor、new_prioritised、equipment{type,version,version_name}；匹配不到变体则不创建 |  |
| `create_ship` | 用他国装备造舰并编入预备舰队 | 参数 type、equipment_variant、creator（可选）、name（可选）、amount |  |
| `create_wargoal` | 给国家创建战争目标 | 文档仅此一句 |  |
| `damage_building` | 损坏目标州或省份的建筑 | 参数 type 或 tags、damage、repair_speed_modifier |  |
| `deactivate_advisor` | 把顾问从当前职位解职 | 参数为角色 token |  |
| `deactivate_shine_on_focus` | 取消指定国策的高亮 | 当前正在进行的国策不能取消，提示只在 debug 下显示 |  |
| `declare_war_on` | 对指定国家宣战 | 文档仅此一句 |  |
| `delete_unit` | 删除国家部队 | 参数 division_template、id、state 过滤，disband=yes 时返还装备和人力；不生成提示 |  |
| `delete_unit_template_and_units` | 删除师模板及其部队 | 参数 division_template、disband（默认 no，yes 返还装备和人力） |  |
| `delete_units` | 删除使用指定模板的部队 | 参数 division_template、disband（默认 no，yes 返还装备） |  |
| `destroy_ships` | 销毁指定国家的舰船 | 参数 type、count（数字或 all） |  |
| `diplomatic_relation` | 设置两国间外交关系 | 参数 country、relation、active（yes 添加，no 取消） |  |
| `dismantle_faction` | 解散当前国家领导的阵营 | 文档仅此一句 |  |
| `division_template` | 给国家加师模板 | 文档仅此一句 |  |
| `drop_cosmetic_tag` | 去掉国家外观 tag | 文档仅此一句 |  |
| `end_exile` | 结束当前作用域国家的流亡 | 文档仅此一句 |  |
| `end_puppet` | 让指定国家不再是本国的傀儡 | 文档仅此一句 |  |
| `every_allied_country` | 对每个盟友国家执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes；不含本国 |  |
| `every_army_leader` | 对本国每个陆军将领执行子效果 | 可用 limit、random_select_amount、include_invisible、tooltip |  |
| `every_character` | 对本国每个角色执行子效果 | 可用 limit、random_select_amount、include_invisible、tooltip |  |
| `every_controlled_state` | 对本国控制的每个州执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_core_state` | 对本国每个核心州执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_country_division` | 对本国每个师执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_country_with_original_tag` | 对拥有指定 original tag 的每个国家执行子效果 | 参数 original_tag_to_check，另有 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_enemy_country` | 对本国每个敌国执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_faction_member` | 对本国阵营的每个成员执行子效果 | 无阵营时只作用于自己；可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_military_industrial_organization` | 对本国每个 MIO 执行子效果 | 可用 limit、random_select_amount、include_invisible、tooltip | ✓ |
| `every_navy_leader` | 对本国每个海军司令执行子效果 | 可用 limit、random_select_amount、include_invisible、tooltip |  |
| `every_neighbor_country` | 对本国每个邻国执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_occupied_country` | 对本国占领的每个国家执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_operative` | 对每个特工执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_other_country` | 对除本国外的每个国家执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_owned_state` | 对本国拥有的每个州执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_subject_country` | 对本国每个属国执行子效果 | 可用 limit、random_select_amount、tooltip、display_individual_scopes |  |
| `every_unit_leader` | 对本国每个单位领导人执行子效果 | 可用 limit、random_select_amount、include_invisible、tooltip |  |
| `force_update_dynamic_modifier` | 立即刷新当前作用域的动态修正 | 不用等每日更新；`force_update_dynamic_modifier = yes` |  |
| `free_operative` | 释放特工 | 参数为特工或 {captured_by = TAG}；从特工作用域用 captured_by |  |
| `free_random_operative` | 释放被某国俘获的随机特工 | 参数 captured_by、all（默认 no，yes 释放全部） |  |
| `generate_character` | 生成角色（创建并招募） | 参数 token_base 必填，name 可选，其余同角色 DB（如 advisor） |  |
| `generate_scientist_character` | 生成带科学家职位的角色并招募 | 参数 portrait、portrait_tag_override、gender、skills、traits 均可选 |  |
| `get_highest_scored_country` | 把评分器里最高分国家存入 temp 变量 | 参数 scorer、var（默认 highest_scored_country） |  |
| `get_highest_scored_country_temp` | 把评分器里最高分国家存入普通变量 | 参数 scorer、var |  |
| `get_sorted_scored_countries` | 把评分器里所有国家按分数排序存入数组 | 参数 scorer、array（默认 sorted_country_list）、scores（默认 country_list_scores） |  |
| `get_sorted_scored_countries_temp` | 同上，存入 temp 数组 | 参数 scorer、array、scores |  |
| `get_supply_vehicles` | 把库存或需要的补给车辆数存入变量 | 参数 var、type（truck 或 train）、need（默认 no） |  |
| `get_supply_vehicles_temp` | 把库存或需要的补给车辆数存入 temp 变量 | 参数 var、type、need |  |
| `give_guarantee` | 保障指定国家独立 | 文档仅此一句 |  |
| `give_market_access` | 给指定国家市场准入 | 双方互相获得市场准入 |  |
| `give_military_access` | 给指定国家军事通行权 | 文档仅此一句 |  |
| `give_resource_rights` | 给某国州资源开采权 | 参数 receiver、state、resources（可选，不写则全部资源） |  |
| `global_every_army_leader` | 对全世界每个陆军将领执行子效果 | 可用 limit、random_select_amount 等；文档建议已知国家时用 every_army_leader |  |
| `goto_province` | 镜头跳到指定省份 | 文档仅此一句 |  |
| `hold_election` | 立即在目标国举行选举 | 文档仅此一句 |  |
| `inherit_technology` | 复制目标国的科技状态 | 文档仅此一句 |  |
| `kill_country_leader` | 杀死国家领导人并彻底移除 | 下一顺位接任政党和国家领导人 |  |
| `kill_ideology_leader` | 移除某意识形态的党派领袖 | 下一顺位接任党派领袖 |  |
| `kill_operative` | 杀死特工 | 参数为特工或 {operative}；从特工作用域用 {killed_by = TAG}；会临时锁定其槽位 |  |
| `launch_nuke` | 对州或省份发动核打击 | 参数 province 或 state、controller、use_nuke、nuke_type |  |
| `leave_faction` | 国家退出阵营 | 文档仅此一句 |  |
| `load_focus_tree` | 设置国家使用的国策树 | 参数 tree，可选 keep_completed、copy_completed_from |  |
| `load_oob` | 立即加载 OOB 文件 | 参数为文件名，如 ENG_1936 |  |
| `mark_focus_tree_layout_dirty` | 强制刷新国策树布局 | `= yes` |  |
| `mark_technology_tree_layout_dirty` | 强制刷新隐藏科技树布局 | `= yes` |  |
| `modify_building_resources` | 仅对该国修改某类建筑的资源产出 | 参数 building、resource、amount |  |
| `modify_country_flag` | 修改已存在的国家 flag 数值 | 参数 flag、value；flag 不存在时不生效 |  |
| `modify_tech_sharing_bonus` | 修改某科技共享组的加成 | 参数 id、bonus |  |
| `modify_timed_idea` | 增减限时国家精神的剩余天数 | 参数 idea、days、months、years（至少一个）；可为负或变量 |  |
| `navy_experience` | 加海军经验 | 文档仅此一句 | ✓ |
| `news_event` | 触发新闻事件 | 参数 id，可选 hours、days、months、random_hours、random_days 等 |  |
| `party_leader` | 对满足条件的随机党派领袖执行子效果 | limit 里要用 has_ideology 指定党派；可加 tooltip |  |
| `print_variables` | 把作用域变量和临时变量打印到文件 | 参数 file、text、append、print_global、var_list |  |
| `promote_character` | 把角色提拔为所属政党领袖 | 参数 character、ideology（角色有多个领导人职位时必填）；在角色作用域可直接写 yes 或意识形态 |  |
| `puppet` | 把指定国家变为傀儡 | 默认结束其现有战争；参数 target、end_wars、end_civil_wars |  |
| `random_allied_country` | 对一个随机盟国执行子效果 | 可用 limit、tooltip；不含本国 |  |
| `random_army_leader` | 对一个随机陆军将领执行子效果 | 可用 limit、include_invisible、tooltip |  |
| `random_character` | 对一个随机角色执行子效果 | 可用 limit、tooltip |  |
| `random_controlled_state` | 对一个随机控制州执行子效果 | 可用 limit、prioritize（优先州 ID 列表） |  |
| `random_core_state` | 对一个随机核心州执行子效果 | 可用 limit、prioritize |  |
| `random_country_division` | 对一个随机师执行子效果 | 可用 limit、tooltip |  |
| `random_enemy_country` | 对一个随机敌国执行子效果 | 可用 limit |  |
| `random_military_industrial_organization` | 对一个随机 MIO 执行子效果 | 可用 limit、include_invisible、tooltip |  |
| `random_navy_leader` | 对一个随机海军司令执行子效果 | 可用 limit、include_invisible、tooltip |  |
| `random_neighbor_country` | 对一个随机邻国执行子效果 | 可用 limit |  |
| `random_occupied_country` | 对一个随机被占领国执行子效果 | 可用 limit |  |
| `random_operative` | 对一个随机特工执行子效果 | 可用 limit |  |
| `random_owned_controlled_state` | 对一个随机本国拥有且控制的州执行子效果 | 可用 limit、prioritize |  |
| `random_owned_state` | 对一个随机本国拥有的州执行子效果 | 可用 limit、prioritize |  |
| `random_purchase_contract` | 对一个随机采购合同执行子效果 | 可用 limit、tooltip |  |
| `random_subject_country` | 对一个随机属国执行子效果 | 可用 limit |  |
| `random_unit_leader` | 对一个随机单位领导人执行子效果 | 可用 limit、include_invisible、tooltip |  |
| `recall_attache` | 从目标国召回武官 | 参数为目标国 TAG |  |
| `recall_volunteers_from` | 从目标国召回本国志愿军 | 参数为目标国 |  |
| `recruit_character` | 把角色招募到本国 | 必须在国家作用域，参数为角色 token |  |
| `reduce_focus_completion_cost` | 降低指定国策的完成成本 | 参数 focus（单个或列表）、cost（数值或脚本常量） |  |
| `release` | 用本国拥有的州释放指定国家为傀儡 | 文档仅此一句 |  |
| `release_autonomy` | 按指定自治等级释放国家 | 参数 target、autonomy_state、freedom_level、release_non_owned_controlled、force_change_controller_for_non_ally_controlled |  |
| `release_captured_generals_from` | 释放被本国俘虏的指定国将领 | 参数 target、province（可选，不写则全部）；也可直接写 TAG |  |
| `release_on_controlled` | 用本国拥有或控制的州释放指定国家为傀儡 | 文档仅此一句 |  |
| `release_puppet` | 用本国拥有的州释放指定国家为傀儡 | 文档仅此一句 |  |
| `release_puppet_on_controlled` | 用本国拥有或控制的州释放指定国家为傀儡 | 文档仅此一句 |  |
| `remove_advisor_role` | 移除角色的顾问职位 | 参数 character（可选）、slot |  |
| `remove_building` | 移除目标州或省份的建筑等级 | 参数 type 或 tags、level、state 或 province |  |
| `remove_civil_war_target` | 把某国移出内战目标 | 双方都会移除，参数为 TAG |  |
| `remove_contested_owner` | 移除州的争议所有者 | 国家或州作用域均可 |  |
| `remove_country_leader_role` | 移除角色的国家领导人职位 | 参数 character（可选）、ideology |  |
| `remove_country_leader_trait` | 移除角色或国家领导人的领导人特质 | 参数 ideology（多职位时需要）、trait |  |
| `remove_decision` | 移除当前激活的决议 | 不执行 remove_effect、不进冷却、忽略 fire_only_once |  |
| `remove_decision_on_cooldown` | 把决议从冷却中移除 | 参数为决议 id |  |
| `remove_dynamic_modifier` | 移除所在作用域的动态修正 | 参数 modifier，可选 scope（要与添加时一致） |  |
| `remove_faction_goal` | 从本国阵营移除目标 | 参数为 faction_goal_id |  |
| `remove_from_faction` | 把指定国家移出阵营 | 文档仅此一句 |  |
| `remove_from_tech_sharing_group` | 把国家移出指定科技共享组 | 参数为组名 |  |
| `remove_ideas` | 移除国家精神 | 文档仅此一句 |  |
| `remove_ideas_with_trait` | 移除带指定 trait 的全部国家精神 | 文档仅此一句 |  |
| `remove_mission` | 移除任务 | 不执行完成或超时效果，参数为任务 id |  |
| `remove_operation_token` | 移除对某国的行动 token | 参数 tag、token |  |
| `remove_opinion_modifier` | 移除对目标的好感修正 | 文档仅此一句 |  |
| `remove_power_balance` | 移除国家的权力平衡 | 参数 id |  |
| `remove_relation_modifier` | 移除两国间的静态关系修正 | 参数 target、modifier（文档示例写成了 add_relation_modifier） |  |
| `remove_relation_rule_override` | 移除对他国的关系规则覆盖 | 参数 target 或 trigger，加要移除的规则名 = yes |  |
| `remove_resource_rights` | 移除某国对某州的资源开采权 | 参数为州 ID |  |
| `remove_scientist_role` | 移除角色的科学家职位 | 角色作用域写 yes；国家作用域写 {character = ...}（接受变量和关键字） |  |
| `remove_state_claim` | 移除州的宣称 | 文档仅此一句 |  |
| `remove_state_core` | 移除州的核心 | 文档仅此一句 |  |
| `remove_targeted_decision` | 移除有目标决议或任务 | 参数 target、decision |  |
| `remove_trait` | 移除角色的特质 | 参数 character、trait、slot（顾问）、ideology（领导人） |  |
| `remove_unit_leader` | 移除单位领导人 | 参数为 ID |  |
| `remove_unit_leader_role` | 移除角色的单位领导人职位 | 参数 character 或角色作用域内写 yes（文档示例用的是旧名 remove_corps_commander_role） |  |
| `remove_wargoal` | 移除对目标国的战争目标 | 参数 type、target |  |
| `reserve_dynamic_country` | 保留或释放动态国家 | yes 保留避免被内战回收，no 取消保留；无州的动态国家创建后要保留 |  |
| `retire_character` | 解除角色与国家的所有职务 | 含顾问、单位领导人、国家领导人 |  |
| `retire_country_leader` | 让国家领导人退休并移除其党派领袖职位 | 下一顺位接任 |  |
| `retire_ideology_leader` | 移除某意识形态的党派领袖 | 下一顺位接任党派领袖 |  |
| `reverse_add_opinion_modifier` | 反向给目标加好感修正 | 文档描述与 add_opinion_modifier 相同 |  |
| `scoped_play_song` | 只在当前作用域的玩家端播放歌曲 | 文档仅此一句 |  |
| `scoped_sound_effect` | 只在当前作用域的玩家端播放音效 | 文档仅此一句 |  |
| `select_tech_tree_icon_origin` | 让科技树改用他国图标 | 文档仅此一句 |  |
| `send_embargo` | 对指定 TAG 发起禁运 | 文档仅此一句 |  |
| `send_equipment` | 向目标发送指定数量装备 | 文档仅此一句 |  |
| `send_equipment_fraction` | 向目标发送指定比例装备 | 参数 target、value（代码里夹在 0-1） |  |
| `set_air_oob` | 注册开局加载的空军 OOB | 参数为文件名；只在 history 文件里用；替换该国 key 为 air 的旧 OOB |  |
| `set_autonomy` | 把目标国设为指定自治等级 | 参数 target、autonomy_state、freedom_level、end_wars、end_civil_wars、keep_subjects |  |
| `set_can_be_fired_in_advisor_role` | 设置顾问能否被解雇 | 参数 character（或角色作用域）、slot（多职位时必填）、value（yes/no） |  |
| `set_capital` | 把首都迁到指定州 | 参数 state、remember_old_capital（默认 yes） |  |
| `set_character_name` | 设置角色名字 | 参数 character（角色作用域可省）、name（loc key 或直接名字） |  |
| `set_collaboration` | 设定对目标国的合作进度 | 参数 target、value（示例 0.3） |  |
| `set_cosmetic_tag` | 设置国家外观 tag | 文档仅此一句 |  |
| `set_country_flag` | 设置国家 flag | 文档仅此一句 | ✓ |
| `set_country_leader_description` | 修改国家领导人描述 | 参数 ideology（可省，默认当前统治者）、desc；不生成提示 |  |
| `set_country_leader_ideology` | 修改现任领导人的意识形态 | 文档仅此一句 |  |
| `set_country_leader_name` | 修改国家领导人名字 | 参数 ideology（可省）、name；不生成提示 |  |
| `set_country_leader_portrait` | 修改国家领导人头像 | 参数 ideology（可省）、portrait；不生成提示 |  |
| `set_division_force_allow_recruiting` | 强制允许师模板招募 | 参数 division_template、force_allow_recruiting（默认 yes） |  |
| `set_division_template_cap` | 设置师模板的师数上限 | 参数 division_template、division_cap（默认 1） |  |
| `set_division_template_lock` | 设置师模板锁定状态 | 参数 division_template、is_locked（默认 true） |  |
| `set_equipment_fraction` | 把所有装备按系数缩放 | 文档仅此一句 |  |
| `set_equipment_version_number` | 设置某装备类型当前版本号 | 参数 type、version；下一个变体版本为 N+1 |  |
| `set_faction_leader` | 把本国设为阵营领袖 | 文档仅此一句 |  |
| `set_faction_manifest` | 设置本国阵营的宣言 | 参数为 faction_goal_id，旧宣言会被移除 |  |
| `set_faction_member_upgrade_min` | 设置阵营成员升级组的最低要求 | 参数 upgrade |  |
| `set_faction_name` | 设置阵营名称 | 参数为新 loc key |  |
| `set_faction_rule` | 给本国阵营设置规则 | 参数 rule_id |  |
| `set_faction_spymaster` | 把本国设为阵营间谍头目 | 文档仅此一句 |  |
| `set_faction_upgrade` | 设置阵营成员升级 | 参数为 token |  |
| `set_fuel` | 设置国家燃料存量 | 文档仅此一句 |  |
| `set_fuel_ratio` | 设置国家当前燃料占容量的比例 | 文档仅此一句 |  |
| `set_grand_doctrine` | 解锁并指派指定大师学说 | 参数为学说 id，示例 mobile_warfare |  |
| `set_keyed_oob` | 注册开局加载的带 key 的 OOB | 参数 key、name；只在 history 文件里用 |  |
| `set_legitimacy` | 设置国家合法性 | 数值必须在 0-100 |  |
| `set_major` | 设置强制主要国家标记 | 参数 yes/no；工业够强且非属国仍可自然成为主要国家 |  |
| `set_mio_policy_cooldown` | 设置 MIO 政策基础冷却天数 | 参数 policy、value（不能为负）；modifier 仍生效 |  |
| `set_mio_policy_cost` | 设置 MIO 政策基础政治点成本 | 参数 policy、value（不能为负）；modifier 仍生效 |  |
| `set_nationality` | 把角色转到另一国 | 参数 target_country、character（或角色作用域）；特工会临时锁原国槽位 |  |
| `set_naval_oob` | 注册开局加载的海军 OOB | 参数为文件名；只在 history 文件里用；替换 key 为 naval 的旧 OOB |  |
| `set_occupation_law` | 设置占领法 | 按作用域层级设默认法、国家覆盖或州覆盖；default_law 清除覆盖或设回默认法 |  |
| `set_occupation_law_where_available` | 设置占领法，当前层级不可用则往下降级 | 默认法不可用试各国，再试各州；成功设置后清除更低层级的旧覆盖 |  |
| `set_oob` | 注册开局加载的无 key OOB | 参数为文件名；只在 history 文件里用 |  |
| `set_party_name` | 修改某意识形态的党派名称 | 文档仅此一句 |  |
| `set_party_rule` | 给国家政党加规则 | 参数 ideology（必填）、desc、规则如 can_not_declare_war = yes |  |
| `set_political_party` | 设置某政党支持率 | 参数 ideology、popularity（示例 50） |  |
| `set_political_power` | 设置国家政治点 | 文档仅此一句 |  |
| `set_politics` | 设置执政党等政治设置 | 参数 ruling_party、elections_allowed，可选 long_name、name |  |
| `set_popularities` | 设置所有意识形态支持率 | 参数为各意识形态数值；未写的归零；总和必须正好 100 |  |
| `set_portraits` | 设置角色头像 | 参数 character（可选）、army、civilian 等 {small, large} |  |
| `set_power_balance` | 设置或调整国家权力平衡 | 参数 id、left_side、right_side、set_default、set_value |  |
| `set_province_controller` | 设置省份控制者 | 文档仅此一句 |  |
| `set_relation_rule` | 已弃用 | 文档指向 add_relation_rule_override |  |
| `set_research_slots` | 设置科研槽数量 | 文档仅此一句 |  |
| `set_rule` | 给国家加规则 | 参数 desc、规则如 can_not_declare_war = yes；覆盖该国其他规则 |  |
| `set_stability` | 设置国家稳定度 | 示例 `set_stability = 80` |  |
| `set_state_controller` | 设置州控制者 | 文档仅此一句 |  |
| `set_state_owner` | 设置州所有者 | 文档仅此一句 |  |
| `set_sub_doctrine` | 解锁并指派指定子学说 | 默认分给第一个匹配 track；可指定 folder 和 track 索引（从 0 起，算该文件夹全部 track） |  |
| `set_technology` | 设置国家科技等级 | 参数 科技名 = 等级，popup = no 可关弹窗（默认 yes） | ✓ |
| `set_truce` | 设置与目标国的停战 | 参数 target、days |  |
| `set_war_support` | 设置国家战争支持度 | 示例 `set_war_support = 80` |  |
| `show_ideas_tooltip` | 显示国家精神效果提示 | 文档仅此一句 |  |
| `show_mio_tooltip` | 显示指定 MIO 名称及初始特质 | 参数为 MIO token 或变量 |  |
| `show_unit_leaders_tooltip` | 显示单位领导人名字 | 文档仅此一句 |  |
| `start_civil_war` | 让指定意识形态发动内战 | 参数 ideology、ruling_party、size、army_ratio、navy_ratio、air_ratio、states、states_filter、keep_all_characters、keep_unit_leaders 等 |  |
| `start_peace_conference` | 在交战国间开有限和平会议 | 参数 tag（主战败国）、score_factor（0-1，0 表示白和）、winner_scope、loser_scope 等；ROOT 为胜者 |  |
| `state_event` | 触发州事件 | 参数 id，可选 hours、days、months、random_hours、random_days 等 |  |
| `steal_random_tech_bonus` | 从领先于本国的国家偷一项随机科技加成 | 至少给 category 或 folder；参数 ahead_reduction、bonus、base_bonus、instant（直接解锁）、dynamic、uses 等 |  |
| `swap_ideas` | 交换两个国家精神 | 参数 remove_idea、add_idea，可选 add_days、days 改新精神持续时间 |  |
| `swap_ruler_traits` | 交换现任领导人的两个特质 | 参数 remove、add |  |
| `teleport_railway_guns_to_deploy_province` | 把目标国铁道炮传送到部署省份 | 文档仅此一句 |  |
| `transfer_navy` | 把整个海军转给目标国 | 参数 target、is_government_in_exile（可选）；不支持航母 |  |
| `transfer_ship` | 把单艘舰船转给目标国 | 参数 prefer_name、type、target、exclude_refitting（可选） |  |
| `transfer_state` | 设置州的所有者与控制者 | 文档仅此一句 |  |
| `transfer_units_fraction` | 按比例把陆海空军转给另一国 | 参数 target、size（0-1）、stockpile_ratio、army_ratio、navy_ratio、air_ratio、keep_unit_leaders 等；库存装备和将领也会转 |  |
| `turn_operative` | 策反特工 | 参数为特工或 {operative}，或从特工作用域写 {turned_by = TAG}；特工转给目标国，对原国显示死亡并锁槽，触发 on_operative_death；目标是原主国则无效并报错 |  |
| `uncomplete_national_focus` | 取消完成指定国策 | 参数 focus、uncomplete_children、refund_political_power；被取消的国策会执行 on_uncomplete |  |
| `unlock_decision_category_tooltip` | 显示决议分类将被解锁的提示 | 只显示本地化名称和提示，不执行解锁 |  |
| `unlock_decision_tooltip` | 显示指定决议的效果提示 | 参数为决议 id 或 {decision, show_effect_tooltip, show_modifiers}；不执行解锁 |  |
| `unlock_military_industrial_organization_tooltip` | 显示某 MIO 将被解锁的提示 | 参数为 MIO token、变量或关键字；不执行解锁 |  |
| `unlock_national_focus` | 解锁指定国策 | 文档仅此一句 |  |
| `unlock_subunit` | 解锁指定下属单位 | 参数为兵种 token，示例 rangers_support |  |
| `unlock_tactic` | 解锁指定战斗战术 | 参数为战术 token |  |
| `upgrade_intelligence_agency` | 给情报局加一个升级 | 情报局必须已建立，参数为升级 token，示例 upgrade_army_department |  |
| `white_peace` | 与目标国白和 | 参数 tag、message；ROOT 视为胜者，目标视为败者 |  |

## 核对说明

- 旧版列了 327 个，其中 `add_mio_funds`、`add_mio_size`、`complete_mio_trait`、`add_mio_task_capacity` 在官方文档里属于 `INDUSTRIAL_ORG` 作用域，不在 COUNTRY 目录，已移出本表。模组里 `add_mio_funds` 是通过 `every_military_industrial_organization` 进到 MIO 作用域后调用的。
- 323 个 COUNTRY effect 与官方目录逐一对齐，无缺漏、无多余。
- 旧版里“硬上限 5 个科研槽”“情报上限 100”“无上限”这类判断文档没有写，本版不再保留；要用这些结论需要另外实测。
- “模组已用”按 `common/` 与 `tools/lines/` 里的名字出现次数统计，共 25 个。
