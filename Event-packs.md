# Event packs

## 中文

文件示例：`data/example/lucky/events/pink/basic.json`。一个事件包包含多个事件，每个事件包含按顺序执行的步骤。

### 示例

```json
{
  "name": "Pink rewards",
  "version": "1.0",
  "info": "name, version, info and dependencies are not required.",
  "dependencies": [
    {
      "mod_id": "minecraft",
      "version_range": "[1.21,1.21.2)"
    }
  ],
  "random_events": [
    {
      "id": 1,
      "steps": [
        {
          "action": "drop_loots",
          "spec": [
            {
              "id": "minecraft:chests/end_city_treasure"
            }
          ]
        }
      ]
    }
  ]
}
```

### 包信息

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `name`、`version`、`info` | string | 否 | `"unknown"` | 仅作说明。 |
| `dependencies` | array<object> | 否 | `[]` | 所有依赖均满足才加载整个事件包。 |

### 依赖项

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `dependencies[].mod_id` | string | 有效依赖项需要 | — | 无值时忽略该依赖。 |
| `dependencies[].version_range` | string | 否 | 不限制版本 | 支持`"*"`或`"[1.21,1.21.2)"`。区间两端均须填写。 |

### 事件列表

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `random_events` | `array<object>` | 建议填写 | `[]` | 包内随机事件列表。 |
| `random_events[].id` | integer | 建议填写 | `0` | 省略或≤0时自动分配正整数。包内重复ID只保留第一个。 |
| `random_events[].steps` | `array<object>` | 建议填写 | `[]` | 按数组顺序执行。 |

### 动作步骤

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `steps[].action` | string | 是 | — | 内置动作名。缺失或未知时跳过该步骤。 |
| `steps[].spec` | `object`或`array<object>` | 建议填写 | 依动作而定 | 通常省略则不执行任何条目`lucky_well`省略时生成默认井。 |

继续阅读[事件组与分类](Event-groups#中文)和[动作索引](Actions#中文)。
