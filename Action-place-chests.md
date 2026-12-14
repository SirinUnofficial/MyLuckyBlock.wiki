# `place_chests`

## 中文

放置容器并设置战利品表。容器须支持战利品表。要有战利品就需指定有效 `loot_table_id`。

### 示例

```json
{
  "action": "place_chests",
  "spec": {
    "loot_table_id": "minecraft:chests/simple_dungeon"
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `loot_table_id` | `string` | 否 | `"empty"` | 战利品表ID |
| `chest_id` | `string` | 否 | `"minecraft:chest"` | 容器方块ID |
| `seed` | `integer` | 否 | `0` | 64位整数随机种子 |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |

---

## English

Places a container and sets its loot table. The container must support loot tables. To have loot, specify a valid `loot_table_id`.

### Example

```json
{
  "action": "place_chests",
  "spec": {
    "loot_table_id": "minecraft:chests/simple_dungeon"
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `loot_table_id` | `string` | No | `"empty"` | Loot table ID |
| `chest_id` | `string` | No | `"minecraft:chest"` | Container block ID |
| `seed` | `integer` | No | `0` | 64-bit integer random seed |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
