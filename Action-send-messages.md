# `send_messages`

## 中文

给触发玩家发送聊天消息，支持翻译键。

### 示例

```json
{
  "action": "send_messages",
  "spec": {
    "msg": "Good luck!"
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `msg` | `string` | 是 | — | 消息文本或翻译键 |

---

## English

Sends a chat message to the triggering player. Translation keys are supported.

### Example

```json
{
  "action": "send_messages",
  "spec": {
    "msg": "Good luck!"
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `msg` | `string` | Yes | — | Message text or translation key |
