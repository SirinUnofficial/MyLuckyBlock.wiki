# `fall_blocks`

## 中文

生成下落的方块。方块实体数据先取组件，再合并 NBT

### 示例

```json
{
  "action": "fall_blocks",
  "spec": {
    "id": "minecraft:sand",
    "pos": {
      "offset": {
        "y": 8
      }
    }
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 资源 ID |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `velocity` | `object` | 否 | `{"x":0,"y":0,"z":0}` | 额外速度向量，含 x、y、z |
| `block_state` | `object` 或 `string` | 否 | 无 | 方块状态属性 |
| `nbt` | `string` | 否 | 无 | SNBT 字符串，见[通用字段](Shared-fields#中文) |
| `data_components` | `object` | 否 | 无 | 组件ID到组件值的映射，见[通用字段](Shared-fields#中文) |

### 使用说明

`id` 也支持内嵌状态。独立`block_state`覆盖同名状态。`velocity`为额外速度。

---

## English

Spawns falling blocks. Block entity data takes components first, then merges NBT.

### Example

```json
{
  "action": "fall_blocks",
  "spec": {
    "id": "minecraft:sand",
    "pos": {
      "offset": {
        "y": 8
      }
    }
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
| `velocity` | `object` | No | `{"x":0,"y":0,"z":0}` | Additional velocity vector with x, y, z |
| `block_state` | `object` or `string` | No | None | Block state properties |
| `nbt` | `string` | No | None | SNBT string, see [Shared fields](Shared-fields#english) |
| `data_components` | `object` | No | None | Mapping from component IDs to component values, see [Shared fields](Shared-fields#english) |

### Usage notes

`id` also supports embedded states. A separate `block_state` overrides the same state. `velocity` adds extra velocity.
