# Action index

## 中文

- [`drop_items`](Action-drop-items#中文)
- [`place_blocks`](Action-place-blocks#中文)
- [`fall_blocks`](Action-fall-blocks#中文)
- [`place_chests`](Action-place-chests#中文)
- [`drop_loots`](Action-drop-loots#中文)
- [`give_potion_effects`](Action-give-potion-effects#中文)
- [`spawn_mobs`](Action-spawn-mobs#中文)
- [`send_messages`](Action-send-messages#中文)
- [`display_messages`](Action-display-messages#中文)
- [`create_explosions`](Action-create-explosions#中文)
- [`add_particles`](Action-add-particles#中文)
- [`play_sounds`](Action-play-sounds#中文)
- [`load_structures`](Action-load-structures#中文)
- [`execute_commands`](Action-execute-commands#中文)
- [`lucky_well`](Action-lucky-well#中文)

### 通用写法

```json
{
  "action": "drop_items",
  "spec": [
    {
      "id": "minecraft:diamond",
      "num": 1
    },
    {
      "id": "minecraft:emerald",
      "num": 2
    }
  ]
}
```

一个事件也可以包含多个步骤，例如先放置方块，再生成粒子效果。

除 `lucky_well` 外，`spec` 接受单个对象或对象数组。省略时通常没有条目可执行。`lucky_well` 只接受对象，省略时生成默认井。动作名区分大小写。

位置和数量对象见[通用字段](Shared-fields#中文)。
