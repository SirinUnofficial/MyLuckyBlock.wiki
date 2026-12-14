# `drop_items`

## 中文

在世界中掉落物品。先应用 NBT，再应用名称和描述，最后应用组件。

### 示例

```json
{
  "action": "drop_items",
  "spec": {
    "id": "minecraft:diamond",
    "num": 3
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 资源 ID |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `num` | `integer` | 否 | `1` | 固定数量，见[通用字段](Shared-fields#中文) |
| `use_random` | `boolean` | 否 | `false` | 启用随机数量，见[通用字段](Shared-fields#中文) |
| `random_num` | `object` | 否 | `{"min":0,"max":1}` | 随机数量范围，见[通用字段](Shared-fields#中文) |
| `name` | `string` | 否 | 无 | 名称或翻译键 |
| `name_visible` | `boolean` | 否 | `false` | 是否显示物品实体名称 |
| `desc` | `string` | 否 | 无 | 单行物品描述或翻译键 |
| `nbt` | `string` | 否 | 无 | SNBT 字符串，见[通用字段](Shared-fields#中文) |
| `data_components` | `object` | 否 | 无 | 组件 ID 到组件值的映射，见[通用字段](Shared-fields#中文) |

`name` 为名称，`desc` 为单行物品描述，二者支持翻译键。

---

## English

Drops items in the world. NBT is applied first, then the name and description, and finally the components.

### Example

```json
{
  "action": "drop_items",
  "spec": {
    "id": "minecraft:diamond",
    "num": 3
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
| `num` | `integer` | No | `1` | Fixed count, see [Shared fields](Shared-fields#english) |
| `use_random` | `boolean` | No | `false` | Enables random count, see [Shared fields](Shared-fields#english) |
| `random_num` | `object` | No | `{"min":0,"max":1}` | Random count range, see [Shared fields](Shared-fields#english) |
| `name` | `string` | No | None | Name or translation key |
| `name_visible` | `boolean` | No | `false` | Whether to show the item entity name |
| `desc` | `string` | No | None | Single-line item description or translation key |
| `nbt` | `string` | No | None | SNBT string, see [Shared fields](Shared-fields#english) |
| `data_components` | `object` | No | None | Mapping from component IDs to component values, see [Shared fields](Shared-fields#english) |

`name` is the name and `desc` is the single-line item description. Both support translation keys.
