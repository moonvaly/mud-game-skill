# 游戏存档 JSON Schema

存档文件路径：`~/.claude/skills/mud-game/saves/{player_name}_save.json`

## 完整 Schema

```json
{
  "version": "1.0.0",
  "created_at": "2026-03-24T10:00:00Z",
  "updated_at": "2026-03-24T10:05:00Z",
  "player": {
    "name": "玩家名",
    "cultivation_level": "凡人",
    "spiritual_energy": 0,
    "location": "village_square",
    "inventory": [],
    "visited_locations": ["village_square"],
    "known_npcs": []
  },
  "quest_flags": {
    "intro_complete": false,
    "elder_first_talk": false,
    "herb_quest_accepted": false,
    "herb_quest_complete": false,
    "elder_letter_received": false,
    "sect_entrance_unlocked": false,
    "manual_found": false,
    "first_cultivation": false,
    "cave_explored": false,
    "mountain_peak_reached": false,
    "ghost_appeased": false,
    "ancient_scroll_obtained": false,
    "fox_spirit_met": false,
    "lotus_obtained": false
  },
  "world_state": {
    "items_taken": [],
    "npc_dialogue_state": {}
  }
}
```

## 字段说明

### player

| 字段 | 类型 | 说明 |
|------|------|------|
| name | string | 玩家角色名，创建时输入 |
| cultivation_level | string | 修为等级，见下方等级表 |
| spiritual_energy | integer | 灵力值，0 起步 |
| location | string | 当前所在地点 ID |
| inventory | string[] | 背包中的物品 ID 列表 |
| visited_locations | string[] | 已访问过的地点 ID |
| known_npcs | string[] | 已对话过的 NPC ID |

### 修为等级表

| 等级 | 灵力要求 | 额外条件 |
|------|---------|---------|
| 凡人 | 0 | 初始状态 |
| 练气一层 | 30 | 需持有 cultivation_manual_basic，且 first_cultivation = true |
| 练气二层 | 80 | 在特定地点（sect_hall/mountain_peak）修炼 |
| 筑基 | 150 | 需持有 ancient_scroll |

### quest_flags

所有旗标均为 boolean，初始 false。旗标触发条件见 `story-and-lore.md`。

### world_state

| 字段 | 类型 | 说明 |
|------|------|------|
| items_taken | string[] | 格式 `"location_id:item_id"`，已被拾取的物品 |
| npc_dialogue_state | object | `{ "npc_id": "state_string" }`，NPC 对话进度 |

#### NPC 对话状态值

| NPC | 可能的状态值 |
|-----|------------|
| elder_chen | `"greeted"` → `"quest_given"` → `"quest_complete"` → `"letter_given"` |
| vendor_liu | `"greeted"` → `"traded"` |
| guard_wang | `"blocked"` → `"passed"` |
| sect_master_lin | `"greeted"` → `"taught"` |
| hermit_xu | `"greeted"` → `"enlightened"` |
| fox_spirit_yao | `"greeted"` → `"gifted"` |
| ghost_liang | `"encountered"` → `"appeased"` → `"gifted"` |
| wanderer_mei | `"greeted"` |

## 存档规则

1. 每次玩家命令执行后自动更新 `updated_at` 并写入存档
2. 存档文件名：`{player_name}_save.json`（player_name 中空格替换为下划线）
3. 新游戏创建时设置 `created_at`
4. 读取存档时验证 `version` 字段兼容性
