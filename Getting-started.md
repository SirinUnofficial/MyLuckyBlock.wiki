# Getting started

## 中文

为模组已有的幸运方块添加一个事件。

### 1. 创建事件文件

创建 `/data/example/lucky/events/myluckyblock/pink_rewards.json`：

```json
{
  "name": "Pink rewards",
  "random_events": [
    {
      "id": 1,
      "steps": [
        {
          "action": "drop_items",
          "spec": {
            "id": "minecraft:diamond",
            "num": 3
          }
        }
      ]
    }
  ]
}
```

该事件被选中时，将在方块位置掉落3个钻石。事件包ID是 `myluckyblock:pink_rewards`（由文件名决定）。

### 2. 准备元数据

在根目录添加`pack.mcmeta`，例如。

```json
{
  "pack": {
    "description": "Pink rewards",
    "pack_format": 48
  }
}
```

### 3. 打包与安装

把 `pack.mcmeta` 和 `data/` 直接放入 ZIP 根目录。把 ZIP 安装到 `config/myluckyblock/addons/`。

详见[文件布局](Pack-layout#中文)。

### 4. 制作自定义幸运方块

若需要自定义幸运方块，则需要添加 `/lucky/pink.json`，注册 `example:pink` 并指定 `event_pack_group_name: "pink"`。把事件放进 `data/example/lucky/events/pink/`，再准备外观文件。

详见[方块定义](Block-definitions#中文)。

---

## English

Add an event to an existing lucky block in the mod.

### 1. Create the event file

Create `/data/example/lucky/events/myluckyblock/pink_rewards.json`:

```json
{
  "name": "Pink rewards",
  "random_events": [
    {
      "id": 1,
      "steps": [
        {
          "action": "drop_items",
          "spec": {
            "id": "minecraft:diamond",
            "num": 3
          }
        }
      ]
    }
  ]
}
```

When this event is selected, it drops 3 diamonds at the block position. The event pack ID is `myluckyblock:pink_rewards`. The file name determines the ID.

### 2. Prepare metadata

Add `pack.mcmeta` to the root directory. For example:

```json
{
  "pack": {
    "description": "Pink rewards",
    "pack_format": 48
  }
}
```

### 3. Package and install

Put `pack.mcmeta` and `data/` directly in the ZIP root directory. Install the ZIP into `config/myluckyblock/addons/`.

See [File layout](Pack-layout#english) for details.

### 4. Make a custom lucky block

If you need a custom lucky block, add `/lucky/pink.json`, register `example:pink`, and set `event_pack_group_name: "pink"`. Put the event in `data/example/lucky/events/pink/`, then prepare the appearance files.

See [Block definitions](Block-definitions#english) for details.
