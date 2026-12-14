# Configuration

## 中文

Cloth Config API为本模组的可选前置，用于在游戏内查看并修改配置文件。配置文件位于版本文件夹的`config/myluckyblock/myluckyblock.json`。

### 触发、显示和调试

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enableCreativeTrigger` | `boolean` | `true` | 允许创造模式玩家触发随机事件。 |
| `enableRedstoneTrigger` | `boolean` | `true` | 允许红石信号触发。关闭后，幸运井压力板也不能通过红石触发。 |
| `showTooltipProbabilities` | `boolean` | `false` | 按住 Shift 查看物品提示时，显示各分类概率。客户端显示选项。 |
| `enableDebugCommand` | `boolean` | `false` | 启用 debug 子指令，仍需权限等级 2。 |
| `silenceMinecraftVersionSkipWarnings` | `boolean` | `true` | 事件包因 Minecraft 版本不匹配而跳过时，减少警告日志，不改变兼容性检查。 |

### 内置禁用数据包

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `autoDisableLuckyBlockWorldgen` | `boolean` | `false` | 默认启用内置的关闭幸运方块世界生成数据包。不会移除已生成的方块。 |
| `autoDisableLuckyBlockStructure` | `boolean` | `false` | 默认启用内置禁用包，屏蔽内置幸运与不幸结构事件包。 |
| `autoDisableLuckyBlockBoss` | `boolean` | `false` | 默认启用内置禁用包，屏蔽内置原版 Boss 事件包。 |
| `autoDisableLuckyBlockExplosions` | `boolean` | `false` | 默认启用内置禁用包，屏蔽内置极不幸分类的大爆炸事件包。 |

内置数据包可在创建新世界时通过数据包界面修改，或游戏内使用`/datapack`指令。

### 实体生成限制

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `maxPassengerDepth` | `integer` | `16` | 乘客嵌套深度上限，允许 16～64，越界时限制到端点。 |
| `maxSpawnsPerEntry` | `integer` | `64` | 每个 `spawn_mobs` 条目的根实体数量上限，允许 64～256。 |

### 附加包开关

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enableAddons` | `boolean` | `true` | 是否扫描并加载配置目录中的附加包，修改后需重启。 |

### 默认配置

```json
{
  "enableCreativeTrigger": true,
  "enableRedstoneTrigger": true,
  "showTooltipProbabilities": false,
  "enableDebugCommand": false,
  "silenceMinecraftVersionSkipWarnings": true,
  "autoDisableLuckyBlockWorldgen": false,
  "autoDisableLuckyBlockStructure": false,
  "autoDisableLuckyBlockBoss": false,
  "autoDisableLuckyBlockExplosions": false,
  "maxPassengerDepth": 16,
  "maxSpawnsPerEntry": 64,
  "enableAddons": true
}
```

---

## English

Cloth Config API is an optional dependency of this mod. It lets you view and edit the configuration file in game. The configuration file is located at `config/myluckyblock/myluckyblock.json` in the game instance folder.

### Triggers, display, and debugging

| Option | JSON type | Default | Description |
| --- | --- | --- | --- |
| `enableCreativeTrigger` | `boolean` | `true` | Allows players in creative mode to trigger random events. |
| `enableRedstoneTrigger` | `boolean` | `true` | Allows redstone signals to trigger. When disabled, the lucky well pressure plate cannot be triggered by redstone either. |
| `showTooltipProbabilities` | `boolean` | `false` | Shows category probabilities when you hold Shift to view an item tooltip. This is a client-side display option. |
| `enableDebugCommand` | `boolean` | `false` | Enables the debug subcommand. It still requires permission level 2. |
| `silenceMinecraftVersionSkipWarnings` | `boolean` | `true` | Reduces warning logs when event packs are skipped because of a Minecraft version mismatch. This does not change compatibility checks. |

### Built-in disabling data packs

| Option | JSON type | Default | Description |
| --- | --- | --- | --- |
| `autoDisableLuckyBlockWorldgen` | `boolean` | `false` | Enables the built-in data pack that disables lucky block world generation by default. It does not remove blocks that are already generated. |
| `autoDisableLuckyBlockStructure` | `boolean` | `false` | Enables the built-in disabling pack by default. It hides the built-in lucky and unlucky structure event packs. |
| `autoDisableLuckyBlockBoss` | `boolean` | `false` | Enables the built-in disabling pack by default. It hides the built-in vanilla boss event pack. |
| `autoDisableLuckyBlockExplosions` | `boolean` | `false` | Enables the built-in disabling pack by default. It hides the built-in ultra unlucky explosion event pack. |

You can change built-in data packs in the data pack screen when you create a new world, or with the `/datapack` command in game.

### Entity spawn limits

| Option | JSON type | Default | Description |
| --- | --- | --- | --- |
| `maxPassengerDepth` | `integer` | `16` | Maximum passenger nesting depth. The allowed range is 16 to 64. Out-of-range values are clamped to an endpoint. |
| `maxSpawnsPerEntry` | `integer` | `64` | Maximum number of root entities per `spawn_mobs` entry. The allowed range is 64 to 256. |

### Addon switch

| Option | JSON type | Default | Description |
| --- | --- | --- | --- |
| `enableAddons` | `boolean` | `true` | Whether to scan and load addons in the configuration directory. Restart the game after you change it. |

### Default configuration

```json
{
  "enableCreativeTrigger": true,
  "enableRedstoneTrigger": true,
  "showTooltipProbabilities": false,
  "enableDebugCommand": false,
  "silenceMinecraftVersionSkipWarnings": true,
  "autoDisableLuckyBlockWorldgen": false,
  "autoDisableLuckyBlockStructure": false,
  "autoDisableLuckyBlockBoss": false,
  "autoDisableLuckyBlockExplosions": false,
  "maxPassengerDepth": 16,
  "maxSpawnsPerEntry": 64,
  "enableAddons": true
}
```

