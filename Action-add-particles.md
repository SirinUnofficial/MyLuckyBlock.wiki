# `add_particles`

## 中文

生成粒子。`id` 可带粒子参数 SNBT，如 `minecraft:dust{color:[1.0,0.0,0.0],scale:1.0}`，格式须匹配游戏版本。

### 示例

```json
{
  "action": "add_particles",
  "spec": {
    "id": "minecraft:flame",
    "count": 20
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 资源ID |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `count` | `integer` | 否 | `1` | 粒子数量 |
| `delta` | `object` | 否 | `{"x":1,"y":1,"z":1}` | 粒子散布向量 |
| `speed` | `number` | 否 | `0` | 粒子速度参数 |

---

## English

Generates particles. `id` can include particle parameter SNBT, such as `minecraft:dust{color:[1.0,0.0,0.0],scale:1.0}`. The format must match the game version.

### Example

```json
{
  "action": "add_particles",
  "spec": {
    "id": "minecraft:flame",
    "count": 20
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |
| `count` | `integer` | No | `1` | Particle count |
| `delta` | `object` | No | `{"x":1,"y":1,"z":1}` | Particle spread vector |
| `speed` | `number` | No | `0` | Particle speed parameter |
