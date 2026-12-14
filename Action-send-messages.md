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
| `msg` | string | 是 | — | 消息文本或翻译键 |
