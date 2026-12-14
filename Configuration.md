# Configuration

## 中文

Cloth Config API为本模组的可选前置，用于在游戏内查看并修改配置文件。配置文件位于版本文件夹的`config/myluckyblock/myluckyblock.json`。

### 触发、显示和调试

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enableCreativeTrigger` | boolean | `true` | 允许创造模式玩家触发随机事件。 |
| `enableRedstoneTrigger` | boolean | `true` | 允许红石信号触发。关闭后，幸运井压力板也不能通过红石触发。 |
| `showTooltipProbabilities` | boolean | `false` | 按住 Shift 查看物品提示时，显示各分类概率。客户端显示选项。 |
| `enableDebugCommand` | boolean | `false` | 启用 debug 子指令，仍需权限等级 2。 |
| `silenceMinecraftVersionSkipWarnings` | boolean | `true` | 事件包因 Minecraft 版本不匹配而跳过时，减少警告日志，不改变兼容性检查。 |

### 内置禁用数据包

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `autoDisableLuckyBlockWorldgen` | boolean | `false` | 默认启用内置的关闭幸运方块世界生成数据包。不会移除已生成的方块。 |
| `autoDisableLuckyBlockStructure` | boolean | `false` | 默认启用内置禁用包，屏蔽内置幸运与不幸结构事件包。 |
| `autoDisableLuckyBlockBoss` | boolean | `false` | 默认启用内置禁用包，屏蔽内置原版 Boss 事件包。 |
| `autoDisableLuckyBlockExplosions` | boolean | `false` | 默认启用内置禁用包，屏蔽内置极不幸分类的大爆炸事件包。 |

内置数据包可在创建新世界时通过数据包界面修改，或游戏内使用`/datapack`指令。

### 实体生成限制

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `maxPassengerDepth` | integer | `16` | 乘客嵌套深度上限，允许 16～64，越界时限制到端点。 |
| `maxSpawnsPerEntry` | integer | `64` | 每个 `spawn_mobs` 条目的根实体数量上限，允许 64～256。 |

### 附加包开关

| 配置项 | JSON 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enableAddons` | boolean | `true` | 是否扫描并加载配置目录中的附加包，修改后需重启。 |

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

