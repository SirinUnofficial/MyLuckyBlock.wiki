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
| `id` | `string` | 是 | — | 资源 ID |
| `namespace` | `string` | 否 | `"myluckyblock"` | id 未含命名空间时使用 |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见通用字段 |

`id`已含命名空间时忽略`namespace`。不旋转、不镜像，包含结构内实体。

### 使用说明

示例引用自定义结构 `example:small_house`。必须先提供该结构模板，否则不会放置结构。

---

## English

Places a structure template.

### Example

```json
{
  "action": "load_structures",
  "spec": {
    "id": "example:small_house"
  }
}
```

Put the entire object in the event's `steps` array.

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `namespace` | `string` | No | `"myluckyblock"` | Used when `id` has no namespace |
| `pos` | `object` | No | Trigger block position | Position, see Shared fields |

`namespace` is ignored when `id` already contains a namespace. Structures are not rotated or mirrored. Entities inside the structure are included.

### Usage notes

The example references the custom structure `example:small_house`. You must provide that structure template first. Otherwise, the structure is not placed.
