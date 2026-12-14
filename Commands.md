# myluckyblock commands

## 中文

`list` 与 `addons` 需要权限等级 1，`debug` 需要权限等级 2，并额外受配置开关控制。

### 1. 查看附加包

```mcfunction
/myluckyblock addons
```

显示扫描到的 ZIP、方块定义数量、方块 ID、事件组、硬度和爆炸抗性。

### 2. 查看事件包

```mcfunction
/myluckyblock list
```

显示已加载事件包的 ID、总事件数、各分类数量，以及 `name`、`version`、`info`。

### 3. 手动触发指定事件

需在[配置](Configuration#中文)中启用 `enableDebugCommand`。

```mcfunction
/myluckyblock debug "myluckyblock:vanilla" 1
```

语法：`/myluckyblock debug "事件包ID" 事件ID`。

---

## English

`list` and `addons` require permission level 1. `debug` requires permission level 2 and is also controlled by a configuration switch.

### 1. View addons

```mcfunction
/myluckyblock addons
```

Shows the scanned ZIP files, the block definition count, block IDs, event groups, hardness, and explosion resistance.

### 2. View event packs

```mcfunction
/myluckyblock list
```

Shows loaded event pack IDs, the total event count, category counts, and `name`, `version`, and `info`.

### 3. Manually trigger a specified event

Enable `enableDebugCommand` in [Configuration](Configuration#english).

```mcfunction
/myluckyblock debug "myluckyblock:vanilla" 1
```

Syntax: `/myluckyblock debug "event-pack-ID" event-ID`.
