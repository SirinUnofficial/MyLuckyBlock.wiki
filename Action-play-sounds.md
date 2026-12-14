# `play_sounds`

## 中文

播放声音。

### 示例

```json
{
  "action": "play_sounds",
  "spec": {
    "id": "minecraft:entity.player.levelup",
    "playback_target": "player"
  }
}
```

### 字段

| 字段 | JSON 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `id` | `string` | 是 | — | 资源ID |
| `pos` | `object` | 否 | 触发方块位置 | 位置，见通用字段 |
| `volume` | `number` | 否 | `1` | 音量 |
| `pitch` | `number` | 否 | `1` | 音高 |
| `playback_target` | `string` | 否 | `"player"` | player 或 world |
| `sound_category` | `string` | 否 | `"blocks"` | 声音类别 |

默认玩家目标且未设位置时，在玩家处播放。`world` 默认在触发方块处播放。

---

## English

Plays a sound.

### Example

```json
{
  "action": "play_sounds",
  "spec": {
    "id": "minecraft:entity.player.levelup",
    "playback_target": "player"
  }
}
```

### Fields

| Field | JSON type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `id` | `string` | Yes | — | Resource ID |
| `pos` | `object` | No | Trigger block position | Position, see Shared fields |
| `volume` | `number` | No | `1` | Volume |
| `pitch` | `number` | No | `1` | Pitch |
| `playback_target` | `string` | No | `"player"` | `player` or `world` |
| `sound_category` | `string` | No | `"blocks"` | Sound category |

When the target is the player and no position is set, the sound plays at the player by default. `world` plays at the trigger block by default.
