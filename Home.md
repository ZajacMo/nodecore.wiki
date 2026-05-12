# NodeCore 完全攻略百科

> **NodeCore** 是一个为 Luanti (原 Minetest) 设计的原创游戏，由 Aaron Suen (Warr1024) 开发。它抛弃了传统沙盒游戏的直观合成表，转而采用一套基于**物理交互**和**工具锤击**的硬核生存系统。在这个超现实的世界里，一切都有可能，但没有任何事情是轻松的。
>
> 官方信息：
> - ContentDB: https://content.luanti.org/packages/Warr1024/nodecore/
> - GitLab: https://gitlab.com/sztest/nodecore
> - 社区 Wiki: https://nodecore.mine.nu/

---

## 文档导航

本百科分为三份专题文档，可根据需要查阅：

| 文档 | 内容 | 适合场景 |
|------|------|---------|
| **[NodeCore 核心百科](NodeCore_Wiki)** | 游戏概述、玩家系统、工具/火焰/冶金/农业/地形/高级工艺等全部核心机制 | 了解游戏设计理念、系统机制、玩法规则 |
| **[NodeCore 物品教程](物品教程)** | 全部物品/节点/工具的详细百科，含属性、ID、制作方法与纹理图鉴 | 查询某个物品的 ID、属性、获取方式或查看图鉴 |
| **[NodeCore 生存进阶路线](生存进阶路线)** | 从空手出生到 Lux 升级的 10 阶段完整生存流程，含每日检查清单 | 新手上手、规划生存路线、按步骤推进游戏进度 |

---

## 游戏速览

### 与传统沙盒游戏的不同

| 传统沙盒游戏 | NodeCore |
|-----------|---------|
| 3×3 或更大合成网格 | **无合成界面**，完全依赖物理交互 |
| 打开菜单制作工具 | **手持工具锤击/敲击**物品来加工 |
| 固定的合成配方 | 基于**工具能力组**（cracky/choppy/thumpy）的动态交互 |
| 无限堆叠背包 | **仅8格背包**，极大限制携带量 |
| 死亡保留物品 | **死亡掉落一切**（YCTIWY 机制） |
| 20点生命值 | **8点生命值**，但有濒死保护 |

### 核心交互：Pummel（锤击）

手持工具对目标方块进行"锤击"，不同工具触发不同加工效果：

| 能力组 | 对应工具 | 用途 |
|-------|---------|------|
| `thumpy` | Mallet（锤子）| 敲击、压实、锻造 |
| `choppy` | Hatchet（斧子）| 砍伐木材、劈开物品 |
| `cracky` | Pick（镐子）| 挖掘石头、矿石 |
| `crumbly` | Spade（铲子）| 挖掘泥土、沙砾 |
| `firestick` | Stick/Staff/Torch | 摩擦生火 |

### 四代工具进阶

```
木工具 → 石工具 → Lode 金属工具 → Lux 注入工具
(thumpy=2)  (thumpy=3)   (thumpy=4/5)      (+1/+2, 寿命×0.125)
```

---

## 快速入口

- 🎮 **第一次玩？** → 从 [生存进阶路线](生存进阶路线) 开始
- 📦 **查物品信息？** → 前往 [物品教程](物品教程)
- 🔧 **想深入理解机制？** → 阅读 [核心百科](NodeCore_Wiki)

---

> **文档版本**: 基于 NodeCore 代码分析生成
> **生成日期**: 2026-05-12
> **涵盖模组**: nc_api, nc_terrain, nc_igneous, nc_tree, nc_flora, nc_woodwork, nc_stonework, nc_lode, nc_fire, nc_torch, nc_optics, nc_concrete, nc_lux, nc_lantern, nc_sponge, nc_doors, nc_tote, nc_items, nc_writing, nc_loot, nc_player_*, nc_nodefall 等全部核心模组
