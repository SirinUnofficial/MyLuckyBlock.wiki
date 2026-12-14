# Event groups and categories

## 中文

| `events/pink/` 下的路径 | 分类 | 事件包 ID |
| --- | --- | --- |
| `basic.json` | 普通 | `pink:basic` |
| `luck/rewards.json` | 幸运 | `pink:luck/rewards` |
| `unluck/traps.json` | 不幸 | `pink:unluck/traps` |
| `ultra_luck/rewards.json` | 极幸运 | `pink:ultra_luck/rewards` |
| `ultra_unluck/traps.json` | 极不幸 | `pink:ultra_unluck/traps` |

单个事件引用写为`事件包ID#正整数ID`，如`pink:basic#1`。

幸运值影响分类概率。同一分类内均匀抽取事件，没有`weight`字段。

极幸运分类为空时回退到幸运，极不幸为空时回退到不幸，仍为空则回退到普通。
