# SparkBox方寸之间同步器（AstroBox 插件）

本仓库为 **SparkBox（方寸之间）**（`com.lrc.sparkbox`）配套的 AstroBox V2 官方插件发布仓库。

- **插件名称**：SparkBox方寸之间同步器
- **插件 ID**：`com.lrc.sparkbox.companion`
- **当前版本**：`1.0.32`
- **API Level / WASI**：`api_level: 4` / `wasi_version: 3`
- **权限清单**：`device`、`interconnect`、`register_interconnect_recv`、`thirdpartyapp`、`dialog`、`clipboard`
- **主项目源码与说明**：<https://github.com/LR-C11/SparkBox>

## 主要功能

- 设备自动发现、多设备切换与手环端版本检测
- 电子书（TXT / EPUB / DOCX / MD / HTML）章节解析与分包同步
- 相册图片导入（需手环端 `1.0.68+`）：支持 JPG / 渐进 JPG / PNG（含 16 位与隔行）/ BMP / GIF，大图自动缩放压缩适配与高速防丢分片传输
- 腕上离线地图与路线规划（需手环端 `1.0.69+`）：免 Key 中国大陆直连高德/OSM 3×3/5×5 离线区域包同步、蓝牙瓦片/搜地/算路中转、多条备选路线规划并推至手表蓝线预览、收藏标点与 GPX 轨迹导入
- 便签、歌词长文、课表、打卡、票夹取件码、词卡、待办清单、弹幕、快捷生码与 TOTP 同步
- 实时天气 / 新闻 / 股市 / 汇率中转与 AI 助手联网、Skills 管理、本地备份恢复
- 远程翻页 / 媒体控制桥接转发

## 开源协议

本插件遵循 **PolyForm Noncommercial License 1.0.0**（详见 [LICENSE](./LICENSE)），仅限非商业用途。

`Required Notice: Copyright (c) 2026 SparkBox (LayerCraft, TXCN Studio, FATEX) (https://github.com/LR-C11/SparkBox)`
