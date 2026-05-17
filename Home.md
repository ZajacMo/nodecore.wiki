# NodeCore 完全攻略百科

> **NodeCore** 是一个为 Luanti (原 Minetest) 设计的原创游戏，由 Aaron Suen (Warr1024) 开发。它抛弃了传统沙盒游戏的直观合成表，转而采用一套基于**物理交互**和**工具锤击**的硬核生存系统。在这个超现实的世界里，一切都有可能，但没有任何事情是轻松的。
>
> 官方信息：
> - ContentDB: https://content.luanti.org/packages/Warr1024/nodecore/
> - GitLab: https://gitlab.com/sztest/nodecore
> - 社区 Wiki: https://nodecore.mine.nu/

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
