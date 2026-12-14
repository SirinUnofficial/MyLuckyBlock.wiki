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
| `id` | string | 是 | — | 资源 ID |
| `pos` | object | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `num` | integer | 否 | `1` | 固定数量，见[通用字段](Shared-fields#中文) |
| `use_random` | boolean | 否 | `false` | 启用随机数量，见[通用字段](Shared-fields#中文) |
| `random_num` | object | 否 | `{"min":0,"max":1}` | 随机数量范围，见[通用字段](Shared-fields#中文) |
| `name` | string | 否 | 无 | 名称或翻译键 |
| `name_visible` | boolean | 否 | `false` | 是否显示物品实体名称 |
| `desc` | string | 否 | 无 | 单行物品描述或翻译键 |
| `nbt` | string | 否 | 无 | SNBT 字符串，见[通用字段](Shared-fields#中文) |
| `data_components` | object | 否 | 无 | 组件 ID 到组件值的映射，见[通用字段](Shared-fields#中文) |

`name` 为名称，`desc` 为单行物品描述，二者支持翻译键。
