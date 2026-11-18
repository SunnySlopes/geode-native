# 废弃矿井生成模块（geode 内嵌）

把废弃矿井（Mineshaft）的**完整生成结果**（piece 盒、入口盒、垂直偏移）提供给 geode 调用。

## 状态：可集成，生成层已对拍通过

| 项目 | 状态 |
|---|---|
| 库接口（`ms_generate` / `ms_probe`） | ✅ 完成 |
| 四个版本（1.21.11 / 26.1.2 / 26.2 / 26.3） | ✅ 已核对源码差异，均可运行 |
| RNG 层与 Java 逐位对拍 | ✅ 通过 |
| 暴力枚举器重构后结果一致性 | ✅ 与重构前逐字节相同（345416 盒） |
| **生成层与真实 Mojmap `MineshaftPieces` 逐 piece 对拍** | ✅ **通过**，见下 |

## 对拍结果

以前记录的「同一 seed/chunk 下 70 vs 101 pieces」是旧结果，当前代码已不能复现。
用真实 26.3 Mojmap 类（`build/dump/MineshaftDump.class`，直接调用
`MineshaftPieces.MineShaftRoom.addChildren` + `StructurePiecesBuilder.moveBelowSeaLevel`）
对拍当前 `mineshaft_gen.c`：

- README 中的 9 个固定 seed/chunk：**9/9** 个 case 的 piece 数、piece 顺序、包围盒、genDepth 和 `dy` 全部一致
- 另外 50 个随机 seed/chunk：**50/50** 一致
- `(123, 0, 0)` 现在两边都是 **70 pieces / dy -48**，不再出现 101

```text
(123,0,0) java=70 c=70 dy=-48/-48 mism=0 PASS
(0,0,0) java=150 c=150 dy=-87/-87 mism=0 PASS
...
=== 9/9 + 50/50 identical ===
```

### 对拍方法

`MineshaftDump.java` 运行的是源码树里的真实
`MineshaftPieces`/`MineShaftRoom`，不是手写翻译；C 端由同格式的
`ms_dump.c` 对拍工具输出文本。比较 piece 数、顺序、包围盒、
genDepth 和 `dy`；两端的数值 type id 约定不同，不参与比较。

排查过程中确认并修复的真实问题：

1. **C 语言函数实参求值顺序未定义**：
   ```c
   // 错: 三个 nextInt(6) 在同一表达式里, 求值顺序未定义
   box = bbox_make(west, 50, north, west+7+nextInt(6), 54+nextInt(6), north+7+nextInt(6));
   ```
   这会让 x/y/z 三个跨度随机错配，房间形状与游戏不一致。已修复（先取临时变量）。

2. 早期手写 Java 参考实现也写错了两处（走廊 `addChildren` 顺序、把 `hasRails` 当岔道标志），
   后续改用真实 Mojmap 类对拍。

现在该模块的矿井 piece 生成结果可以直接作为与 26.3 游戏一致的依据。

## 版本差异考证（已完成）

逐行比对四个版本的 `MineshaftPieces.java` 与 `MineshaftStructure.java`：

| 版本 | MineshaftPieces | MineshaftStructure |
|---|---|---|
| 1.21.11 | 基准 | 基准 |
| 26.1.2 | **逐字节相同** | **逐字节相同** |
| 26.2 | 仅 `EntityType` → `EntityTypes` 改名 | **逐字节相同** |
| 26.3 | `builder` 参数位置前移（`random` 仍紧随其后）；RNG 调用序列不变 | **逐字节相同** |

关键 RNG 序列在 26.3 中与 1.21.11 完全一致：
`nextInt(100)` → `nextInt(4)`(十字) / `nextInt(3)+2`(走廊) → 碰撞通过后 `nextInt(3)` / `nextInt(23)`。

因此**四个版本共用同一套生成规则**，版本枚举只用于记录与取该版本的 `seaLevel`/`minY` 默认值（1.18+ 均为 63 / -64）。

## 接口

```c
#include "mineshaft_gen.h"

MineshaftGen *gen = malloc(sizeof(MineshaftGen));   /* ~400 KB */

MsGenOpts opts = {0};
opts.version  = MS_VERSION_26_3;
opts.type     = MS_TYPE_NORMAL;
opts.seaLevel = 63;
opts.minY     = -64;

if (ms_generate(gen, seed, chunkX, chunkZ, &opts) > 0) {
    /* gen->pieces[0..count)       piece 盒(depth-first, pieces[0] 恒为起点房间) */
    /* gen->entrances[0..n)        入口盒(不参与碰撞, 仅用于挖入口) */
    /* gen->result.structureBox    整体并集(已含垂直偏移 dy) */
    /* gen->result.dy              施加的垂直偏移 */
}

free(gen);
```

轻量查询（不持有 400 KB 工作区）：

```c
MsBox box; int pieces;
if (ms_probe(seed, chunkX, chunkZ, &opts, &box, &pieces) > 0) {
    /* 该区块有矿井, box 为整体范围 */
}
```

`MS_TYPE_MESA` 需要调用方提供 `opts.mesaSurface`（结构中心地表高度）——原版用 `chunkGenerator.getBaseHeight()`，本模块不建地形，**mesa 是近似模型**，normal 类型不受影响。

## 关键常量（源码依据）

| 项 | 值 | 来源 |
|---|---|---|
| `MAGIC_START_Y` | 50 | `MineshaftPieces.MAGIC_START_Y` |
| `MAX_DEPTH` | 8 | `generateAndAddPiece` 的 `depth > 8` |
| 80 格水平限制 | 80 | 同上，相对起点房间 `minX`/`minZ` |
| 房间盒 | `(west,50,north)`..`(west+7+r,54+r,north+7+r)`，r∈[0,6) | `MineShaftRoom` 构造 |
| 走廊长度 | `len ∈ {1,2,3,4}`（`nextInt(3)+2` 后递减），`blockLength=len*5` | `findCorridorSize` |
| 十字高度 | `y1 ∈ {2,6}`（`nextInt(4)==0` 取 6） | `findCrossing` |
| 楼梯盒 | `3×8×9` 或转置，固定 | `findStairs` |

**走廊长度易错点**：`nextInt(3)` 只调用一次然后递减，故 `blockLength ∈ {20,15,10,5}`，**包含 5**（单段走廊）。原版自检曾漏掉 5 导致 16 万次误报。

## 构建

```powershell
# geode 集成
cd tools/geode
cmake -S . -B build -DGEODE_BUILD_MINESHAFT_SELFTEST=ON
cmake --build build --target geode_mineshaft ms-selftest
```
