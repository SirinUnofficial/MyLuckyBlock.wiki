# `execute_commands`

## 中文

在指定位置临时创建命令方块矿车来执行命令，再移除矿车。一般情况下，权限等级为2。

### 示例

```json
{
  "action": "execute_commands",
  "spec": {
    "command": "say Good luck!"
  }
}
```

将整个对象放入事件的 `steps` 数组。

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `command` | `string` | 是 | — | 指令 |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见[通用字段](Shared-fields#中文) |

执行者是矿车，`@s` 不是触发玩家

---

## English

Temporarily creates a command block minecart at the specified position to execute the command, then removes the minecart. In general, the permission level is 2.

### Example

```json
{
  "action": "execute_commands",
  "spec": {
    "command": "say Good luck!"
  }
}
```

Put the entire object in the event's `steps` array.

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `command` | `string` | Yes | — | Command |
| `pos` | `object` | No | Trigger block position | Position, see [Shared fields](Shared-fields#english) |

The executor is the minecart. `@s` is not the triggering player.
