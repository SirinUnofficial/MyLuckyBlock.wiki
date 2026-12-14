# `load_structures`

## 中文

放置结构模板。

### 示例

```json
{
  "action": "load_structures",
  "spec": {
    "id": "example:small_house"
  }
}
```

将整个对象放入事件的 `steps` 数组。

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | string | 是 | — | 资源 ID |
| `namespace` | string | 否 | `"myluckyblock"` | id 未含命名空间时使用 |
| `pos` | object | 否 | 触发方块位置 | 位置，见通用字段 |

`id`已含命名空间时忽略`namespace`。不旋转、不镜像，包含结构内实体。

### 使用说明

示例引用自定义结构 `example:small_house`。必须先提供该结构模板，否则不会放置结构。
