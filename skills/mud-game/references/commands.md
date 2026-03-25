# 玩家命令参考

## 命令列表

### look / 查看

- **别名：** `l`, `examine`, `看`, `查看`, `观察`
- **语法：** `look` / `look [目标]` / `看 [目标]`
- **效果：**
  - 无参数：显示当前房间完整描述（描写 + 出口 + 物品 + NPC）
  - 有参数：详细描述指定的物品、NPC 或环境细节
- **示例：** `look`, `看老榕树`, `examine herb`

### go / 移动

- **别名：** `move`, `walk`, `去`, `走`, `前往`
- **语法：** `go [方向/地点]` / `去 [地点名]`
- **方向词：** 东/west, 西/east, 南/south, 北/north, 上/up, 下/down, 内/in, 外/out
- **效果：** 移动到相连地点。如目的地有门控条件未满足，显示阻拦信息。
- **状态更新：** 更新 `player.location`，新地点加入 `visited_locations`
- **示例：** `go 东`, `去集市`, `go market_street`, `走北`

### talk / 对话

- **别名：** `speak`, `chat`, `对话`, `交谈`, `说`
- **语法：** `talk [NPC]` / `talk [NPC] about [话题]` / `和 [NPC] 说话`
- **效果：** 与当前地点的 NPC 对话。根据 NPC 对话状态和任务旗标生成对应内容。
- **状态更新：** NPC 加入 `known_npcs`，更新 `npc_dialogue_state`，可能触发任务旗标
- **示例：** `talk elder_chen`, `和陈长老说话`, `问刘掌柜关于洞窟的事`

### take / 拾取

- **别名：** `pick up`, `get`, `grab`, `拿`, `捡`, `拾`
- **语法：** `take [物品]` / `拿 [物品]`
- **效果：** 将当前地点的物品放入背包。检查物品是否存在于当前地点且未被拾取。
- **状态更新：** 物品加入 `inventory`，`"location:item"` 加入 `items_taken`
- **示例：** `take lingzhi`, `拿灵芝`, `捡起玉佩`

### use / 使用

- **别名：** `使用`, `用`
- **语法：** `use [物品]` / `use [物品] on [目标]` / `使用 [物品]`
- **效果：** 使用背包中的物品。效果取决于物品类型和当前场景。
- **物品效果：**
  - 灵药类（moongrass/spirit_fruit/lotus_seed/spirit_crystal）：增加 spiritual_energy
  - jade_pendant（对 ghost_liang）：安抚幽魂
  - bamboo_flute（在 spirit_lake）：平息湖面
  - elder_letter（对 guard_wang）：解锁山门
  - talisman_paper：被动效果，持有即可进入洞窟
  - cultivation_manual_basic：提示使用 `cultivate` 命令
- **示例：** `use spirit_fruit`, `使用玉佩`, `use jade_pendant on ghost`

### inventory / 背包

- **别名：** `i`, `bag`, `items`, `背包`, `物品`
- **语法：** `inventory` / `背包`
- **效果：** 列出背包中所有物品，每个物品附带简短描述
- **格式：**
  ```
  ═══ 背包 ═══
  1. 千年灵芝 - 散发着柔和金光的珍贵灵芝
  2. 玉佩 - 温润如脂，刻有"安"字
  ───────────
  共 2 件物品
  ```

### status / 状态

- **别名：** `stats`, `me`, `状态`, `属性`
- **语法：** `status` / `状态`
- **效果：** 显示角色当前状态
- **格式：**
  ```
  ═══ 角色状态 ═══
  姓名：[name]
  修为：[cultivation_level]
  灵力：[spiritual_energy]
  位置：[当前地点中文名]
  ─────────────
  ```

### cultivate / 修炼

- **别名：** `meditate`, `修炼`, `打坐`, `冥想`
- **语法：** `cultivate` / `修炼`
- **前置条件：** 背包中有 `cultivation_manual_basic`，且在修炼地点（sect_hall 或 mountain_peak）
- **效果：** 进行一次修炼，增加灵力值。根据当前灵力判断是否突破等级。
- **状态更新：** `spiritual_energy += 10~20`（随机），设置 `first_cultivation = true`，可能提升 `cultivation_level`

### save / 存档

- **别名：** `存档`, `保存`
- **语法：** `save` / `存档`
- **效果：** 手动触发存档（每个命令执行后本身也会自动存档）
- **输出：** 显示存档成功信息和时间戳

### load / 读档

- **别名：** `读档`, `加载`
- **语法：** `load` / `读档`
- **效果：** 列出可用存档，选择后加载

### help / 帮助

- **别名：** `h`, `?`, `帮助`, `命令`
- **语法：** `help` / `help [命令名]` / `帮助`
- **效果：** 无参数时显示所有命令简表；有参数时显示指定命令详细说明

### quit / 退出

- **别名：** `exit`, `bye`, `退出`, `结束`
- **语法：** `quit` / `退出`
- **效果：** 自动存档并结束游戏会话，显示告别信息

## 命令解析规则

1. 支持自然语言模糊匹配——"我想去集市看看"应解析为 `go market_street`
2. 中英文混合输入均可识别
3. 大小写不敏感
4. 无法识别的输入回复友好提示并建议输入 `help`
5. 物品/NPC 名称支持模糊匹配——"灵芝"匹配 `herb_lingzhi`，"长老"匹配 `elder_chen`
