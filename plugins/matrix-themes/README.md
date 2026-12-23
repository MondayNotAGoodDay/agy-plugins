# Matrix Themes

The Matrix（黑客帝国）主题合集，提供 8 套 Dark / Construct Light 配色与动态 SVG 数字雨壁纸（覆盖 `home`、`chat`、`chatColumn`）。

## 包含主题

| 名称 (`label`) | ID (`id`) | 模式 (`mode`) | 壁纸 |
| --- | --- | --- | --- |
| Matrix Cinema | `matrix-cinema-dark` | `dark` | `home`, `chat`, `chatColumn` |
| Matrix Cinema | `matrix-cinema-light` | `light` | `home`, `chat`, `chatColumn` |
| Matrix Classic | `matrix-classic-dark` | `dark` | `home`, `chat`, `chatColumn` |
| Matrix Classic | `matrix-classic-light` | `light` | `home`, `chat`, `chatColumn` |
| Matrix Zen | `matrix-zen-dark` | `dark` | `home`, `chat`, `chatColumn` |
| Matrix Zen | `matrix-zen-light` | `light` | `home`, `chat`, `chatColumn` |
| Matrix Red/Blue Pill | `matrix-pills-dark` | `dark` | `home`, `chat`, `chatColumn` |
| Matrix Zion CRT | `matrix-zion-dark` | `dark` | `home`, `chat`, `chatColumn` |

## 校验与安装

```bash
# 校验插件
agy plugin validate --strict ./plugins/matrix-themes

# 安装或更新到本地 Antigravity
agy plugin install ./plugins/matrix-themes
```

> 若终端 `PATH` 中未包含 `agy`，可使用 `~/.gemini/bin/agy`。

## 使用方式

安装完成后，在 Antigravity 中：

1. 打开 **Matrix Themes** 插件详情页，在 **Themes** 下点击对应主题卡片的 **Apply**。
2. 也可以随时在 **Settings > Appearance > Preset** 中切换主题或恢复为 `Default`。
