# Luck value and limited outcomes

## 中文

可通过物品的`data_components`中的`myluckyblock:lucky_block_data`设置以下对象：

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `lucky_value` | `integer` | 否 | `0` | 限制在 -100～100。 |
| `is_limited_outcomes` | `boolean` | 否 | `false` | 是否只从指定结果中选择。 |
| `limited_outcomes` | `array<string>` | 否 | `[]` | 事件引用列表，如`["pink:basic#1"]`。 |

```
/give @p myluckyblock:my_lucky_block[myluckyblock:lucky_block_data={lucky_value:0,is_limited_outcomes: true,limited_outcomes:["myluckyblock:vanilla#2","myluckyblock:vanilla#154"]}] 1
```

例如动作条目的 `data_components` 可以写为：

```json
{
  "myluckyblock:lucky_block_data": {
    "lucky_value": 50,
    "is_limited_outcomes": true,
    "limited_outcomes": ["pink:basic#1"]
  }
}
```

### 限定结果无效时

开启限定结果但列表为空时，回退到普通随机选择。列表非空时会尝试有效引用。所有引用均无效时，也回退到随机选择，并记录警告。

### 放置带数据的方块

```json
{
  "action": "place_blocks",
  "spec": {
    "id": "example:pink",
    "nbt": "{lucky_value:50,is_limited_outcomes:1b,limited_outcomes:[\"pink:basic#1\"]}"
  }
}
```

---

## English

You can set the following object through `myluckyblock:lucky_block_data` in the item's `data_components`:

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `lucky_value` | `integer` | No | `0` | Clamped to -100 to 100. |
| `is_limited_outcomes` | `boolean` | No | `false` | Whether to select only from the specified outcomes. |
| `limited_outcomes` | `array<string>` | No | `[]` | Event reference list, such as `["pink:basic#1"]`. |

```
/give @p myluckyblock:my_lucky_block[myluckyblock:lucky_block_data={lucky_value:0,is_limited_outcomes: true,limited_outcomes:["myluckyblock:vanilla#2","myluckyblock:vanilla#154"]}] 1
```

For example, the `data_components` of an action entry can be written as:

```json
{
  "myluckyblock:lucky_block_data": {
    "lucky_value": 50,
    "is_limited_outcomes": true,
    "limited_outcomes": ["pink:basic#1"]
  }
}
```

### When limited outcomes are invalid

When limited outcomes are enabled but the list is empty, selection falls back to normal random selection. When the list is non-empty, the game tries the references and uses valid ones. If all references are invalid, selection also falls back to random selection and logs a warning.

### Placing a block with data

```json
{
  "action": "place_blocks",
  "spec": {
    "id": "example:pink",
    "nbt": "{lucky_value:50,is_limited_outcomes:1b,limited_outcomes:[\"pink:basic#1\"]}"
  }
}
```
