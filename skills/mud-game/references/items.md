# 物品图鉴

## 灵药类

### herb_lingzhi / 千年灵芝 / Millennium Lingzhi

- **描述：** 一株散发着柔和金光的灵芝，菌盖如祥云层叠，根部还沾着些许泥土。凑近细闻，有一股沁人心脾的药香。
- **位置：** village_square（老榕树根部缝隙）
- **获取条件：** 无，直接拾取
- **用途：** 任务物品，交给陈长老完成采药任务；或交给刘掌柜换取护身符
- **状态影响：**
  - 交给陈长老 → `herb_quest_complete = true`
  - 交给刘掌柜 → 获得 `talisman_paper`

### herb_moongrass / 月华草 / Moongrass

- **描述：** 纤细的银白色草叶，在光线下隐隐发出月辉般的柔光。传说此草只在月圆之夜生长，是炼制筑基丹的辅药。
- **位置：** bamboo_forest（竹林深处空地）
- **获取条件：** 无，直接拾取
- **用途：** 修炼辅材
- **状态影响：** `spiritual_energy += 10`（使用时）

### spirit_fruit / 灵果 / Spirit Fruit

- **描述：** 拳头大小的果实通体晶莹，内部隐约可见流转的灵气纹路。入口即化，甘甜中带着一丝清凉。
- **位置：** mountain_path（路旁灵树上）
- **获取条件：** 无，直接拾取
- **用途：** 修炼辅材
- **状态影响：** `spiritual_energy += 20`（使用时）

### lotus_seed / 灵莲子 / Spirit Lotus Seed

- **描述：** 莲子外壳泛着珍珠般的光泽，握在手中能感受到温和而充沛的灵力脉动。据说灵泉湖百年才结一次莲子。
- **位置：** spirit_lake（湖心灵莲）
- **获取条件：** 需先使用 `bamboo_flute` 平息湖面 → `lotus_obtained = true`
- **用途：** 珍贵修炼辅材
- **状态影响：** `spiritual_energy += 30`（使用时）

---

## 修炼材料类

### cultivation_manual_basic / 青云入门心法 / Basic Cloud Manual

- **描述：** 一本泛黄的线装古籍，封面以灵力书写"青云心法·入门篇"六字。翻开书页，字里行间有微弱灵光流转，似乎在引导读者的气息运行。
- **位置：** sect_hall（由林掌门授予）
- **获取条件：** `sect_entrance_unlocked = true`，与林掌门对话后获得
- **用途：** 解锁修炼（cultivate）功能的关键物品
- **状态影响：** `manual_found = true`

### ancient_scroll / 上古卷轴 / Ancient Scroll

- **描述：** 残破的兽皮卷轴，上面以上古灵文记载着失传已久的修炼秘法。文字虽已模糊，但卷轴本身仍散发着令人心悸的强大灵力。
- **位置：** crystal_cave（由梁幽魂交付）
- **获取条件：** `ghost_appeased = true`（需用玉佩安抚幽魂）
- **用途：** 终极剧情物品，获得即为通关；解锁筑基境界
- **状态影响：** `ancient_scroll_obtained = true`

### spirit_crystal / 灵晶 / Spirit Crystal

- **描述：** 一簇拇指大小的透明晶体，内部有如星辰般的光点缓缓游动。触碰时灵力会自动涌入体内。
- **位置：** crystal_cave（洞壁上）
- **获取条件：** 无，直接拾取（但须先进入 crystal_cave，即持有护身符）
- **用途：** 高级修炼辅材
- **状态影响：** `spiritual_energy += 50`（使用时）

---

## 法器类

### jade_pendant / 玉佩 / Jade Pendant

- **描述：** 一枚温润如脂的白玉佩，正面雕刻着一个古老的"安"字，背面是精细的云纹。握在手中有一种安宁祥和之感。
- **位置：** mountain_peak（青石平台边缘泥土中）
- **获取条件：** 无，直接拾取
- **用途：** 安抚梁幽魂，获得上古卷轴的关键物品
- **状态影响：** 使用于 ghost_liang → `ghost_appeased = true`

### bamboo_flute / 竹笛 / Bamboo Flute

- **描述：** 一支翠绿的竹笛，笛身刻有细密的灵纹。轻轻吹奏便有清越的笛声飘出，令人心神宁静，连周围的灵气都似乎随之共振。
- **位置：** bamboo_forest（由狐灵小瑶赠予）
- **获取条件：** 与狐灵小瑶对话后获赠 → `fox_spirit_met = true`
- **用途：** 在灵泉湖使用，平息湖面以取得灵莲子
- **状态影响：** 在 spirit_lake 使用 → 可拾取 `lotus_seed`

### talisman_paper / 护身符 / Protective Talisman

- **描述：** 一张绘有朱砂符文的黄纸，符文在暗处会微微发光。贴身携带时能感受到一股温暖的守护之力。
- **位置：** market_street（刘掌柜摊位）
- **获取条件：** 用 `herb_lingzhi` 与刘掌柜交换
- **用途：** 安全进入水晶洞窟的必需品
- **状态影响：** 持有时可通过 cave_entrance → crystal_cave

---

## 任务物品类

### elder_letter / 陈长老举荐信 / Elder's Recommendation Letter

- **描述：** 一封以上好宣纸书写的信函，信上加盖了陈长老的灵力印记。字迹苍劲有力，言辞恳切地向青云门推荐一位有缘人。
- **位置：** 由 elder_chen 在完成采药任务后赠予
- **获取条件：** `herb_quest_complete = true`，与陈长老对话
- **用途：** 出示给王守卫以进入青云大殿
- **状态影响：** 使用于 guard_wang → `sect_entrance_unlocked = true`
