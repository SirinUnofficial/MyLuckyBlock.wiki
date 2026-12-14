# `drop_loots`

## 中文

将战利品表结果掉落为物品。要有掉落就需指定有效`id`。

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
| `id` | string | 否 | `"empty"` | 资源 ID |
| `seed` | integer | 否 | `0` | 64位整数随机种子 |
| `pos` | object | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
