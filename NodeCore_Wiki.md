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

> **详细物品数据与制作方法**：[物品教程 §3 工具系统详解](物品教程#工具系统详解)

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

#### 工具头雕刻链

用 **choppy=1** 工具锤击 Plank，开始工具头雕刻链：

```
Plank → Mallet Head → Spade Head → Hatchet Head → Pick Head → 2x Stick
```

每次锤击都会将当前工具头变形为下一个，并返还1-2根 Stick。

#### 木工具装配

将工具头拿在主手，Staff 放在副手（正下方格子），两者自动组合。

### 3.3 石工具 (nc_stonework)

![石工具与石制品图鉴](images/atlas_nc_stonework.png)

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

> **详细物品数据与制作方法**：[物品教程 §4 火焰与能源](物品教程#火焰与能源)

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

> **详细物品数据与制作方法**：[物品教程 §5 冶金与热处理](物品教程#冶金与热处理)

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

> **详细物品数据与制作方法**：[物品教程 §6 树木农业与生态](物品教程#树木农业与生态)

![树木与木材图鉴](images/atlas_nc_tree.png)

### 6.1 树木系统 (nc_tree)

#### 树木结构

NodeCore 的树是动态生长的，由以下部分组成。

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

> **详细物品数据与制作方法**：[物品教程 §7 地形与世界生成](物品教程#地形与世界生成)

![地形方块图鉴](images/atlas_nc_terrain.png)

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

> **详细物品数据与制作方法**：[物品教程 §8 高级工艺](物品教程#高级工艺)

### 8.1 玻璃与光学 (nc_optics)

![光学物品图鉴](images/atlas_nc_optics.png)

#### 光学元件

光学系统通过 `optic_check` 检测光线方向并激活网络。

### 8.2 混凝土 (nc_concrete)

![混凝土与石材图鉴](images/atlas_nc_concrete.png)

#### 混凝土系统

NodeCore 有6种混凝土/砂浆：

湿混凝土接触水后变湿态，在热源附近固化。

#### Stylus 刻蚀

- `nc_stonework:chip` + `nc_tree:stick` → Stone-Tipped Stylus
- 8种图案：Blank, Bricky, Vermy, Hashy, Bindy, Verty, Horzy, Boxy, Iceboxy

### 8.3 门 (nc_doors)

![门与面板图鉴](images/atlas_nc_doors.png)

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

锤击已有符号可循环到下一个，某些符号有翻转变体。

#### 耙地

用 Rake (`rakey`) 锤击 sand/dirt/gravel/humus：
- 生成耙过的地面 (`*_raked`)
- 可制作复杂的地面图案
- 耙过的 dirt/humus 接触水会逐渐淋滤为 sand/dirt

---

## 9. 完整物品百科

> **本章已独立为专题文档**：
> 👉 [NodeCore 物品教程](物品教程) — 包含全部物品/节点/工具的详细百科、属性表、制作方法与纹理图鉴。
>
> 以下仅列出各模组物品概览：

| 模组 | 主要物品类别 | 图鉴 |
|------|------------|------|
| nc_terrain | Stone, Cobble, Dirt, Grass, Gravel, Sand, Water, Lava | [地形图鉴](images/atlas_nc_terrain.png) |
| nc_igneous | Amalgamation, Pumice | [火成岩图鉴](images/atlas_nc_igneous.png) |
| nc_tree | Stump, Log, Leaves, Eggcorn, Stick, Humus, Peat | [树木图鉴](images/atlas_nc_tree.png) |
| nc_flora | Rush, Sedge, Flower(45种), Thatch, Wicker | [植物图鉴](images/atlas_nc_flora.png) |
| nc_woodwork | Plank, Staff, Ladder, Frame, Form, 木工具全套 | [木工图鉴](images/atlas_nc_woodwork.png) |
| nc_stonework | Stone Chip, Bricks, 石工具全套 | [石工图鉴](images/atlas_nc_stonework.png) |
| nc_lode | Lode Ore/Bar/Rod/Block, Lode 工具全套, Tongs | [Lode图鉴](images/atlas_nc_lode.png) |
| nc_fire | Ash, Coal, Fire, Ember, Charcoal | [火焰图鉴](images/atlas_nc_fire.png) |
| nc_torch | Torch, Lit Torch | [火把图鉴](images/atlas_nc_torch.png) |
| nc_optics | Glass, Lens, Prism, Glass Case | [光学图鉴](images/atlas_nc_optics.png) |
| nc_concrete | Sandstone, Adobe, Cloudstone, Tarstone, Aggregate | [混凝土图鉴](images/atlas_nc_concrete.png) |
| nc_lux | Lux Stone, Lux Cobble, Flux, Lux 工具 | [Lux图鉴](images/atlas_nc_lux.png) |
| 其他 | Lantern, Sponge, Tote, Glyph, Door | [其他图鉴](images/atlas_nc_sponge.png) |

---

## 10. 生存进阶路线

> **本章已独立为专题文档**：
> 👉 [NodeCore 生存进阶路线](生存进阶路线) — 从空手出生到 Lux 升级的完整10阶段生存流程，含每日检查清单与关键技巧。
>
> 路线概览：

| 阶段 | 时间 | 核心目标 |
|------|------|---------|
| 阶段零 | 0-5分钟 | 出生、移动、收集 Stick、制作 Wooden Adze |
| 阶段一 | 5-20分钟 | 点火、制作全套木工具、建立火源 |
| 阶段二 | 20-45分钟 | 石工具升级、深入地下、寻找 Lode Ore |
| 阶段三 | 并行 | 农业、树木种植、堆肥系统 |
| 阶段四 | 核心中期 | Lode 冶金完整链、铁砧、Tongs |
| 阶段五 | 中期 | 光源系统、Lantern、光学透镜 |
| 阶段六 | 中后期 | 混凝土、门、Tote、海绵、书写 |
| 阶段七 | 后期 | 深层探索、Lux 矿石、Lux 工具升级 |

---

> **文档版本**: 基于 NodeCore 代码分析生成
> **生成日期**: 2026-05-12
> **涵盖模组**: nc_api, nc_terrain, nc_igneous, nc_tree, nc_flora, nc_woodwork, nc_stonework, nc_lode, nc_fire, nc_torch, nc_optics, nc_concrete, nc_lux, nc_lantern, nc_sponge, nc_doors, nc_tote, nc_items, nc_writing, nc_loot, nc_player_*, nc_nodefall 等全部核心模组
