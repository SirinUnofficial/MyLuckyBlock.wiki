# `spawn_mobs`

## 中文

生成实体。

### 示例

```json
{
  "action": "spawn_mobs",
  "spec": {
    "id": "minecraft:pig",
    "num": 2
  }
}
```

将整个对象放入事件的 `steps` 数组。

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 资源 ID |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `velocity` | `object` | 否 | `{"x":0,"y":0,"z":0}` | 额外速度向量，含 x、y、z |
| `randomize` | `boolean` | 否 | `true` | 自然生成初始化 |
| `num` | `integer` | 否 | `1` | 固定数量 |
| `use_random` | `boolean` | 否 | `false` | 启用随机数量，见[通用字段](Shared-fields#中文) |
| `random_num` | `object` | 否 | `{"min":0,"max":1}` | 随机数量范围，见[通用字段](Shared-fields#中文) |
| `name` | `string` | 否 | 无 | 名称或翻译键 |
| `name_visible` | `boolean` | 否 | `false` | 是否显示名称 |
| `is_baby` | `boolean` | 否 | `false` | 设置支持幼年状态的生物为幼年 |
| `nbt` | `string` | 否 | 无 | SNBT字符串，见[通用字段](Shared-fields#中文) |
| `passengers` | `array<object>` | 否 | `[]` | 递归乘客列表，见下文 |
| `desc` | `string` | 否 | 无 | 当前可解析，但没有效果 |

`randomize` 对生物执行自然生成初始化。`is_baby` 在 NBT 之后应用。

`desc` 虽可解析，但当前没有效果，因为我忘记删了。

### 乘客对象

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 乘客实体 ID。 |
| `nbt` | `string` | 否 | 无 | SNBT。 |
| `name` | `string` | 否 | 无 | 名称或翻译键。 |
| `name_visible` | `boolean` | 否 | `false` | 控制名称显示。 |
| `is_baby` | `boolean` | 否 | `false` | 控制幼年状态。 |
| `passengers` | `array<object>` | 否 | `[]` | 递归定义乘客。 |

乘客沿用父实体位置，不支持独立 `pos`、数量或速度。

嵌套深度受 `maxPassengerDepth` 限制。

```json
{
  "action": "spawn_mobs",
  "spec": {
    "id": "minecraft:pig",
    "passengers": [
      {
        "id": "minecraft:zombie",
        "is_baby": true
      }
    ]
  }
}
```

---

## English

Spawns entities.

### Example

```json
{
  "action": "spawn_mobs",
  "spec": {
    "id": "minecraft:pig",
    "num": 2
  }
}
```

Put the entire object in the event's `steps` array.

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
| `velocity` | `object` | No | `{"x":0,"y":0,"z":0}` | Additional velocity vector with x, y, z |
| `randomize` | `boolean` | No | `true` | Natural spawn initialization |
| `num` | `integer` | No | `1` | Fixed count |
| `use_random` | `boolean` | No | `false` | Enables random count, see [Shared fields](Shared-fields#english) |
| `random_num` | `object` | No | `{"min":0,"max":1}` | Random count range, see [Shared fields](Shared-fields#english) |
| `name` | `string` | No | None | Name or translation key |
| `name_visible` | `boolean` | No | `false` | Whether to show the name |
| `is_baby` | `boolean` | No | `false` | Sets mobs that support the baby state to babies |
| `nbt` | `string` | No | None | SNBT string, see [Shared fields](Shared-fields#english) |
| `passengers` | `array<object>` | No | `[]` | Recursive passenger list, see below |
| `desc` | `string` | No | None | Currently parsed, but has no effect |

`randomize` performs natural spawn initialization for the mob. `is_baby` is applied after NBT.

`desc` is parsed, but it currently has no effect because I forgot to remove it.

### Passenger object

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Passenger entity ID. |
| `nbt` | `string` | No | None | SNBT. |
| `name` | `string` | No | None | Name or translation key. |
| `name_visible` | `boolean` | No | `false` | Controls name display. |
| `is_baby` | `boolean` | No | `false` | Controls baby state. |
| `passengers` | `array<object>` | No | `[]` | Recursively defines passengers. |

Passengers inherit the parent entity position. They do not support an independent `pos`, count, or velocity.

The nesting depth is limited by `maxPassengerDepth`.

```json
{
  "action": "spawn_mobs",
  "spec": {
    "id": "minecraft:pig",
    "passengers": [
      {
        "id": "minecraft:zombie",
        "is_baby": true
      }
    ]
  }
}
```
