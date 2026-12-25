# Astrology-Pro-Douyin

Astrology Pro 抖音小站适配版，免费使用。原 [Astrology-Pro](https://github.com/viplee110/Astrology-Pro) 计算引擎与专业排盘功能保留，此独立仓库提供小站版对应源码。

- 本命、行运、返照、关系盘、长期结构；行星、古典虚点、小行星、恒星、相位和宫位等分类文字数据。
- 输入为通用日期、时间、地点，计算在本地完成，不保存或上传用户输入。
- 小站界面按类别分页显示文字，支持手机截图与相册文字识别；此版未提供原生剪贴板或 MD 文件下载。
- 源码包中 `canvas-project` 为适配版，`corresponding-source` 为 Swiss Ephemeris WASM 及精确数据的对应上游源码、构建脚本和许可。原始 WASM 与星历数据保持不变。

## 下载与构建

[下载最新修复版对应源码](./astrology-pro-douyin-native-audio-touch-fix-corresponding-source.zip)（ZIP）。修复正文底部裁切，品牌水印移至底部正中，避开宿主喇叭；原创轻音乐《静谧星图》使用官方 H5 Audio 播放包内 44.1 kHz 128 kbps MP3，使用宿主右下角音乐开关。扩大日期调整按钮并放入安全区。保留完整计算与导出数据。历史版本：[首次发布源码](./astrology-pro-douyin-corresponding-source.zip)、[分页与音乐初版修复源码](./astrology-pro-douyin-pagination-audio-fix-corresponding-source.zip)。解压后，在 canvas-project 中按抖音小站官方 SDK 3.0.0 模板补入官方 `douyin-interact-bridge-sdk.js`，使用官方 CLI 1.3.1 运行 `check canvas-project --platform mobile` 和 `pack`。官方 SDK 从抖音小站 SDK 与 CLI 页面获取，本仓库不对官方 SDK 授予额外许可。Swiss Ephemeris 的上游精确构建命令及人类可读源码见对应源码目录的 SOURCE-README.md；未声称精确编译器版本复现。

项目采用 AGPL-3.0-or-later，第三方组件遵循各自许可证。保留署名和完整许可。免费提供对应源码，不授予额外的专有或商业许可。仅供学习、研究及娱乐。

原项目、原部署和历史代码保持不变。
