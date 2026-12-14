# Block definitions

## 中文

文件位置：`lucky/a_json_file.json`。实际方块ID来自JSON的`id`。

### 最小定义与字段

```json
{
  "id": "namespace:path",
  "event_pack_group_name": "event_pack_group_name"
}
```

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 实际方块ID。必须唯一，最长 128 字符。 |
| `event_pack_group_name` | `string` | 否 | `"myluckyblock"` | 对应 `events/` 下的组目录名。 |
| `properties` | `object` | 否 | — | — |
| `properties.strength` | `number` | 否 | `0.5` | 方块硬度。 |
| `properties.explosion_resistance` | `number` | 否 | `5000000.0` | 爆炸抗性。 |
| `supports_luck_modifiers` | `boolean` | 否 | `true` | 允许通过幸运值合成配方修改幸运值。 |
| `allows_lucky_value` | `boolean` | 否 | `true` | 启用幸运值设定。设为`false`时，禁用幸运值合成修改，触发事件时从该组全部事件中均匀选择。 |

### 示例

```json
{
  "id": "example:pink",
  "event_pack_group_name": "pink",
  "properties": {
    "strength": 0.5,
    "explosion_resistance": 5000000.0
  },
  "supports_luck_modifiers": true,
  "allows_lucky_value": true
}
```

下一步：在[事件包](Event-packs#中文)中为 `pink` 组添加结果。

---

## English

File location: `lucky/a_json_file.json`. The actual block ID comes from the `id` in the JSON.

### Minimal definition and fields

```json
{
  "id": "namespace:path",
  "event_pack_group_name": "event_pack_group_name"
}
```

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Actual block ID. Must be unique. Maximum length is 128 characters. |
| `event_pack_group_name` | `string` | No | `"myluckyblock"` | Name of the group directory under `events/`. |
| `properties` | `object` | No | — | — |
| `properties.strength` | `number` | No | `0.5` | Block hardness. |
| `properties.explosion_resistance` | `number` | No | `5000000.0` | Explosion resistance. |
| `supports_luck_modifiers` | `boolean` | No | `true` | Allows the luck value to be modified through the luck value crafting recipe. |
| `allows_lucky_value` | `boolean` | No | `true` | Enables luck value setting. When set to `false`, disables luck value crafting changes. When an event is triggered, selects uniformly from all events in the group. |

### Example

```json
{
  "id": "example:pink",
  "event_pack_group_name": "pink",
  "properties": {
    "strength": 0.5,
    "explosion_resistance": 5000000.0
  },
  "supports_luck_modifiers": true,
  "allows_lucky_value": true
}
```

Next: add outcomes for the `pink` group in [Event packs](Event-packs#english).

