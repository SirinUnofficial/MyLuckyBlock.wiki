# Pack layout

## 中文

以下路径均相对于 ZIP 根目录。

| 路径 | 何时需要 | 说明 |
| --- | --- | --- |
| `pack.mcmeta` | 加载`/data/`或`/assets/`时需要 | Minecraft 包元数据 |
| `lucky/*.json` | 注册新幸运方块时需要 | 仅读取 `/lucky/` 的直属JSON |
| `data/namespace/*` | 添加/修改事件时需要 | 数据包 |
| `assets/namespace/*` | 可选 | 资源包 |

### 打包前检查

将`lucky/`、`data/`、`assets/`和`pack.mcmeta`放在根目录。

下一步：[方块定义](Block-definitions#中文)或[事件包](Event-packs#中文)。

---

## English

All paths below are relative to the ZIP root directory.

| Path | When required | Description |
| --- | --- | --- |
| `pack.mcmeta` | Required to load `/data/` or `/assets/` | Minecraft pack metadata |
| `lucky/*.json` | Required to register a new lucky block | Only direct JSON files in `/lucky/` are read |
| `data/namespace/*` | Required to add or modify events | Data pack |
| `assets/namespace/*` | Optional | Resource pack |

### Pre-packaging check

Place `lucky/`, `data/`, `assets/`, and `pack.mcmeta` in the root directory.

Next: [Block definitions](Block-definitions#english) or [Event packs](Event-packs#english).
