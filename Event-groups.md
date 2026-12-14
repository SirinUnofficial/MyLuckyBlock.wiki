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

---

## English

| Path under `events/pink/` | Category | Event pack ID |
| --- | --- | --- |
| `basic.json` | Normal | `pink:basic` |
| `luck/rewards.json` | Lucky | `pink:luck/rewards` |
| `unluck/traps.json` | Unlucky | `pink:unluck/traps` |
| `ultra_luck/rewards.json` | Ultra Lucky | `pink:ultra_luck/rewards` |
| `ultra_unluck/traps.json` | Ultra Unlucky | `pink:ultra_unluck/traps` |

A single event reference is written as `event pack ID#positive integer ID`, such as `pink:basic#1`.

Luck value affects category probabilities. Events within the same category are selected uniformly. There is no `weight` field.

If the ultra lucky category is empty, selection falls back to lucky. If the ultra unlucky category is empty, it falls back to unlucky. If that category is also empty, selection falls back to normal.
