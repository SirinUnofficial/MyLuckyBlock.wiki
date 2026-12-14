# Shared fields

## 中文

### 位置与向量

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `pos` | `object` | 否 | 触发方块位置 | 默认无偏移和散布。 |
| `pos.src` | `integer` | 否 | `0` | 0：方块位置。1：触发玩家位置。 |
| `pos.offset` | `object` | 否 | `{"x":0,"y":0,"z":0}` | 相对偏移。 |
| `pos.spread` | `object` | 否 | `{"x":0,"y":0,"z":0}` | 各轴随机散布半径，使用绝对值。 |
| 向量的 `x`、`y`、`z` | `number` | 否 | `0` | 省略的分量为 0。 |

### 数量

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `use_random` | `boolean` | 否 | `false` | 是否使用随机数量，目前仅用于 `drop_items`、`spawn_mobs`。 |
| `num` | `integer` | 否 | `1` | `use_random=false`时使用。 |
| `random_num` | `object` | 否 | `{"min":0,"max":1}` | `use_random=true`时使用。 |
| `random_num.min`、`random_num.max` | `integer` | 建议一起填写 | `0`、`1` | 建议0≤min≤max≤64。 |

### NBT、组件和方块状态

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `nbt` | `string` | 否 | 无 | SNBT 字符串，如 `"{NoAI:1b}"`，不是JSON对象。 |
| `data_components` | `object` | 否 | 无 | 键为组件 ID，值按目标游戏版本的组件格式填写。 |
| `block_state` | `object` 或 `string` | 否 | 默认方块状态 | 如 `{"facing":"north"}` 或 `"facing=north"`。 |

位置先取 `src`，再加 `offset`，最后对每个轴独立加入 `[-spread, +spread)` 随机偏移。数量最终会限制范围：掉落物为 `0`～`64`，生物数量上限由 `maxSpawnsPerEntry` 配置决定。

### 位置示例

```json
{
  "action": "drop_items",
  "spec": {
    "id": "minecraft:diamond",
    "pos": {
      "src": 0,
      "offset": {
        "x": 0,
        "y": 2,
        "z": 0
      },
      "spread": {
        "x": 1,
        "y": 0,
        "z": 1
      }
    }
  }
}
```

在方块上方两格附近掉落钻石，X/Z方向各有一格随机散布。`src: 0`为以方块为基准。

### 随机数量示例

```json
{
  "action": "drop_items",
  "spec": {
    "id": "minecraft:diamond",
    "use_random": true,
    "random_num": {
      "min": 1,
      "max": 3
    }
  }
}
```

随机掉落 1～3 个钻石，此时不使用 `num`。

---

## English

### Positions and vectors

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `pos` | `object` | No | Trigger block position | No offset or spread by default. |
| `pos.src` | `integer` | No | `0` | 0: block position. 1: triggering player position. |
| `pos.offset` | `object` | No | `{"x":0,"y":0,"z":0}` | Relative offset. |
| `pos.spread` | `object` | No | `{"x":0,"y":0,"z":0}` | Random spread radius per axis. Uses absolute values. |
| Vector `x`, `y`, `z` | `number` | No | `0` | Omitted components are 0. |

### Counts

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `use_random` | `boolean` | No | `false` | Whether to use a random count. Currently used only for `drop_items` and `spawn_mobs`. |
| `num` | `integer` | No | `1` | Used when `use_random=false`. |
| `random_num` | `object` | No | `{"min":0,"max":1}` | Used when `use_random=true`. |
| `random_num.min`, `random_num.max` | `integer` | Recommended together | `0`, `1` | Recommended: 0≤min≤max≤64. |

### NBT, components, and block state

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `nbt` | `string` | No | None | SNBT string, such as `"{NoAI:1b}"`. This is not a JSON object. |
| `data_components` | `object` | No | None | Keys are component IDs. Values follow the component format of the target game version. |
| `block_state` | `object` or `string` | No | Default block state | Such as `{"facing":"north"}` or `"facing=north"`. |

Positions use `src` first, then add `offset`, and finally add a random offset in `[-spread, +spread)` independently on each axis. Counts are eventually clamped: drops are `0` to `64`, and the mob count limit is determined by the `maxSpawnsPerEntry` configuration.

### Position example

```json
{
  "action": "drop_items",
  "spec": {
    "id": "minecraft:diamond",
    "pos": {
      "src": 0,
      "offset": {
        "x": 0,
        "y": 2,
        "z": 0
      },
      "spread": {
        "x": 1,
        "y": 0,
        "z": 1
      }
    }
  }
}
```

Drops diamonds about two blocks above the block. X and Z each have a random spread of one block. `src: 0` uses the block as the base.

### Random count example

```json
{
  "action": "drop_items",
  "spec": {
    "id": "minecraft:diamond",
    "use_random": true,
    "random_num": {
      "min": 1,
      "max": 3
    }
  }
}
```

Drops 1 to 3 diamonds randomly. `num` is not used in this case.
