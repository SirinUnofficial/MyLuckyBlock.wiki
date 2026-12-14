# `place_blocks`

## 中文

放置方块。先应用 NBT，再应用组件。数据只对方块实体有效。

### 示例

```json
{
  "action": "place_blocks",
  "spec": {
    "id": "minecraft:oak_stairs",
    "block_state": {
      "facing": "north"
    }
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | string | 是 | — | 资源ID |
| `pos` | object | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |
| `block_state` | object or string | 否 | 无 | 方块状态属性 |
| `nbt` | string | 否 | 无 | SNBT 字符串，见[通用字段](Shared-fields#中文) |
| `data_components` | object | 否 | 无 | 组件ID到组件值的映射，见[通用字段](Shared-fields#中文) |

### 使用说明

`id` 也可写为 `minecraft:oak_stairs[facing=north]`。独立 `block_state` 覆盖同名的内嵌状态。
