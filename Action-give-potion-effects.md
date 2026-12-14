# `give_potion_effects`

## 中文

给予触发玩家状态效果。

### 示例

```json
{
  "action": "give_potion_effects",
  "spec": {
    "id": "minecraft:speed",
    "amplifier": 0,
    "duration": 200
  }
}
```

示例施加 I 级速度效果，持续 200 游戏刻。

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 资源 ID |
| `amplifier` | `integer` | 否 | `0` | 等级，0表示I级 |
| `duration` | `integer` | 否 | `1` | 持续游戏刻数 |

---

## English

Gives potion effects to the triggering player.

### Example

```json
{
  "action": "give_potion_effects",
  "spec": {
    "id": "minecraft:speed",
    "amplifier": 0,
    "duration": 200
  }
}
```

The example applies Speed I for 200 game ticks.

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `amplifier` | `integer` | No | `0` | Level. 0 represents level I. |
| `duration` | `integer` | No | `1` | Duration in game ticks |
