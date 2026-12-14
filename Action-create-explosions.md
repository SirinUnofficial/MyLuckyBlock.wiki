# `create_explosions`

## 中文

在指定位置爆炸。无延迟设定。

### 示例

```json
{
  "action": "create_explosions",
  "spec": {
    "power": 2,
    "create_fire": false
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `power` | `integer` | 否 | `1` | 爆炸强度 |
| `create_fire` | `boolean` | 否 | `false` | 是否产生火焰 |

---

## English

Creates an explosion at the specified position. There is no delay setting.

### Example

```json
{
  "action": "create_explosions",
  "spec": {
    "power": 2,
    "create_fire": false
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
| `power` | `integer` | No | `1` | Explosion power |
| `create_fire` | `boolean` | No | `false` | Whether to create fire |
