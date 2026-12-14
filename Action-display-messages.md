# `display_messages`

## 中文

给触发玩家发送消息。

### 示例

```json
{
  "action": "display_messages",
  "spec": {
    "msg": "Good luck!",
    "overlay": true
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `msg` | `string` | 是 | — | 消息文本或翻译键 |
| `overlay` | `boolean` | 否 | `true` | true 为动作栏，false 为聊天栏 |

---

## English

Sends a message to the triggering player.

### Example

```json
{
  "action": "display_messages",
  "spec": {
    "msg": "Good luck!",
    "overlay": true
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `msg` | `string` | Yes | — | Message text or translation key |
| `overlay` | `boolean` | No | `true` | `true` for the action bar, `false` for chat |
