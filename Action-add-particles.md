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
| `id` | string | 是 | — | 资源ID |
| `pos` | object | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `count` | integer | 否 | `1` | 粒子数量 |
| `delta` | object | 否 | `{"x":1,"y":1,"z":1}` | 粒子散布向量 |
| `speed` | number | 否 | `0` | 粒子速度参数 |
