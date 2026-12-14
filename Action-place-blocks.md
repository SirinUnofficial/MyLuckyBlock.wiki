# `place_blocks`

## 中文

放置方块。先应用 NBT，再应用组件。数据只对方块实体有效。

### 示例

```json
{
  "action": "place_blocks",
  "spec": {
    "id": "minecraft:oak_stairs",
    "block_state": {
      "facing": "north"
    }
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 资源ID |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `block_state` | `object` or `string` | 否 | 无 | 方块状态属性 |
| `nbt` | `string` | 否 | 无 | SNBT 字符串，见[通用字段](Shared-fields#中文) |
| `data_components` | `object` | 否 | 无 | 组件ID到组件值的映射，见[通用字段](Shared-fields#中文) |

### 使用说明

`id` 也可写为 `minecraft:oak_stairs[facing=north]`。独立 `block_state` 覆盖同名的内嵌状态。

---

## English

Places blocks. Applies NBT first, then components. The data is valid only for block entities.

### Example

```json
{
  "action": "place_blocks",
  "spec": {
    "id": "minecraft:oak_stairs",
    "block_state": {
      "facing": "north"
    }
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
| `block_state` | `object` or `string` | No | None | Block state properties |
| `nbt` | `string` | No | None | SNBT string, see [Shared fields](Shared-fields#english) |
| `data_components` | `object` | No | None | Mapping from component IDs to component values, see [Shared fields](Shared-fields#english) |

### Usage notes

`id` can also be written as `minecraft:oak_stairs[facing=north]`. A separate `block_state` overrides the same embedded state.
