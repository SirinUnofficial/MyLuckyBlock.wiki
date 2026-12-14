# 禁用事件包 / Disabling event packs

## 中文

禁用整个事件包，创建固定路径 `data/myluckyblock/lucky/disabled.json`。

可直接参考现有`禁用爆炸事件示例`：

```json
{
  "replace": false,
  "values": ["myluckyblock:ultra_unluck/explosions"]
}
```

`replace` 是可选 boolean，默认 `false`。`true` 会先清空低优先级包累计的禁用列表。`values` 是可选 `array<string>`，默认 `[]`，填写事件包 ID，不填 `#事件ID`。

计划改到Config内。

---

## English

To disable an entire event pack, create the fixed path `data/myluckyblock/lucky/disabled.json`.

See the existing disabled explosion event example:

```json
{
  "replace": false,
  "values": ["myluckyblock:ultra_unluck/explosions"]
}
```

`replace` is an optional `boolean` with default `false`. `true` clears the disabled list accumulated by lower-priority packs first. `values` is an optional `array<string>` with default `[]`. Fill in event pack IDs, not `#event ID`.

Planned to move into Config.
