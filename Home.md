# NodeCore 完全攻略百科

> **NodeCore** 是一个为 Luanti (原 Minetest) 设计的原创游戏，由 Aaron Suen (Warr1024) 开发。它抛弃了传统沙盒游戏的直观合成表，转而采用一套基于**物理交互**和**工具锤击**的硬核生存系统。在这个超现实的世界里，一切都有可能，但没有任何事情是轻松的。
>
> 官方信息：
> - ContentDB: https://content.luanti.org/packages/Warr1024/nodecore/
> - GitLab: https://gitlab.com/sztest/nodecore
> - 社区 Wiki: https://nodecore.mine.nu/

---

## 目录

1. [游戏概述与核心理念](#1-游戏概述与核心理念)
2. [玩家系统](#2-玩家系统)
3. [工具系统详解](#3-工具系统详解)
4. [火焰与能源](#4-火焰与能源)
5. [冶金与热处理](#5-冶金与热处理)
6. [树木、农业与生态](#6-树木农业与生态)
7. [地形与世界生成](#7-地形与世界生成)
8. [高级工艺](#8-高级工艺)
9. [完整物品百科](#9-完整物品百科)
10. [生存进阶路线](#10-生存进阶路线)

---

## 1. 游戏概述与核心理念

> 以下各章节均附有**物品图鉴**，每个图鉴展示了该类别所有物品的纹理外观，便于快速识别。

### 1.1 与传统沙盒游戏的不同

NodeCore 的设计哲学是**"发现与发明"**，玩家需要通过实验和观察来理解世界规则，而不是依赖预设的合成配方。

| 传统沙盒游戏 | NodeCore |
|-----------|---------|
| 3×3 或更大合成网格 | **无合成界面**，完全依赖物理交互 |
| 打开菜单制作工具 | **手持工具锤击/敲击**物品来加工 |
| 固定的合成配方 | 基于**工具能力组**（cracky/choppy/thumpy）的动态交互 |
| 无限堆叠背包 | **仅8格背包**，极大限制携带量 |
| 死亡保留物品 | **死亡掉落一切**（YCTIWY 机制） |
| 20点生命值 | **8点生命值**，但有濒死保护 |

### 1.2 核心交互方式：Pummel（锤击）

NodeCore 最核心的交互是 **Pummel**——手持某种工具，对目标方块进行"锤击"。不同的工具具有不同的能力组，可以触发不同的加工效果：

| 能力组 | 对应工具 | 用途 |
|-------|---------|------|
| `thumpy` | Mallet（锤子）| 敲击、压实、锻造 |
| `choppy` | Hatchet（斧子）| 砍伐木材、劈开物品 |
| `cracky` | Pick（镐子）| 挖掘石头、矿石 |
| `crumbly` | Spade（铲子）| 挖掘泥土、沙砾 |
| `snappy` | — | 快速破坏脆弱物品 |
| `firestick` | Stick/Staff/Torch | 摩擦生火 |
| `rakey` | Rake（耙子）| 耙地、解包茅草 |
| `cuddly` | — | 抚摸/加速植物生长 |
| `scratchy` | Stylus（刻刀）| 在混凝土上刻图案 |
| `chisel` | 淬火金属棒 | 雕刻门、切割玻璃 |

### 1.3 工具装配系统

工具由两部分组成：**工具头** + **手柄**（Staff）。
- 将工具头拿在主手，Staff 拿在副手（下方格子），两者会自动组合成完整工具。
- 高级工具的头部可以通过锤击在铁砧上改变形状（如 Mallet Head → Spade Head → Hatchet Head → Pick Head）。

---

## 2. 玩家系统

### 2.1 背包与库存

- **主背包仅8格** (`main: 8`)
- **完全禁用传统合成系统** (`craft`, `craftpreview`, `craftresult` 均为0)
- 所有制作必须通过**物理交互**完成
- 手持槽切换时播放对应音效，潜行时音量降低为1/4

### 2.2 生命值与伤害

- **最大生命值：8 HP**（而非默认的20）
- **不死保护**：伤害不会一击致死，最低保留1 HP；若再次受击则进入**濒死状态** (`dhp = -1`)
- **自动恢复**：受伤后等待 **4秒**，之后以 **2 HP/秒** 的速度自动回血
- **无敌权限**：`ncdqd` 权限可免疫一切伤害；`immortal` 护甲组同样有效

#### 虚拟物品伤害可视化（独特设计）

NodeCore 用一种非常直观的方式显示伤害：
- 系统注册了一个名为 `nc_player_health:injured` 的**虚拟物品**
- 根据 `1 - 当前HP/8` 的比例，将对应数量的背包槽替换为"受伤"图标
- 健康越低，被"受伤"占据的槽位越多
- 恢复时自动清空这些虚拟物品

#### 热源辐射伤害

- 最大检测距离 **8格**，使用射线检测（raycast）
- 热源节点需注册 `damage_radiant` 组
- 伤害随距离平方衰减：`dps / (dist²/2 + 1)`
- 被 `radiant_opaque` 节点或普通不透明节点遮挡则阻断
- 靠近热源时屏幕叠加**红色辉光纹理**
- 低生命值时启用 **bloom（泛光）** 后处理效果

### 2.3 移动与物理

| 功能 | 说明 |
|------|------|
| **自动加速 (Autorun)** | 连续行走2秒后开始加速，4秒内从1.25倍速平滑过渡到2.5倍速。受伤重置计时器 |
| **远跳 (Long Jump)** | 高速奔跑时按 Sneak 蓄力 + 跳跃，获得大幅水平冲刺 |
| **高跳 (High Jump)** | 蹲下 + 跳跃蓄力，松开后获得额外 Y 轴速度 (+5) |
| **台阶高度** | 正常1.05格，蹲下时降为0.001（防止边缘滑落） |
| **终端速度** | 空气动力学重力调节，控制下落速度 |
| **卡墙推出 (Pushout)** | 卡在固体方块中超过2秒自动寻路推出；远距离推出会造成伤害 |
| **Hot Potato** | 拾取 `damage_pickup` 组物品会烫伤玩家，自动抛出并造成伤害 |
| **缩放聚焦 (Zoom Focus)** | 静止缩放时视野逐渐拉近（FOV从60°逐步减小） |

### 2.4 死亡惩罚：YCTIWY (You Can't Take It With You)

- **死亡时掉落背包中所有物品**
- 没有死亡点标记，需要凭记忆找回尸体
- 这是 NodeCore 最核心的挑战之一：每一次深入探险都伴随着巨大的风险

### 2.5 管理员工具

- 命令 `/nckfa` 可获取管理员工具（需要 `give` 权限）
- 所有挖掘能力均为100（秒挖一切），自带 `light_source=14`
- Shift+Aux1+左键 = "超级挖掘"：瞬间获取方块并移除节点

---

## 3. 工具系统详解

NodeCore 的工具分为四代：
1. **木工具** (Wooden) — 基础工具
2. **石工具** (Stone-Tipped) — 在木工具上镶石片
3. **Lode 金属工具** (Lode) — 核心金属，有温度状态
4. **Lux 注入工具** (Lux-infused) — 辐射增强版，能力+1/+2但寿命大减

### 3.1 四代工具对比

| 工具类型 | Mallet | Spade | Hatchet | Pick | Adze | Rake |
|---------|--------|-------|---------|------|------|------|
| **木工具** | thumpy=2 | crumbly=2 | choppy=2 | cracky=2 | choppy=1, crumbly=2 | snappy=1 (10次) |
| **石工具** | thumpy=3 | crumbly=3 | choppy=3 | cracky=3 | choppy=2, crumbly=2 | — |
| **Lode Annealed** | thumpy=4 | crumbly=4 | choppy=4 | cracky=4 | 综合 | crumbly=1 (15次) |
| **Lode Tempered** | thumpy=5 | crumbly=5 | choppy=5 | cracky=5 | 综合 | crumbly=2 (25次) |
| **Lux Boosted** | +1~+2 | +1~+2 | +1~+2 | +1~+2 | +1~+2 | — |

### 3.2 木工具 (nc_woodwork)

![木工具与木制品图鉴](images/atlas_nc_woodwork.png)

#### 基础材料

| 物品 | ID | 说明 |
|------|-----|------|
| Wooden Plank | `nc_woodwork:plank` | 将原木端面朝上，用 choppy 工具锤击获得4个 |
| Staff | `nc_woodwork:staff` | 2根 Stick 上下堆叠组合 |
| Stick | `nc_tree:stick` | 锤击 Plank 获得（thumpy=3）|

#### 工具头雕刻链

用 **choppy=1** 工具锤击 Plank，开始工具头雕刻链：

```
Plank → Mallet Head → Spade Head → Hatchet Head → Pick Head → 2x Stick
```

每次锤击都会将当前工具头变形为下一个，并返还1-2根 Stick。

#### 木工具装配

将工具头拿在主手，Staff 放在副手（正下方格子），两者自动组合：

| 工具头 + Staff | 结果 |
|---------------|------|
| Wooden Mallet Head | Wooden Mallet |
| Wooden Spade Head | Wooden Spade |
| Wooden Hatchet Head | Wooden Hatchet |
| Wooden Pick Head | Wooden Pick |

#### 其他木制品

| 物品 | 制作方法 |
|------|---------|
| Wooden Adze | Stick + Staff |
| Wooden Ladder | Stick + Staff (左) |
| Wooden Frame | 2x Staff (左右) |
| Wooden Form | 锤击 Frame (thumpy=1) |
| Braced Form | Form + Stick (手持) |
| Wooden Shelf | Form + Plank (手持) |
| Wooden Rake | Staff + 3x Adze |

### 3.3 石工具 (nc_stonework)

![石工具与石制品图鉴](images/atlas_nc_stonework.png)

#### 石片获取

| 方法 | 输入 | 输出 |
|------|------|------|
| 锤击松散圆石 | `nc_terrain:cobble_loose` (cracky=2) | Gravel + 4x Stone Chip |
| 锤击紧实圆石 | `nc_terrain:cobble` (cracky=4) | Gravel + 4x Stone Chip |
| 8片重组 | 8x Stone Chip (thumpy=2) | Cobble (松散) |

#### 石工具升级

手持**木工具**（需有一定磨损，wear=0.05），用 **Stone Chip** 锤击：

```
Wooden Tool + Stone Chip → Stone-Tipped Tool
```

石工具损坏后会**返还木工具**（`wears_to` 机制）。

#### 碎石 Adze

```
Wooden Adze + Gravel → Graveled Adze
```
使用后返还 Wooden Adze。

#### 石砖系统

| 操作 | 方法 |
|------|------|
| 制作石砖 | 淬火金属凿子(chisel=2，冷却状态) + 锤击 Smoothstone |
| 粘合石砖 | 石砖接触湿混凝土 (`group:concrete_wet`) 自动变为 Bonded |
| 拆粘合 | 锤击 Bonded Bricks (cracky=4) |

### 3.4 Lode 金属工具 (nc_lode)

Lode 是 NodeCore 的核心金属资源，相当于传统游戏的"铁"。

#### Lode 温度系统

所有 Lode 物品有三种温度状态：

| 状态 | 特征 | 转换方式 |
|------|------|---------|
| **Hot (炽热)** | 发光，高伤害，可热锻，掉落时燃烧 | 在火焰旁加热 |
| **Annealed (退火)** | 暗色，可安全手持，可锻造 | Hot 无火冷却120秒 |
| **Tempered (淬火)** | 最硬最强，工具性能最高 | Hot 接触冷却剂 |

```
任何 Cool Lode --(火焰旁)--> Hot --(无火120s)--> Annealed
                                    |
                                    +--(冷却剂)--> Tempered
```

#### Lode 矿石处理链

```
Lode Stone/ Ore (地下挖掘)
    ↓ 挖掘掉落
Lode Cobble
    ↓ 在火焰旁加热 (cook, flame=3, 30s)
Glowing Lode Cobble (Hot)
    ↓ 下方悬空放置，热量流失
Cobble + 1-2x Hot Prill
    ↓ 在铁砧上锤击 (thumpy=3)
Lode Bar (Hot/Annealed/Tempered)
    ↓ 2x Bar 在铁砧上锤击
Lode Rod
```

#### 铁砧系统

锻造 Lode 需要**铁砧**——即下方有特定节点支撑：
- 热石块 (Hot Stone)
- 退火/淬火 Lode 块

在铁砧上可用 **thumpy=3** 进行锻造。

#### Lode 工具头锻造链

```
3x Prill (Hot) → Mallet Head
    ↓ 锤击
Spade Head + Prill
    ↓ 锤击
Hatchet Head
    ↓ 锤击
Pick Head + Prill
```

#### Mattock（鹤嘴锄）

```
Pick Head (Hot) + Spade Head (Hot) → Mattock Head (Hot)
```

Mattock 同时具有 `cracky` 和 `crumbly` 能力。

#### Tongs（钳子）

```
2x Adze (在铁砧上) → Tongs
```

- **唯一安全搬运 Hot Lode 物品的工具**
- 只有 Annealed/Tempered 状态的钳子才能夹取热物品
- 高温物品在背包中**紧邻** Tongs 时，Tongs 会承受磨损来保护玩家

---

## 4. 火焰与能源

![火焰与燃料图鉴](images/atlas_nc_fire.png)

### 4.1 点火系统

NodeCore 没有打火石。点火方式是手持 **firestick** 组物品互相锤击：

| firestick 等级 | 物品 |
|---------------|------|
| 1 | Stick |
| 2 | Staff / Wooden Adze |
| 3 | Torch |

成功率 = `firestick_A 等级 × firestick_B 等级`（概率计算）

```
手持 Stick，锤击另一个 Stick/Staff/Torch → 概率点燃火焰
```

### 4.2 火焰与燃料系统

#### 节点

| 节点 | 说明 |
|------|------|
| Fire | 明火，需要周围有可燃物维持，否则熄灭 |
| Ember (1-8级) | 燃烧中的燃料，等级越高燃料越多 |
| Charcoal (1-8级) | 木炭块，可作为燃料 |
| Ash | 灰烬，火焰熄灭后的残留 |

#### 木炭制作

```
木材/可燃物 --(燃烧)--> Charcoal
Charcoal Block (choppy=1) → Coal Lump + Ash Lump
```

### 4.3 火把 (Torch)

| 属性 | 说明 |
|------|------|
| 寿命 | 基础120秒，带随机波动 |
| 亮度阶段 | 4个阶段 (torch_lit_1 → torch_lit_4)，亮度逐渐降低 |
| 熄灭条件 | 遇水/雨，或寿命到期，掉落 Ash Lump |
| 点燃传播 | 每6秒检查周围可燃物并可能引燃 |
| 手持交互 | 手持点燃火把，10%概率/秒尝试点燃前方 |

#### 制作

```
Coal Lump (上) + Staff (下) → Torch
```

### 4.4 灭火

- **水/雨**：熄灭火焰和火把
- **`/quell` 命令**：全局关闭火焰传播（管理员）

---

## 5. 冶金与热处理

![火成岩图鉴](images/atlas_nc_igneous.png)

### 5.1 岩浆系统 (nc_igneous)

NodeCore 的岩浆（Pumwater）既是危险也是资源。

| 机制 | 说明 |
|------|------|
| 岩浆淬火 | 岩浆源接触冷却剂 → Amalgamation |
| Amalgam 融化 | Amalgam 接触岩浆且未被冷却 → 融化回岩浆 |
| 浮石生成 | 流动岩浆接触冷却剂 → Pumice |
| 浮石融化 | Pumice 接触岩浆 → 融化回流动岩浆 |
| 浮石坍塌 | 无支撑的 Pumice 会主动坠落 |
| 石头融化 | 石头被4个及以上岩浆源包围时，概率融化为岩浆源 |
| 石头硬化/软化 | 岩浆附近的石头，周围水多于 lux_fluid 则硬化，反之软化 |

### 5.2 Lode 冶炼流程（完整版）

```
1. 地下挖掘 Lode Stone/Ore
        ↓
2. 获得 Lode Cobble
        ↓
3. 在火焰旁加热 (flame=3, 30s) → Hot Cobble
        ↓
4. 悬空放置让热量流失 → 掉落 1-2x Hot Prill
        ↓
5. 在铁砧上锤击 Prill → Bar
        ↓
6. Bar 可进一步锻造为 Rod、Block、Ladder、Frame、Form、Shelf
        ↓
7. 工具头在铁砧上锻造，装配 Staff 成为工具
```

### 5.3 温度控制

| 目标 | 方法 |
|------|------|
| 加热到 Hot | 将物品放置在火焰旁 |
| 退火到 Annealed | Hot 物品移开火焰，等待120秒自然冷却 |
| 淬火到 Tempered | Hot 物品接触冷却剂（水、湿海绵等）|
| 防止烫伤 | 使用 Tongs 搬运 Hot 物品 |

---

## 6. 树木、农业与生态

![树木与木材图鉴](images/atlas_nc_tree.png)

### 6.1 树木系统 (nc_tree)

#### 树木结构

NodeCore 的树是动态生长的，由以下部分组成：

| 部分 | 节点 | 说明 |
|------|------|------|
| 树桩 | `nc_tree:root` | 最底部，`choppy=4`，掉落8x Stick |
| 树干 | `nc_tree:tree` | 有 `falling_node`，掉落 Log |
| 原木 | `nc_tree:log` | 可放置，`paramtype2=facedir` |
| 树叶 | `nc_tree:leaves` | 无支撑时衰减，掉落 stick/eggcorn |
| 橡子 | `nc_tree:eggcorn` | 树木种子，`attached_node=1` |

#### 种植树木

```
Eggcorn + Dirt (手持，stackapply) → Planted Eggcorn (Sprout)
        ↓ 生长 (Soaking ABM，约2000生长点)
Root + Tree Bud
        ↓ 生长
Tree Trunk + Leaves
```

加速生长：用 `cuddly=1` 工具（抚摸）锤击 buds 可加速。

### 6.2 堆肥系统

| 材料 | 说明 |
|------|------|
| Peat (泥炭) | `crumbly=1`，在湿润土壤环境中可转化为 Humus |
| Humus (腐殖土) | `soil=4`，最肥沃的土壤 |

堆肥过程：
- Peat 在湿润环境中经 Soaking ABM 转化为 Humus 或 Dirt_with_Grass
- 多余的堆肥能量会传递给附近 Peat
- 用 `cuddly=1` 抚摸 Peat 可加速堆肥

### 6.3 植物生态 (nc_flora)

![植物与花草图鉴](images/atlas_nc_flora.png)

#### 芦苇 (Rushes)

- 需要 moisture 和 soil/sand 底物
- 否则会干燥为 Dry Rush
- 会向周围扩散，有概率退化底物

#### 莎草 (Sedges)

- 5个生长阶段 (`sedge_1` ~ `sedge_5`)
- 需要 grass 底物 + moisture + 光照
- 无草或无光则死亡

#### 花朵 (Flowers)

- **5种形状** × **9种颜色** = 45种组合
- 形状：Bell, Cup, Rosette, Cluster, Star
- 颜色：Pink, Red, Orange, Yellow, White, Azure, Blue, Violet, Black
- 需要 soil + moisture，否则枯萎
- 繁殖时向周围(±2格)扩散，形状和颜色会根据邻近花朵变异
- 附近有 Lux 光源时枯萎概率增加
- 手持/背包中的活花在无 moisture 环境下会逐渐枯萎

#### 茅草与藤编

```
8x Sedges (thumpy=1) → Thatch
8x Dry Rush (thumpy=1) → Wicker
```

用 Rake 可解包回原材料。

---

## 7. 地形与世界生成

![地形方块图鉴](images/atlas_nc_terrain.png)

### 7.1 基础地形

| 节点 | ID | 特性 |
|------|-----|------|
| Stone | `nc_terrain:stone` | `cracky=2`，掉落 Cobble |
| Hard Stone 1-7 | `nc_terrain:hard_stone_1~7` | 深度 -64 以下按层硬化，`cracky=3~9` |
| Cobble | `nc_terrain:cobble` | `cracky=1`，有松散版本 |
| Dirt | `nc_terrain:dirt` | `crumbly=1`，有松散版本 |
| Grass | `nc_terrain:dirt_with_grass` | `crumbly=2`，掉落 Dirt |
| Gravel | `nc_terrain:gravel` | `crumbly=1`，`falling_node=1` |
| Sand | `nc_terrain:sand` | `crumbly=1`，`falling_node=1` |
| Water | `nc_terrain:water_source` | `coolant=1`，可再生 |
| River Water | `nc_terrain:river_water_source` | `liquid_range=2`，不可再生 |
| Lava (Pumwater) | `nc_terrain:lava_source` | `damage_per_second=8`，`igniter=1` |

### 7.2 地层系统 (Strata)

深度低于 **-64** 时，石头按深度分层为 `hard_stone_1` ~ `hard_stone_7`：
- 越深层越硬 (`cracky` 值递增)
- 需要使用更高级的工具才能挖掘

### 7.3 坠落系统 (nc_nodefall)

- `falling_node` 组方块若无支撑会自然坠落
- 坠落的方块和实体对下方玩家造成**压伤**
- 地图生成时会自动修复悬浮的 `falling_node`
- 每步最大坠落实体数限制为 **50**，防止卡顿

---

## 8. 高级工艺

### 8.1 玻璃与光学 (nc_optics)

![光学物品图鉴](images/atlas_nc_optics.png)

#### 玻璃类型

| 玻璃 | 制作方法 |
|------|---------|
| 熔融玻璃 | 沙子在火焰旁加热 |
| 透明玻璃 | 熔融玻璃冷却120秒 |
| 浮法玻璃 | 熔融玻璃下方有岩浆时冷却 |
| 彩色玻璃 | 熔融玻璃接触冷却剂淬火 |
| 粗制玻璃 | 熔融玻璃接触冷却剂 + 流动玻璃 |

#### 光学元件

| 元件 | 制作 | 功能 |
|------|------|------|
| 透镜 (Lens) | 砍击彩色玻璃 | 可聚焦光线，点燃前方可燃物 |
| 棱镜 (Prism) | 锤击彩色玻璃 | 分光/折射 |
| 激活透镜 | 光线照射 | `light_source=12` |
| 玻璃箱 | Form + 玻璃 | 密封存储 |

光学系统通过 `optic_check` 检测光线方向并激活网络。

### 8.2 混凝土 (nc_concrete)

![混凝土与石材图鉴](images/atlas_nc_concrete.png)

#### 石材类型

| 石材 | 来源 |
|------|------|
| Sandstone | 沙子压实 |
| Adobe | 泥土压实 |
| Cloudstone | 特殊工艺，掉落粗制玻璃 |
| Tarstone | 含沥青，掉落圆石 |

#### 混凝土系统

NodeCore 有6种混凝土/砂浆：

| 类型 | 干粉 | 湿态 |
|------|------|------|
| Aggregate (骨料) | `nc_concrete:aggregate` | `aggregate_wet_*` |
| Render (砂浆) | `nc_concrete:render` | `render_wet_*` |
| Adobe Mix | `nc_concrete:mud` | `mud_wet_*` |
| Tarry Aggregate | `nc_concrete:coalaggregate` | `coalaggregate_wet_*` |
| Spackling | `nc_concrete:cloudmix` | `cloudmix_wet_*` |
| Pumpowder | `nc_concrete:pumpowder` | `pumpowder_wet_*` |

湿混凝土接触水后变湿态，在热源附近固化。

#### Stylus 刻蚀

- `nc_stonework:chip` + `nc_tree:stick` → Stone-Tipped Stylus
- 8种图案：Blank, Bricky, Vermy, Hashy, Bindy, Verty, Horzy, Boxy, Iceboxy

### 8.3 门 (nc_doors)

![门与面板图鉴](images/atlas_nc_doors.png)

#### 门的类型

| 门 | 基础材料 | 门轴 |
|----|---------|------|
| Wooden Panel/Door | Plank | Staff |
| Cobble Panel/Door | Cobble | Tempered Rod |
| Brick Doors | 各种 Bonded Bricks | Tempered Rod |

#### 制作

```
基础方块 + chisel=2 (tempered) 锤击 → Panel
Panel + 手持 Staff/Rod 右键 → Door
```

#### 特殊机制

- 右键旋转/开关门面板
- 同轴线上的多个门面板**联动**开关
- 门开关时可**弹射/挤压**前方实体
- 透镜光线照射门会触发烧蚀，推动门

### 8.4 Lux 水晶系统 (nc_lux)

![Lux水晶图鉴](images/atlas_nc_lux.png)

#### Lux 矿石

| 节点 | 说明 |
|------|------|
| Lux Stone | 地下矿石，`light_source=1` |
| Lux Cobble 1-8 | 等级越高越亮，`lux_emit=2~16` |
| Flux | Lux 液体，`light_source=10` |

#### Lux 工具

将 Lode 工具浸泡在 Lux Flux 中可升级为 Lux 工具：
- 所有工具能力 **+1/+2**
- 自带 `lux_emit` 发光
- 使用寿命大幅降低为 **0.125x**

#### Lux 反应

- Lux Cobble 会根据周围 Lux 圆石数量自动调整亮度等级
- 最大等级 (cobble8) 会向下泄漏 Flux 液体
- Amalgam 在 Lux 流体中浸泡12500单位时间可更新为 Lux Cobble

### 8.5 灯笼 (nc_lantern)

- **8级充电**，在 Lux Flux 附近充电，在水中放电更快
- 最大电量约48000单位
- 电量-等级映射为非线性正弦曲线

```
Chromatic Glass + Tote Handle → Lantern (lamp0)
```

### 8.6 海绵 (nc_sponge)

![海绵图鉴](images/atlas_nc_sponge.png)

| 类型 | 特性 |
|------|------|
| Sponge | 自动吸收周围水源变为湿海绵 |
| Wet Sponge | `coolant=1`，锤击挤干释放水源 |
| Living Sponge | 可生长繁殖，colony 最大20个 |

- 湿海绵可日晒干燥、火焰干燥
- 背包中有干海绵时，水下呼吸回复速度加倍

### 8.7 便携存储 (nc_tote)

![便携存储图鉴](images/atlas_nc_tote.png)

```
Lode Form (空) + Lode Frame (Annealed) → Tote Handle
```

- **打包机制**：挖掘 tote 不按 sneak 时，自动打包周围3x3可打包 (`totable`) 节点
- 放置时还原打包的区域结构
- 满 tote 内物品受 AISM 影响
- 燃烧时只弹出可燃物品

### 8.8 书写系统 (nc_writing)

![书写与符号图鉴](images/atlas_nc_writing.png)

#### 木炭符号

手持 `nc_fire:lump_coal` 锤击可书写表面：

| 符号 | 名称 |
|------|------|
| glyph1 | Cav |
| glyph2 | Odo |
| glyph3~4 | Niz / Zin (翻转对) |
| glyph5 | Mew |
| glyph6~7 | Fot / Tof (翻转对) |
| glyph8 | Yit |
| glyph9~10 | Geq / Qeg (翻转对) |
| glyph11~12 | Prx / Xrp (翻转对) |

锤击已有符号可循环到下一个，某些符号有翻转变体。

#### 耙地

用 Rake (`rakey`) 锤击 sand/dirt/gravel/humus：
- 生成耙过的地面 (`*_raked`)
- 可制作复杂的地面图案
- 耙过的 dirt/humus 接触水会逐渐淋滤为 sand/dirt

---

## 9. 完整物品百科

> 以下各小节均附有对应模组的**物品纹理图鉴**，可快速浏览该类别所有物品的外观。

### 9.1 地形 (nc_terrain)

![地形图鉴](images/atlas_nc_terrain.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Stone | `nc_terrain:stone` | Node | cracky=2, smoothstone=1 |
| Hard Stone 1-7 | `nc_terrain:hard_stone_1~7` | Node | cracky=3~9, 越深越硬 |
| Cobble | `nc_terrain:cobble` | Node | cracky=1, cobbley=1 |
| Cobble (Loose) | `nc_terrain:cobble_loose` | Node | 松散版本 |
| Dirt | `nc_terrain:dirt` | Node | crumbly=1, soil=1 |
| Grass | `nc_terrain:dirt_with_grass` | Node | crumbly=2, grass=1 |
| Gravel | `nc_terrain:gravel` | Node | crumbly=1, falling_node=1 |
| Sand | `nc_terrain:sand` | Node | crumbly=1, falling_node=1 |
| Water Source | `nc_terrain:water_source` | Node | coolant=1, water=2 |
| River Water | `nc_terrain:river_water_source` | Node | liquid_range=2 |
| Lava (Pumwater) | `nc_terrain:lava_source` | Node | damage=8/s, igniter=1 |

### 9.2 火成岩 (nc_igneous)

![火成岩图鉴](images/atlas_nc_igneous.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Amalgamation | `nc_igneous:amalgam` | Node | cracky=1, igniter=1, amalgam=1 |
| Pumice | `nc_igneous:pumice` | Node | snappy=2, cracky=2, destroy_on_dig=true |

### 9.3 树木 (nc_tree)

![树木图鉴](images/atlas_nc_tree.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Stump | `nc_tree:root` | Node | choppy=4, flammable=50 |
| Log | `nc_tree:log` | Node | choppy=2, log=1, facedir |
| Tree Trunk | `nc_tree:tree` | Node | choppy=2, falling_node=1 |
| Leaves | `nc_tree:leaves` | Node | snappy=1, green=3 |
| Eggcorn | `nc_tree:eggcorn` | Node | snappy=1, flammable=3 |
| Sprout | `nc_tree:eggcorn_planted` | Node | plantlike_rooted |
| Stick | `nc_tree:stick` | Item | firestick=1, snappy=1 |
| Humus | `nc_tree:humus` | Node | crumbly=1, soil=4 |
| Peat | `nc_tree:peat` | Node | crumbly=1, flammable=1 |

### 9.4 植物 (nc_flora)

![植物图鉴](images/atlas_nc_flora.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Rush | `nc_flora:rush` | Node | snappy=1, flammable=3 |
| Dry Rush | `nc_flora:rush_dry` | Node | peat_grindable_item=1 |
| Sedge 1-5 | `nc_flora:sedge_1~5` | Node | flora_sedges=i |
| Flower (45种) | `nc_flora:flower_{shape}_{color}` | Node | flower_living=1 |
| Wilted Flower | `nc_flora:flower_{shape}_0` | Node | flower_wilted=1 |
| Thatch | `nc_flora:thatch` | Node | snappy=1, fire_fuel=4 |
| Wicker | `nc_flora:wicker` | Node | choppy=1, fire_fuel=5 |

### 9.5 木工 (nc_woodwork)

![木工图鉴](images/atlas_nc_woodwork.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Wooden Plank | `nc_woodwork:plank` | Node | choppy=1, flammable=2 |
| Staff | `nc_woodwork:staff` | Node | firestick=2, snappy=1 |
| Wooden Ladder | `nc_woodwork:ladder` | Node | climbable, falling_node=1 |
| Wooden Frame | `nc_woodwork:frame` | Node | climbable, snappy=1 |
| Wooden Form | `nc_woodwork:form` | Node | storebox=1, totable=1 |
| Braced Form | `nc_woodwork:form_braced` | Node | storebox=1, totable=1 |
| Wooden Shelf | `nc_woodwork:shelf` | Node | visinv=1, storebox=1 |
| Wooden Mallet Head | `nc_woodwork:toolhead_mallet` | Item | thumpy=2 |
| Wooden Spade Head | `nc_woodwork:toolhead_spade` | Item | crumbly=2 |
| Wooden Hatchet Head | `nc_woodwork:toolhead_hatchet` | Item | choppy=2 |
| Wooden Pick Head | `nc_woodwork:toolhead_pick` | Item | cracky=2 |
| Wooden Adze | `nc_woodwork:adze` | Tool | choppy=1, crumbly=2 |
| Wooden Mallet | `nc_woodwork:tool_mallet` | Tool | thumpy=2 |
| Wooden Spade | `nc_woodwork:tool_spade` | Tool | crumbly=2 |
| Wooden Hatchet | `nc_woodwork:tool_hatchet` | Tool | choppy=2 |
| Wooden Pick | `nc_woodwork:tool_pick` | Tool | cracky=2 |
| Wooden Rake | `nc_woodwork:rake` | Tool | snappy=1, rakey=1, uses=10 |

### 9.6 石工 (nc_stonework)

![石工图鉴](images/atlas_nc_stonework.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Stone Chip | `nc_stonework:chip` | Item | — |
| Stone Bricks | `nc_stonework:bricks_stone` | Node | cracky=2, falling_node=1 |
| Bonded Bricks | `nc_stonework:bricks_stone_bonded` | Node | cracky=3 |
| Graveled Adze | `nc_stonework:adze` | Tool | choppy=2, crumbly=2 |
| Stone Mallet | `nc_stonework:tool_mallet` | Tool | thumpy=3 |
| Stone Spade | `nc_stonework:tool_spade` | Tool | crumbly=3 |
| Stone Hatchet | `nc_stonework:tool_hatchet` | Tool | choppy=3 |
| Stone Pick | `nc_stonework:tool_pick` | Tool | cracky=3 |

### 9.7 Lode 金属 (nc_lode)

![Lode金属图鉴](images/atlas_nc_lode.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Lode Stone | `nc_lode:stone` | Node | cracky=2, lodey=1 |
| Lode Ore | `nc_lode:ore` | Node | cracky=2, lodey=1 |
| Lode Cobble | `nc_lode:cobble` | Node | cracky=2, lode_cobble=1 |
| Hot Lode Cobble | `nc_lode:cobble_hot` | Node | damage_touch=1, radiant=1 |
| Cracked Stone | `nc_lode:stone_cracked` | Node | cracky=1 |
| Lode Block (H/A/T) | `nc_lode:block_*` | Node | lode_cube=1 |
| Lode Bar (H/A/T) | `nc_lode:bar_*` | Node | chisel=1/2/2 |
| Lode Rod (H/A/T) | `nc_lode:rod_*` | Node | chisel=1/2/2 |
| Lode Ladder (H/A/T) | `nc_lode:ladder_*` | Node | climbable |
| Lode Frame (H/A/T) | `nc_lode:frame_*` | Node | climbable |
| Lode Form | `nc_lode:form` | Node | storebox=2, metallic=1 |
| Lode Shelf | `nc_lode:shelf` | Node | storebox=2, metallic=1 |
| Lode Prill (H/A/T) | `nc_lode:prill_*` | Item | lode_prill=1 |
| Lode Toolheads (H/A/T) | `nc_lode:toolhead_*` | Item | 各种能力 |
| Lode Adze (H/A/T) | `nc_lode:adze_*` | Tool | 综合 |
| Lode Mallet (A/T) | `nc_lode:tool_mallet_*` | Tool | thumpy=4/5 |
| Lode Spade (A/T) | `nc_lode:tool_spade_*` | Tool | crumbly=4/5 |
| Lode Hatchet (A/T) | `nc_lode:tool_hatchet_*` | Tool | choppy=4/5 |
| Lode Pick (A/T) | `nc_lode:tool_pick_*` | Tool | cracky=4/5 |
| Lode Mattock (A/T) | `nc_lode:tool_mattock_*` | Tool | cracky+crumbly=4/5 |
| Lode Rake (H/A/T) | `nc_lode:rake_*` | Tool | snappy=1, uses=15/20/25 |
| Lode Tongs (H/A/T) | `nc_lode:tongs_*` | Tool | 搬运热物品 |

### 9.8 火焰 (nc_fire)

![火焰图鉴](images/atlas_nc_fire.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Ash Lump | `nc_fire:lump_ash` | Item | — |
| Coal Lump | `nc_fire:lump_coal` | Item | flammable=1 |
| Fire | `nc_fire:fire` | Node | igniter=1, flame=1, light=12 |
| Ember 1-8 | `nc_fire:ember1~8` | Node | ember=i, igniter=1, light=6 |
| Charcoal 1-8 | `nc_fire:coal1~8` | Node | flammable=5~1, fire_fuel=i |
| Ash Block | `nc_fire:ash` | Node | falling_node=1, crumbly=1 |

### 9.9 火把 (nc_torch)

![火把图鉴](images/atlas_nc_torch.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Torch | `nc_torch:torch` | Node | firestick=3, flammable=1 |
| Lit Torch 1-4 | `nc_torch:torch_lit_1~4` | Node | light=7~4, stack_max=1 |

### 9.10 光学 (nc_optics)

![光学图鉴](images/atlas_nc_optics.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Clear Glass | `nc_optics:glass` | Node | silica_clear=1, cracky=3 |
| Chromatic Glass | `nc_optics:glass_opaque` | Node | cracky=3 |
| Crude Glass | `nc_optics:glass_crude` | Node | crumbly=2, falling_node=1 |
| Float Glass | `nc_optics:glass_float` | Node | 几乎完全透明 |
| Molten Glass | `nc_optics:glass_hot_source` | Node | liquid, damage=3/s |
| Lens | `nc_optics:lens` | Node | optic_lens=1, facedir |
| Active Lens | `nc_optics:lens_on` | Node | optic_source=1 |
| Shining Lens | `nc_optics:lens_glow` | Node | light_source=12 |
| Prism | `nc_optics:prism` | Node | silica_prism=1 |
| Active Prism | `nc_optics:prism_on` | Node | optic_source=1 |
| Glass Case | `nc_optics:shelf` | Node | visinv=1, storebox=1, sealed |
| Float Glass Case | `nc_optics:shelf_float` | Node | 同上，更透明 |

### 9.11 混凝土 (nc_concrete)

![混凝土图鉴](images/atlas_nc_concrete.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Sandstone | `nc_concrete:sandstone` | Node | cracky=1, sandstone=1 |
| Adobe | `nc_concrete:adobe` | Node | cracky=1, adobe=1 |
| Cloudstone | `nc_concrete:cloudstone` | Node | cracky=1, cloudstone=1 |
| Tarstone | `nc_concrete:coalstone` | Node | cracky=2, coalstone=1 |
| Aggregate | `nc_concrete:aggregate` | Node | 混凝土干粉 |
| Render | `nc_concrete:render` | Node | 砂浆干粉 |
| Adobe Mix | `nc_concrete:mud` | Node | 土坯混合料 |
| Stylus | `nc_concrete:stylus` | Tool | scratchy=3 |

### 9.12 Lux 水晶 (nc_lux)

![Lux水晶图鉴](images/atlas_nc_lux.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Lux Stone | `nc_lux:stone` | Node | lux_rock=1, light=1 |
| Lux Cobble 1-8 | `nc_lux:cobble1~8` | Node | lux_emit=2~16, light=2~9 |
| Hard Lux Stone | `nc_lux:stone_1~N` | Node | hard_stone=i |
| Flux Source | `nc_lux:flux_source` | Node | liquid, light=10 |
| Lux Mallet | `nc_lux:tool_mallet_*` | Tool | lux_tool=1, +1/+2 |
| Lux Spade | `nc_lux:tool_spade_*` | Tool | lux_tool=1, +1/+2 |
| Lux Hatchet | `nc_lux:tool_hatchet_*` | Tool | lux_tool=1, +1/+2 |
| Lux Pick | `nc_lux:tool_pick_*` | Tool | lux_tool=1, +1/+2 |
| Lux Mattock | `nc_lux:tool_mattock_*` | Tool | lux_tool=1, +1/+2 |
| Lux Adze | `nc_lux:adze_*` | Tool | lux_tool=1, +1/+2 |

### 9.13 其他物品

![海绵图鉴](images/atlas_nc_sponge.png) ![便携存储图鉴](images/atlas_nc_tote.png) ![书写图鉴](images/atlas_nc_writing.png) ![门图鉴](images/atlas_nc_doors.png)

| 物品/节点 | ID | 类型 | 关键属性 |
|-----------|-----|------|---------|
| Lantern (0-7级) | `nc_lantern:lamp0~7` | Node | light=0~14, lux_emit=0~4 |
| Sponge | `nc_sponge:sponge` | Node | crumbly=2, flammable=3 |
| Wet Sponge | `nc_sponge:sponge_wet` | Node | coolant=1, falling_node=1 |
| Living Sponge | `nc_sponge:sponge_living` | Node | 可生长 |
| Tote Handle | `nc_tote:handle` | Node | container=1, stack_max=8 |
| Full Tote | `nc_tote:handle_full` | Node | container=100, stack_max=1 |
| Stack (掉落物) | `nc_items:stack` | Node | visinv=1, is_stack_only=1 |
| Book | `nc_items:book` | Item | — |
| Paper | `nc_items:paper` | Item | — |
| Glyph 1-12 | `nc_writing:glyph1~12` | Node | 木炭符号 |
| Raked Ground | `nc_writing:*_raked` | Node | 耙过的地面 |

---

## 10. 生存进阶路线

NodeCore 的生存没有直观的教程指引，所有机制都需要玩家通过实验逐步理解。以下路线基于代码中的具体数值设计，按阶段详细拆解从"空手出生"到"建立完整冶金与光学系统"的完整流程。

---

### 10.1 阶段零：出生与初始探索（第0-5分钟）

#### 出生状态
- **生命值**：8/8 HP（无饥饿系统）
- **背包**：8格主背包，无合成界面
- **空手能力**：`crumbly=1`, `snappy=1`, `thumpy=1`, `cuddly=3`
  - 可以挖掘泥土、沙砾、沙子、树叶
  - **无法挖掘石头**（需要 cracky≥2）
- **碰撞箱**：高度1.8格，不可被其他玩家指向
- **台阶高度**：正常1.05格，蹲下时0.001格（防止边缘滑落）

#### 移动技巧（尽早掌握）

| 技巧 | 操作 | 效果 |
|------|------|------|
| **Autorun 自动加速** | 连续按住前进2秒 | 4秒内速度从1.25倍平滑提升至**2.5倍**；受伤会重置计时 |
| **高跳 High Jump** | 蹲下 + 按住跳跃蓄力 → 松开 | 获得额外 **+5 Y轴速度**，用于跳上1格高障碍 |
| **远跳 Long Jump** | 速度≥1.3时，Sneak蓄力 + 跳跃 | 基于当前速度获得大幅水平冲刺；冷却4秒 |
| **Zoom Focus** | 静止时按缩放键 | FOV从60°逐步缩小，便于远距离观察 |

> **重要**：Autorun 是 NodeCore 最核心的移动机制。学会保持连续行走可以大幅提高效率。受伤（包括跌落）会打断 Autorun 计时器。

#### 首要目标：获取 Stick
1. 寻找树木（树叶 canopy、树干 trunk、树桩 stump）
2. **空手挖掘树叶**（`snappy=1`）：50%概率掉落 Leaves（松散），另有概率掉落 Stick 和 Eggcorn
3. **空手挖掘树桩**（`choppy=4`无法空手挖）：需要至少 choppy=1 的工具，早期建议找已暴露在外的 Stump 或用其他方式获取 Stick
4. 实际最快方式：寻找地面上自然掉落的 Stick，或用空手挖掘大量树叶

#### 第一个夜晚的准备
- NodeCore 没有敌对生物，夜晚的黑暗不会直接致命
- 但**没有光源将完全看不见**，且火把是唯一的早期便携光源
- **优先获取至少4-6根 Stick**，这是后续一切的基础

---

### 10.2 阶段一：点火与木工具（第5-20分钟）

#### 点火系统（核心中的核心）

NodeCore **没有打火石**。点火方式只有一种：**手持 firestick 组物品互相锤击**。

| firestick 等级 | 物品 | 说明 |
|---------------|------|------|
| 1 | Stick (`nc_tree:stick`) | 最基础的火源 |
| 2 | Staff (`nc_woodwork:staff`) / Wooden Adze | 较高的点火成功率 |
| 3 | Torch (`nc_torch:torch`) | 最高的点火成功率 |

**点火成功率公式**：`成功率 = (firestick_A × firestick_B) / 4`

| 组合 | 计算 | 成功率 |
|------|------|--------|
| Stick × Stick | 1×1 = 1 → 1/4 | **25%** |
| Stick × Staff | 1×2 = 2 → 2/4 | **50%** |
| Staff × Staff | 2×2 = 4 → 4/4 | **100%** |
| Stick × Torch | 1×3 = 3 → 3/4 | **75%** |

> **关键提示**：点火失败时会有烟雾粒子效果并消耗1个手持物品。强烈建议**先制作 Staff**（2根 Stick 上下堆叠），然后用 Staff×Staff 实现100%点火成功率。

#### 制作 Staff
```
Stick (上)
Stick (下)
→ Staff (firestick=2)
```

#### 起始工具链：Wooden Adze 是关键

NodeCore 的起始有一个经典的设计：**你需要一个 choppy 工具来获取 Plank，但 Plank 又是制作 choppy 工具的材料**。游戏通过 **Wooden Adze** 打破了这个循环。

**步骤1：获取初始 Stick**
```
空手挖掘 Leaves (树叶, snappy=1)
→ 概率掉落 Stick (木棍) 和 Eggcorn (橡子)
```
> Leaves 是 NodeCore 中最容易获取的资源，空手即可挖掘。多挖几棵树获取足够的 Stick。

**步骤2：制作 Staff**
```
Stick (上)
Stick (下)
→ Staff (长棍, firestick=2)
```

**步骤3：制作 Wooden Adze（第一个 choppy 工具！）**
```
Stick (上)
Staff (下)
→ Wooden Adze (木锛, choppy=1, crumbly=2, firestick=2)
```
> **这是最关键的一步**。Wooden Adze 具有 `choppy=1`，恰好满足劈开 Tree Trunk 所需的最低要求。同时它还有 `crumbly=2`（可挖土）和 `firestick=2`（可点火）。

**步骤4：获取 Plank**
```
手持 Wooden Adze (choppy=1)
锤击 Tree Trunk (树干, 端面朝下放置/向下锤击)
→ 4x Wooden Plank
```
> 注意：Adze 劈开树干需要**向下锤击**（dir.y = -1），或任意方向但有 solid backstop 支撑。将树干垂直放置，从上方锤击即可。

**步骤5：批量获取 Stick**
```
手持 Wooden Mallet (thumpy≥3)
锤击 Plank
→ 2x Stick (每次，重复4次共8根)
```
> 早期只有 Wooden Mallet (thumpy=2) 时无法 bash Plank。需要等升级石工具（Stone Mallet, thumpy=3）后才能批量生产 Stick。

**步骤6：雕刻工具头链**
```
手持 choppy=1 工具（Wooden Adze 或 Wooden Hatchet）
Plank → Wooden Mallet Head + 2x Stick
  → Wooden Spade Head + Stick
    → Wooden Hatchet Head + Stick
      → Wooden Pick Head + 2x Stick
        → 2x Stick
```
> 每次锤击都会变形为下一个工具头，并返还 Stick。这是 NodeCore 最独特的设计之一。

**步骤7：装配工具**
```
工具头 (主手)
Staff (副手，即主手正下方的背包格)
→ 完整工具
```

#### 推荐的早期工具优先级
| 优先级 | 工具 | 作用 | 制作前提 |
|--------|------|------|---------|
| 1 | **Wooden Adze** | choppy=1 + crumbly=2 + firestick=2 | Stick + Staff |
| 2 | **Wooden Mallet** | thumpy=2 | Mallet Head + Staff |
| 3 | **Wooden Spade** | crumbly=2 | Spade Head + Staff |
| 4 | **Wooden Hatchet** | choppy=2 | Hatchet Head + Staff |
| 5 | **Wooden Pick** | cracky=2 | Pick Head + Staff |

---

### 10.3 阶段二：深入地下与石工具（第20-45分钟）

#### 地层系统（Strata）
- 海平面以上至 -64 层：普通 Stone（`cracky=2`）
- **-64 层以下**：开始出现 **Hard Stone**，每向下 **128 格**增加一层硬度
- Hard Stone 共 7 层：`hard_stone_1`（`cracky=3`）→ `hard_stone_7`（`cracky=9`）

> **策略**：早期不需要深入 -64 以下，普通地表的 Stone 和地下浅层已足够获取 Cobble、Gravel 和 Lode Ore。

#### 升级石工具（关键提升）

**步骤1：获取 Stone Chip**
```
手持 Pick (cracky≥2)
锤击 Cobble (松散圆石)
→ Gravel + 4x Stone Chip
```
或：
```
手持 Pick (cracky≥4)
锤击紧实 Cobble
→ Gravel + 4x Stone Chip
```

**步骤2：制作碎石 Adze**
```
手持 Wooden Adze + Gravel (作为 wield)
→ Graveled Adze (choppy=2, crumbly=2)
```
> 使用后返还 Wooden Adze。这是一个临时增强工具。

**步骤3：升级石工具**
```
手持木工具（wear=0.05，即稍微使用过的）
手持 Stone Chip 锤击
→ Stone-Tipped Tool
```
| 木工具 | 石工具 | 能力提升 |
|--------|--------|---------|
| Wooden Mallet (thumpy=2) | Stone Mallet (thumpy=3) | +1 |
| Wooden Spade (crumbly=2) | Stone Spade (crumbly=3) | +1 |
| Wooden Hatchet (choppy=2) | Stone Hatchet (choppy=3) | +1 |
| Wooden Pick (cracky=2) | Stone Pick (cracky=3) | +1 |

> **关键**：石工具损坏后**返还木工具**（`wears_to` 机制），所以不会完全损失。

#### 点火与燃料系统

**维持火焰**：
- Fire 节点需要周围有 `flammable` 组物品维持
- 火焰通过 `nc.fire_check_ignite` 检查周围可燃物并传播
- Ember（余烬）有 8 个等级（ember1~ember8），等级越高燃料越多

**木炭制作链**：
```
木材/可燃物 → 在火焰中燃烧 → Charcoal (coal1~coal8)
Charcoal Block → choppy=1 锤击 → Coal Lump + Ash Lump
8x Coal Lump → thumpy=2 锤击 → coal8 (大木炭块)
```

**制作火把**：
```
Coal Lump (上)
Staff (下)
→ Torch (基础寿命 120 秒，带随机波动)
```

> **火把管理**：
> - 寿命到期或遇水/雨熄灭，掉落 Ash Lump
> - 点燃的火把每6秒检查周围可燃物并可能引燃
> - 手持点燃火把有 10%/秒 概率点燃前方
> - 尽早建立室内点火源，减少火把消耗

---

### 10.4 阶段三：农业与树木种植（并行进行）

#### 树木种植系统

NodeCore 的树是动态生长的，不是瞬间出现的。

**种植步骤**：
```
手持 Eggcorn (橡子)
手持 Dirt (泥土) 右键点击 Eggcorn
→ Planted Eggcorn (Sprout，幼苗)
```

**生长流程与消耗**：

| 阶段 | 消耗生长点 | 结果 | 条件 |
|------|-----------|------|------|
| Sprout → Root + Trunk Bud | **2000** | 树桩 + 树干芽 | 土壤肥力、水分、光照 |
| Trunk Bud → Trunk + 新 Bud | **1000** | 树干 + 新芽 | 同上 |
| Leaves Bud → Leaves + 扩散 | **1000** | 树叶 + 向四周扩散 | 同上 |

**加速生长**：用 `cuddly=1` 工具（抚摸）锤击 buds 可加速生长进程。

> **策略**：早期找到 Eggcorn 后立即在基地附近种植。一棵树成熟后可以持续提供 Leaves（掉 Stick）和树干。树的 `scaling_time` 为 75-90，意味着砍伐后需要较长时间才能重新生成。

#### 树叶衰减（Leaf Decay）
- 无 `leaf_decay_support`（树干/树桩）在 **5格范围** 内支撑时，树叶衰减
- 挖掘 Leaves 时 50% 掉落 `leaves_loose`，另有概率掉落 Stick 和 Eggcorn

#### 堆肥系统
- **Peat（泥炭）**在湿润土壤环境中经 Soaking ABM 转化为 **Humus（腐殖土）**
- Humus 是 `soil=4` 的最肥沃土壤，能显著加速植物生长
- 用 `cuddly=1` 抚摸 Peat 可加速堆肥
- 多余堆肥能量会传递给附近 Peat

#### 花朵繁殖
- 花朵需要 soil + moisture，否则枯萎
- 成功时会向周围(±2格)扩散
- 形状和颜色会根据邻近花朵变异
- 附近有 Lux 光源时枯萎概率增加

---

### 10.5 阶段四：Lode 冶金系统（核心中期目标）

#### Lode 矿石获取
- **Lode Stone** 和 **Lode Ore** 存在于地下，外观与普通 Stone 不同
- `cracky=2` 即可挖掘，掉落 **Lode Cobble**
- 这是 NodeCore 最核心的金属资源，相当于传统游戏的"铁"

#### 温度系统（三态转换）

所有 Lode 物品有三种温度状态：

| 状态 | 特征 | 转换方式 | 时间 |
|------|------|---------|------|
| **Hot（炽热）** | 发光、高伤害、掉落时燃烧、可热锻 | 在火焰旁加热（flame=3） | **30秒** |
| **Annealed（退火）** | 暗色、可安全手持、可锻造 | Hot 移开火焰自然冷却 | **120秒** |
| **Tempered（淬火）** | 最硬最强、工具性能最高 | Hot 接触冷却剂（水/湿海绵） | **瞬间** |

```
Cool Lode --(火焰旁30s)--> Hot --(无火120s)--> Annealed
                                    |
                                    +--(冷却剂)--> Tempered
```

> **安全警告**：
> - Hot Lode 会造成 `damage_touch=1`（接触伤害）和 `damage_radiant`（辐射伤害）
> - 辐射检测距离 **8格**，随距离平方衰减
> - **唯一安全搬运 Hot Lode 的工具是 Tongs（钳子）**

#### 完整冶炼流程

**步骤1：加热 Lode Cobble**
```
Lode Cobble 放置在火焰旁（flame=3范围内）
等待 30 秒
→ Glowing Lode Cobble (Hot)
```

**步骤2：获取 Prill**
```
Hot Lode Cobble 悬空放置（下方无方块）
热量自然流失
→ 普通 Cobble + 1~2x Hot Prill
```

**步骤3：建立铁砧**
- 铁砧 = 下方有 **Hot Stone** 或 **Annealed/Tempered Lode Block**
- 在铁砧上可用 **thumpy=3** 进行锻造

**步骤4：锻造 Bar**
```
手持 Prill (Hot/Annealed)
在铁砧上锤击 (thumpy=3)
→ Lode Bar
```

**步骤5：锻造 Rod**
```
2x Bar 在铁砧上锤击
→ Lode Rod
```

**步骤6：锻造工具头链**
```
3x Prill (Hot) 在铁砧上
→ Mallet Head
  → Spade Head + Prill
    → Hatchet Head
      → Pick Head + Prill
```

**步骤7：制作 Mattock（鹤嘴锄）**
```
Pick Head (Hot) + Spade Head (Hot) 在铁砧上
→ Mattock Head (Hot)
```
> Mattock 同时具有 cracky 和 crumbly 能力，是后期最实用的综合工具。

**步骤8：制作 Tongs（钳子）**
```
2x Adze 在铁砧上
→ Tongs
```
> 只有 Annealed/Tempered 状态的钳子才能夹取热物品。
> 高温物品在背包中**紧邻** Tongs 时，Tongs 会承受磨损来保护玩家。

**步骤9：淬火到 Tempered**
```
Hot 工具头 + 接触冷却剂（水、湿海绵、河流）
→ Tempered 状态（最强！）
```

#### Lode 工具能力对比

| 工具 | Annealed | Tempered | 提升 |
|------|----------|----------|------|
| Mallet | thumpy=4 | thumpy=5 | +1 |
| Spade | crumbly=4 | crumbly=5 | +1 |
| Hatchet | choppy=4 | choppy=5 | +1 |
| Pick | cracky=4 | cracky=5 | +1 |
| Mattock | cracky+crumbly=4 | cracky+crumbly=5 | +1 |

> **策略建议**：
> - 第一批 Prill 优先制作 **Tongs**（安全搬运）和 **Pick**（挖掘 deeper）
> -  always 淬火到 Tempered 状态再使用
> -  Hot 物品不要直接放入背包，先用 Tongs 夹取

---

### 10.6 阶段五：光源与永久照明

#### 火把的局限
- 基础寿命 **120 秒**（约2分钟），带随机波动
- 4个亮度阶段：torch_lit_1 (亮度7) → torch_lit_4 (亮度4)
- 遇水/雨熄灭，寿命到期掉落 Ash Lump

#### 建立永久光源

**方案A：Lode Block 光源**
- Hot Lode Block (`light_source=8`)
- 但需要保持 Hot 状态，管理麻烦且有危险

**方案B：Lux 系统（推荐）**
- Lux Cobble 1-8 级自带亮度 (`light_source=2~9`)
- Lux Cobble 8 会向下泄漏 Flux 液体
- Flux 液体本身 `light_source=10`

**方案C：灯笼（Lantern）**
```
Chromatic Glass + Tote Handle → Lantern (lamp0，空电)
```
- 在 Lux Flux 液体附近**自动充电**
- 在水中**快速放电**
- 8级电量，最大约48000单位
- 电量-等级映射为非线性正弦曲线

> **光源规划策略**：
> 1. 早期：大量制作火把（Coal Lump + Staff）
> 2. 中期：在基地周围放置 Hot Lode Block 或 Lux Cobble
> 3. 后期：制作灯笼并建立充电站

---

### 10.7 阶段六：高级工艺与自动化

#### 玻璃制作链
```
Sand (沙子)
  ↓ 在火焰旁加热 (cook)
Molten Glass (熔融玻璃，液态，damage=3/s)
  ↓ 冷却 120 秒
Clear Glass (透明玻璃)
  ↓ 或：下方有岩浆时冷却
Float Glass (浮法玻璃，几乎完全透明)
  ↓ 或：接触冷却剂淬火
Chromatic Glass (彩色玻璃，不透明)
  ↓ 或：接触冷却剂 + 流动玻璃
Crude Glass (粗制玻璃)
```

#### 光学系统
```
Chromatic Glass + chisel=2 (tempered) 锤击
→ Prism (棱镜)

Chromatic Glass + Hatchet 砍击
→ 2x Lens (透镜)
```
- 透镜和棱镜组成光学网络
- 激活的透镜可点燃前方可燃物（远程点火！）
- 用 Eggcorn 可将光学元件粘合

#### 混凝土系统
```
原料 + Ash (灰烬) + thumpy 锤击
→ 混凝土粉末

湿混凝土 + 水 → 湿态
湿态 + 热源附近 → 固化
```

#### 海绵系统
- 干海绵自动吸收周围水源 → Wet Sponge
- 锤击 Wet Sponge → 干海绵 + 释放水源
- 背包中有干海绵时，水下呼吸回复速度加倍
- 活海绵可在水中生长繁殖（colony 最大20个）

---

### 10.8 阶段七：探索深层与 Lux 升级

#### 深层挑战
- **-64 层以下**：Hard Stone 开始出现，需要 cracky≥3 的工具
- **-128 层以下**：岩浆 Blob 生成概率增加
- **-256 层以下**：Lux Stone 开始出现
- 越深的地牢战利品越好（`y < -128` 生成概率增加）

#### Lux 工具升级
将 Tempered Lode 工具浸泡在 Lux Flux 液体中：
- 所有工具能力 **+1~+2**
- 自带 `lux_emit` 发光效果
- 使用寿命大幅降低为 **0.125x**（高风险高回报）

#### Amalgam 转化
```
Amalgamation (岩浆淬火产物)
  ↓ 在 Lux Flux 中浸泡 12500 单位时间
Lux Cobble
```

---

### 10.9 完整生存检查清单

#### 第1天（游戏内）
- [ ] 获取至少 6 根 Stick
- [ ] 制作 Staff（2x Stick）
- [ ] 成功点火（Staff×Staff = 100%）
- [ ] 制作 Wooden Hatchet 和 Wooden Mallet
- [ ] 获取 Plank 并批量生产 Stick
- [ ] 制作全套木工具（Mallet, Spade, Hatchet, Pick, Adze）
- [ ] 建立第一个临时避难所（挖个小洞即可）

#### 第2-3天
- [ ] 找到并种植 Eggcorn（树木种植）
- [ ] 制作火把（Coal Lump + Staff）
- [ ] 获取 Stone Chip，升级石工具
- [ ] 开始地下探索，寻找 Lode Ore
- [ ] 建立防火隔离带（防止基地火灾）

#### 第4-7天
- [ ] 建立铁砧锻造点
- [ ] 成功冶炼第一批 Hot Prill
- [ ] 制作 Tongs（安全搬运热物品）
- [ ] 锻造 Tempered Pick（cracky=5）
- [ ] 制作 Mattock（cracky+crumbly=5）

#### 第8天+
- [ ] 制作灯笼和充电站
- [ ] 探索 -128 以下寻找 Lux Stone
- [ ] 建立光学网络（透镜远程点火）
- [ ] 制作玻璃和玻璃箱
- [ ] 建立自动化或半自动化系统

---

### 10.10 关键生存技巧与机制详解

#### 生命值与恢复
- **最大 HP = 8**（非默认20）
- **不死保护**：伤害不会一击致死，最低保留 1 HP；再次受击进入濒死状态
- **恢复机制**：受伤后等待 **4秒**，之后以 **2 HP/秒** 速度自动回血
- 低生命值时屏幕启用 bloom 泛光效果，热栏显示"受伤"虚拟物品占位

#### 死亡惩罚（YCTIWY）
- **死亡时掉落背包中一切物品**
- 没有死亡点标记，必须凭记忆找回
- 只有 8 格背包，死亡损失极为惨重
- **策略**：每次深入探险前在基地建立物资储备，不要携带全部家当

#### 坠落与 crush 伤害
- `falling_node` 组方块无支撑时会自然坠落
- 坠落的方块对下方玩家造成 **压伤**（基于速度、质量、下落时间）
- 每步最大处理 50 个坠落实体，防止卡顿
- **策略**：挖掘时始终注意头顶（沙砾、沙子、浮石）和脚下

#### 水源管理
- `water_source`：可再生水源，`coolant=1`
- `river_water_source`：不可再生，`liquid_range=2`
- `water_gray_source`：人工水源，源头消失后自动消退
- 湿海绵可释放水源，是移动水源的核心工具

#### 岩浆与淬火
- 岩浆源 (`lava_source`)：`damage_per_second=8`，`igniter=1`
- 岩浆接触冷却剂 → **Amalgamation**
- Amalgam 接触岩浆且未被冷却 → 融化回岩浆
- 流动岩浆接触冷却剂 → **Pumice（浮石）**
- 石头被 4+ 岩浆源包围 → 概率融化为岩浆源

#### 资源管理心法
| 原则 | 说明 |
|------|------|
| **8格极限** | 只有8格背包，每次外出携带：工具×2、光源×1、食物/备用×1、Tongs（后期）、空位×4 |
| **死亡预案** | 永远假设会死。基地建立物资储备，身上只带必要物品 |
| **工具备份** | 木工具廉价，随时做备份。石工具损坏返还木工具 |
| **火焰隔离** | 火焰会蔓延！基地周围用 Stone/Gravel 建立 3格宽防火带 |
| **光源冗余** | 火把只有2分钟寿命。深入地下时带双倍数量 |
| **热源警惕** | Hot Lode 辐射范围8格。看到发光的金属块立刻后退或换 Tongs |

---

> **文档版本**: 基于 NodeCore 代码分析生成
> **生成日期**: 2026-05-12
> **涵盖模组**: nc_api, nc_terrain, nc_igneous, nc_tree, nc_flora, nc_woodwork, nc_stonework, nc_lode, nc_fire, nc_torch, nc_optics, nc_concrete, nc_lux, nc_lantern, nc_sponge, nc_doors, nc_tote, nc_items, nc_writing, nc_loot, nc_player_*, nc_nodefall 等全部核心模组
