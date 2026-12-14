# `lucky_well`

## 中文

在触发位置生成幸运井。

### 示例

```json
{
  "action": "lucky_well",
  "spec": {}
}
```

将整个对象放入事件的 `steps` 数组。

### 字段

以下字段均可选。普通方块字段均为 string，填写方块 ID。

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `lucky_block` | object | 否 | 内置幸运方块 | 井底幸运方块与数据覆盖。 |
| `lucky_block.id` | string | 否 | `"myluckyblock:my_lucky_block"` | 必须是本模组的幸运方块或附加包幸运方块。 |
| `lucky_block.nbt` | string | 否 | 无 | 方块实体 SNBT 字符串。 |
| `lucky_block.data_components` | object | 否 | 无 | 方块实体组件数据。 |
| `wall_block` | string | 否 | `"minecraft:cobblestone"` | 井壁方块 ID。 |
| `fence_block` | string | 否 | `"minecraft:cherry_fence"` | 支柱方块 ID。 |
| `lid_block` | string | 否 | `"minecraft:cherry_stairs"` | 井顶方块 ID。 |
| `glass_block` | string | 否 | `"minecraft:pink_stained_glass"` | 井顶中央方块 ID。 |
| `plate_block` | string | 否 | `"minecraft:oak_pressure_plate"` | 压力板方块 ID。 |
| `water_block` | string | 否 | `"minecraft:water"` | 水方块 ID。 |

省略 `spec` 使用默认井。数组形式不受支持，会退回默认井。没有 `pos` 字段。

井底幸运方块默认限定结果为`myluckywell:outcomes#1`和`myluckywell:outcomes#2`。自定义方块数据在默认结果之后应用。

自定义井底方块数据见[幸运值与限定结果](Lucky-block-data#中文)。
