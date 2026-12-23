# agy-plugins

个人 Antigravity 插件仓库（`MondayNotAGoodDay/agy-plugins`）。

## 目录结构

```text
agy-plugins/
├── plugins/
│   └── <plugin-name>/
│       ├── plugin.json
│       ├── README.md
│       ├── assets/
│       └── themes/ | skills/ | agents/ | rules/ | ...
├── LICENSE
└── README.md
```

## 插件列表

| 插件 | 目录 | 说明 |
| --- | --- | --- |
| **Matrix Themes** | [`plugins/matrix-themes`](plugins/matrix-themes) | 黑客帝国主题合集（8 套 Dark / Light 配色 + 动态 SVG 数字雨壁纸） |

## 校验与安装

```bash
# 校验插件（严格模式）
agy plugin validate --strict ./plugins/matrix-themes

# 安装或更新到本地 Antigravity
agy plugin install ./plugins/matrix-themes
```

> 若终端 `PATH` 中未包含 `agy`，可使用完整路径 `~/.gemini/bin/agy`。

## 新增插件

1. 在 `plugins/<plugin-name>/` 下创建 `plugin.json` 及对应组件目录（`skills/`、`agents/`、`rules/`、`themes/`、`assets/` 等）。
2. 运行 `agy plugin validate --strict ./plugins/<plugin-name>` 确保无错误和警告。
3. 在上方插件列表中补充条目并提交。

## License

[MIT](LICENSE)
