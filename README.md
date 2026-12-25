# Astrology-Pro-Douyin

Astrology Pro 抖音小站适配版，免费使用。原 [Astrology-Pro](https://github.com/viplee110/Astrology-Pro) 计算引擎与专业排盘功能保留，此独立仓库提供小站版对应源码。

- 本命、行运、返照、关系盘、长期结构；行星、古典虚点、小行星、恒星、相位和宫位等分类文字数据。
- 输入为通用日期、时间、地点，计算在本地完成，不保存或上传用户输入。
- 小站界面按类别分页显示文字，支持手机截图与相册文字识别；此版未提供原生剪贴板或 MD 文件下载。
- 源码包中 `canvas-project` 为适配版，`corresponding-source` 为 Swiss Ephemeris WASM 及精确数据的对应上游源码、构建脚本和许可。原始 WASM 与星历数据保持不变。

## 下载与构建

[下载修复版对应源码](./astrology-pro-douyin-pagination-audio-fix-corresponding-source.zip)（ZIP）。本版修复文字报告底部裁切，将品牌水印移至独立页脚右侧，保留底部留白，并加入可关闭的低音量原创轻音乐《静谧星图》循环（合成源码见 compose-focus-loop.py），不改排盘算法与数据。原 [0.0.2 对应源码](./astrology-pro-douyin-corresponding-source.zip) 仍保留。解压后，在 canvas-project 中按抖音小站官方 SDK 3.0.0 模板补入官方 `douyin-interact-bridge-sdk.js`，使用官方 CLI 1.3.1 运行 `check canvas-project --platform mobile` 和 `pack`。官方 SDK 从抖音小站 SDK 与 CLI 页面获取，本仓库不对官方 SDK 授予额外许可。Swiss Ephemeris 的上游精确构建命令及人类可读源码见对应源码目录的 SOURCE-README.md；未声称精确编译器版本复现。

项目采用 AGPL-3.0-or-later，第三方组件遵循各自许可证。保留署名和完整许可。免费提供对应源码，不授予额外的专有或商业许可。仅供学习、研究及娱乐。

原项目、原部署和历史代码保持不变。
