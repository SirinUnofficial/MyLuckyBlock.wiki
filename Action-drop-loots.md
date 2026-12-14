# `drop_loots`

## 中文

将战利品表结果掉落为物品。

### 示例

```json
{
  "action": "drop_loots",
  "spec": {
    "id": "minecraft:chests/end_city_treasure"
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 否 | `"empty"` | 资源 ID |
| `seed` | `integer` | 否 | `0` | 64位整数随机种子 |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |

---

## English

Drops loot table results as items.

### Example

```json
{
  "action": "drop_loots",
  "spec": {
    "id": "minecraft:chests/end_city_treasure"
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | No | `"empty"` | Resource ID |
| `seed` | `integer` | No | `0` | 64-bit integer random seed |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
