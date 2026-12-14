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

### 字段

以下字段均可选。普通方块字段均为 string，填写方块 ID。

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `lucky_block` | `object` | 否 | 内置幸运方块 | 井底幸运方块与数据覆盖。 |
| `lucky_block.id` | `string` | 否 | `"myluckyblock:my_lucky_block"` | 必须是本模组的幸运方块或附加包幸运方块。 |
| `lucky_block.nbt` | `string` | 否 | 无 | 方块实体 SNBT 字符串。 |
| `lucky_block.data_components` | `object` | 否 | 无 | 方块实体组件数据。 |
| `wall_block` | `string` | 否 | `"minecraft:cobblestone"` | 井壁方块 ID。 |
| `fence_block` | `string` | 否 | `"minecraft:cherry_fence"` | 支柱方块 ID。 |
| `lid_block` | `string` | 否 | `"minecraft:cherry_stairs"` | 井顶方块 ID。 |
| `glass_block` | `string` | 否 | `"minecraft:pink_stained_glass"` | 井顶中央方块 ID。 |
| `plate_block` | `string` | 否 | `"minecraft:oak_pressure_plate"` | 压力板方块 ID。 |
| `water_block` | `string` | 否 | `"minecraft:water"` | 水方块 ID。 |

省略 `spec` 使用默认井。数组形式不受支持，会退回默认井。没有 `pos` 字段。

井底幸运方块默认限定结果为`myluckywell:outcomes#1`和`myluckywell:outcomes#2`。自定义方块数据在默认结果之后应用。

自定义井底方块数据见[幸运值与限定结果](Lucky-block-data#中文)。

---

## English

Generates a lucky well at the trigger position.

### Example

```json
{
  "action": "lucky_well",
  "spec": {}
}
```

### Fields

All fields below are optional. The regular block fields are all `string` values. Fill in a block ID.

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `lucky_block` | `object` | No | Built-in lucky block | Lucky block at the well bottom and its data overrides. |
| `lucky_block.id` | `string` | No | `"myluckyblock:my_lucky_block"` | Must be a lucky block from this mod or from an addon. |
| `lucky_block.nbt` | `string` | No | None | Block entity SNBT string. |
| `lucky_block.data_components` | `object` | No | None | Block entity component data. |
| `wall_block` | `string` | No | `"minecraft:cobblestone"` | Well wall block ID. |
| `fence_block` | `string` | No | `"minecraft:cherry_fence"` | Pillar block ID. |
| `lid_block` | `string` | No | `"minecraft:cherry_stairs"` | Well top block ID. |
| `glass_block` | `string` | No | `"minecraft:pink_stained_glass"` | Center block ID at the top of the well. |
| `plate_block` | `string` | No | `"minecraft:oak_pressure_plate"` | Pressure plate block ID. |
| `water_block` | `string` | No | `"minecraft:water"` | Water block ID. |

Omitting `spec` uses the default well. The array form is not supported and falls back to the default well. There is no `pos` field.

The default result of the lucky block at the well bottom is limited to `myluckywell:outcomes#1` and `myluckywell:outcomes#2`. Custom block data is applied after the default outcomes.

See [Luck and limited outcomes](Lucky-block-data#english) for custom well-bottom block data.
