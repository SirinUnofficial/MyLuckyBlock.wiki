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
