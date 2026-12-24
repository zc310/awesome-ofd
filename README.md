# Awesome OFD [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 精选的 OFD（开放版式文档）库、工具与资源。

OFD 是中国的电子文件版式标准（[GB/T 33190-2016](https://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=33D6DA6D2B5EDB896F4A2B75D22C4970)），广泛用于电子发票、电子证照与电子档案。

## Contents

- [规范与文档](#规范与文档)
- [Go](#go)
- [Rust](#rust)
- [Python](#python)
- [Java](#java)
- [C++](#c)
- [.NET](#net)
- [JavaScript](#javascript)
- [Pascal](#pascal)
- [Dart](#dart)
- [非开源库与工具](#非开源库与工具)

## 规范与文档

- [GB/T 33190-2016 电子文件存储与交换格式 版式文档](https://openstd.samr.gov.cn/bzgk/gb/newGbInfo?hcno=33D6DA6D2B5EDB896F4A2B75D22C4970) - OFD 国家标准正文。
- [ofd-benchmark](https://github.com/zc310/ofd-benchmark) - 各语言 OFD 库的能力对比与基准测试。
- [OFD → PDF 对比测试](https://github.com/zc310/ofd-benchmark/blob/main/docs/ofd-to-pdf.md) - 转换耗时、CPU、内存、输出大小、视觉还原度与文本提取对比。
- [OFD → PNG 对比测试](https://github.com/zc310/ofd-benchmark/blob/main/docs/ofd-to-png.md) - 原生 200 DPI 图片导出的性能与视觉还原度对比。
- [OFD → SVG 对比测试](https://github.com/zc310/ofd-benchmark/blob/main/docs/ofd-to-svg.md) - 原生逐页 SVG 导出的性能与还原度对比，按 200 DPI 栅格化后评估画质。
- [PDF → OFD 对比测试](https://github.com/zc310/ofd-benchmark/blob/main/docs/pdf-to-ofd.md) - 转换性能、输出大小、回环还原度与文本保留对比。

## Go

- [go-zc310](https://github.com/zc310/ofd) - 支持预览、发票处理、PDF 转 OFD、签章及 SVG、Markdown、HTML 导出。
- [go-ofd](https://github.com/ppxz2014/go-ofd) - 轻量 OFD 解析与签章库。
- [go-ofdgo](https://github.com/xiaoqidun/ofdgo) - 支持预览、格式转换、签章与文档修改，附带可视化编辑器。
- [leijacob-ofd](https://gitee.com/leijacob/ofd) - 支持解析、PDF 转 OFD、生成、签章与修改。
- [ofd-go](https://github.com/itlabers/ofd-go) - 轻量 OFD 解析与签章库。
- [owl](https://github.com/3th1nk/owl) - 纯 Go 多格式文档解析库，支持 OFD 文本、图片与表格提取及 Markdown、HTML、JSON、PDF 导出；不提供 OFD 原生页面渲染。
- [pdf-to-ofd](https://github.com/huanxiang666/pdf-to-ofd) - 图片型 PDF 转 OFD 工具，部分 PDF 文件可能转换失败。
- [signer-tools](https://gitee.com/leijacob/signer-tools) - OFD 签名与盖章工具集。

## Rust

- [easyofd-rust](https://github.com/easy-4-rust/easyofd-rust) - 支持生成、签章及 PDF、Markdown 导出；PDF 转 OFD 存在空页、字体与版面兼容性限制，图片导出为经 PDF 中转的 144 DPI 接口。
- [easy_print](https://github.com/qzue/easy_print) - 发票打印工具，支持 OFD 转 PDF、矢量渲染与印章烘焙。
- [fapiao-print](https://github.com/erma0/fapiao-print) - 发票 OFD 预览与打印工具，支持 PDF、SVG 导出。
- [ibis-office](https://github.com/ibisjp/ibis-office) - Rust 办公套件，包含 OFD 解析模块，采用 AGPL-3.0 或商业许可证。
- [jian-yue](https://github.com/lapin2024/jian-yue) - 支持预览、可视化编辑与文本提取，部分支持 PDF 转 OFD、签章与文档修改。
- [linuxdeepin-rofd](https://github.com/linuxdeepin/rofd) - 支持 OFD 解析、渲染与图片导出，采用 LGPL-2.1 许可证。
- [ofdbox-rust](https://github.com/ofdbox/ofdbox) - OFD 工具箱，支持 OFD 与 PDF、PNG 转换及 GM/T 0099 签章验签。
- [ofdbox-folio](https://github.com/ofdbox/ofdbox-folio) - 多格式文档引擎，支持 OFD 解析、生成及 PDF、PNG 导出；无内嵌字体时需提供字体。
- [ofd-rs](https://github.com/YeaLooooo/ofd-rs) - 将图片生成为 OFD 文档的工具。
- [ofd-utility](https://github.com/ofd-utility/ofd-utility) - 支持 OFD 解析、图片导出与验签。
- [ofd-viewer](https://github.com/shaoyi1998/ofd-viewer) - OFD 查看器，支持 PDF、TXT 导出。
- [ofdmanager](https://github.com/feuvan/ofdmanager) - 支持 OFD 渲染与图片导出。
- [ofdsdk](https://github.com/KaiserY/ofdsdk) - 基础 OFD 解析 SDK。
- [ofdrw-rs](https://github.com/lihongjie0209/ofdrw-rs) - Rust OFD 文档库，支持 PDF、PNG、SVG 导出与文本提取，提供 Go、Python、Node.js 绑定。
- [oread](https://github.com/yaoyue123/oread) - 基于 Rust、WinUI 3 与 PDFium 的 Windows OFD、CAJ、PDF 阅读器，支持转换、检索与打印；OFD 经 PDF 中转后可高亮、删页与旋转，保存为 PDF 副本。
- [rofd](https://github.com/office-rs/rofd) - 支持 OFD 渲染与文档修改，部分支持图片导出。
- [rs_ofd](https://github.com/geniusnut/rs_ofd) - 支持 OFD 解析与图片导出。
- [sOFD](https://github.com/emfox/sOFD) - 原名 SteleOFD，支持 OFD 阅读、渲染、PDF、PNG、SVG 导出及签章验签；[2026-11-27 测试版本](https://github.com/zc310/ofd-benchmark/blob/ede6f70dbad09439f5f813c839a9c1354c1369d3/docs/ofd-to-pdf.md)的 PDF 输出不含可提取文本。
- [vofdreader](https://github.com/btstream/vofdreader) - 基于 Rust 与 GPUI 的 OFD 阅读器，支持全文检索、文本选择、打印及 PDF、SVG、图片导出；显示签章外观但不验签，采用 GPL-3.0-or-later 许可证。

## Python

- [easyofd](https://pypi.org/project/easyofd/) - 发票 OFD 渲染与预览库，支持 PDF 与 OFD 互转；[2026-11-27 测试版本](https://github.com/zc310/ofd-benchmark/blob/ede6f70dbad09439f5f813c839a9c1354c1369d3/docs/ofd-to-pdf.md)可导出含文本的 PDF，部分文件存在兼容性问题。
- [fapiao-ofd2pdf](https://github.com/seawander/fapiao-ofd2pdf) - 发票 OFD 转 PDF 工具。
- [invoice_cn_ce](https://github.com/giwu-lab/invoice_cn_ce) - 财务票据解析服务，支持 OFD、XML 全电发票字段与商品明细提取，提供 HTTP API 与 Python 库。
- [ofd-parser](https://github.com/jyh2012/ofd-parser) - 支持 OFD 解析与预览。
- [ofd-reader (liumiaozhi)](https://github.com/liumiaozhi/ofd-reader) - Windows OFD 阅读与转换工具，支持多标签、文本选择及 Word 导出；PDF 导出为图片，不含可检索文本。
- [ofd2img](https://pypi.org/project/ofd2img/) - OFD 转图片工具。
- [ofd2pdf](https://github.com/jsyzdej/ofd2pdf) - 基于图片渲染的 OFD 转 PDF 工具，输出不含可提取文本。
- [ofdreader](https://pypi.org/project/ofdreader/) - 支持解析、生成及 PDF、TXT 导出，适用于文本提取。
- [OFDtoPDF](https://github.com/njuzzy1979/OFDtoPDF) - 轻量 OFD 转 PDF 工具。
- [OfficeMaster](https://github.com/Chingliu/OfficeMaster_document_convert_system) - 办公文档转换系统，支持 OFD 生成与 PDF 转 OFD。
- [pdf2ofd](https://github.com/wanglrebe/pdf2ofd) - PDF 转 OFD 工具。
- [swingmonkey-ofd2pdf](https://github.com/swingmonkey/ofd2pdf) - 发票 OFD 转 PDF 工具，支持可插拔后端。
- [ofdkit](https://github.com/Edgar-311/ofdkit) - 基于 Python 标准库的发票工具，支持文本提取、发票字段 JSON 与批量 CSV 查重。
- [ce-conversion-engine](https://github.com/ThePandaQ/ce-conversion-engine) - 文档转换引擎，支持 OFD、PDF 转换、文本提取与生成，采用 AGPL-3.0 许可证。
- [ofd-to-pdf (campfire)](https://github.com/campfire-code/ofd-to-pdf) - Python 发票 OFD 转 PDF 工具。
- [win-doc-converter](https://github.com/yefd/win-doc-converter) - 基于数科、WPS DLL 封装的 Windows OFD 转 PDF 工具。
- [xiaohuangOFD](https://github.com/MrY551/xiaohuangOFD) - Python OFD 阅读与编辑工具，提供桌面、网页与命令行界面，支持打印及 PDF、SVG、图片导出，采用要求保留作者署名的自定义许可证。

## Java

- [adouOFD](https://github.com/Zzuser/adouOFD) - 基于 Java ofdrw 与 Electron 的 Windows 阅读工具，支持 OFD 与 PDF 互转、检索、打印、合并与拆分。
- [easyofd-java](https://github.com/11627685/easyofd-java) - 支持 OFD 生成与签章。
- [fuyue-convert](https://github.com/wmforever/fuyue-convert) - 文档转换工具箱，支持图片、PDF、TXT 导出与签章。
- [JIMU-ConvertPreview](https://github.com/zhangzhen1979/JIMU-ConvertPreview) - 积木报表预览插件，支持 OFD 生成与 PDF 转 OFD。
- [kkFileView](https://github.com/kekingcn/kkFileView) - 在线文件预览服务，支持发票 OFD。
- [kkfileviewxg](https://github.com/gaoxingzaq/kkfileviewxg) - kkFileView 的 OFD、SVG 支持分支。
- [ofd-analyze](https://github.com/cooker/ofd-analyze) - OFD 发票解析与识别工具。
- [ofd-parser-tika](https://github.com/ryecrow/ofd-parser) - Apache Tika 的 OFD 解析插件，用于文本提取与全文检索。
- [ofd-server](https://github.com/maczh/ofd-server) - OFD 处理服务，支持 PDF 转 OFD、生成、签章与修改。
- [ofdToPdf](https://github.com/thebigboy/ofdToPdf) - OFD 转 PDF 工具。
- [DocPaw-OFDH](https://github.com/bushizhuan/DocPaw-OFDH) - 医疗 OFD-H 生成与校验工具，支持 PDF 转 OFD、SM2 签章封装与元数据写入。
- [ofdbox](https://gitee.com/bookhhu/ofdbox) - 支持 OFD 解析与图片导出。
- [ofdbox-viewer](https://github.com/jiayao-zhang/ofdbox-viewer) - 浏览器端 OFD 预览工具。
- [ofdrw](https://github.com/ofdrw/ofdrw) - 支持 OFD 生成、解析、格式转换、签章与加密；PDF 转 OFD 需引入 `zip4j`，2.5.4 版测试中文本保留因文件而异。

## C++

- [docwriter](https://github.com/isee15/docwriter) - OFD 文档生成工具。
- [libofd](https://github.com/uukuguy/libofd) - 支持 OFD 解析、生成、PDF 转 OFD 与文档修改。
- [ofdEditor](https://github.com/mcoder2014/ofdEditor) - Qt 桌面 OFD 查看器与编辑器，支持文档生成。
- [OFDEditor](https://github.com/KikyoShaw/OFDEditor) - Qt 桌面 OFD 编辑器，支持文档生成与修改。
- [ofdpdfsigner](https://github.com/fanzizheng/ofdpdfsigner) - 签名与验签工具，支持 PDF、SVG 导出及 PDF 转 OFD，采用 BSL-1.1 许可证。
- [ofdReader](https://github.com/Micats/ofdReader) - 支持 OFD 渲染与图片导出，部分支持签章。
- [OfdiumEx](https://github.com/roy19831015/OfdiumEx) - 支持 OFD 渲染与图片导出。
- [papers-ofd](https://github.com/YangtseSu/papers-ofd) - GNOME Papers 的 OFD 后端，基于 rofd C ABI，支持打印为 PDF。
- [XilouReader](https://github.com/Chingliu/XilouReader) - 支持 OFD 预览、发票处理、生成、签章与 PDF 转 OFD。
- [XinYuReader](https://github.com/xycwr92xiao/OFD-Reader) - 基于 PDFium 的 OFD、PDF 阅读与处理工具，支持打印、验章、页面组织及 OFD 转 PDF，部分支持 PDF 转 OFD。
- [xilou_core](https://github.com/Chingliu/xilou_core) - ofdReader 系列核心库，支持 OFD 渲染与图片导出。
- [ZipViewer](https://github.com/CryFeiFei/ZipViewer) - 轻量 OFD 查看器。

## .NET

- [BootstrapBlazor.OfdReader](https://github.com/BootstrapBlazor/BootstrapBlazor.OfdReader) - 可嵌入 Blazor 项目的 OFD 预览控件。
- [NetOfd](https://github.com/sdhzth/ofdrwnet) - ofdrw 的跨平台 .NET 移植，支持 OFD 读写、渲染、文本提取、签章、加密与 OFD-A 归档；基准所测版本的 PDF 输出不含可提取文本。自有代码采用 MIT，移植代码采用 Apache-2.0。
- [OFDConverter](https://github.com/wukonggo/OFDConverter) - PDF 转 OFD 工具。
- [Ofd2Pdf](https://github.com/taurusxin/Ofd2Pdf) - OFD 转 PDF 工具。
- [ofd2pdf](https://github.com/lanbo0829/ofd2pdf) - OFD 转 PDF 工具。
- [OfdViewer](https://github.com/LvYueMing/OfdViewer) - OFD 查看器，支持文档生成，部分支持签章。
- [ofdparser](https://github.com/wangyi160/ofdparser) - 基础 OFD 解析库。
- [ofdrw-net](https://github.com/lllooollpp/ofdrw-net) - ofdrw.net 分支，支持签章，未明确开源许可证。
- [ofdrw.net](https://github.com/whynpc9/ofdrw.net) - .NET 版 ofdrw，支持多格式导出、OFD 生成、PDF 转 OFD 与文档修改。
- [XiaoFeng.Ofd](https://github.com/zhuovi/XiaoFeng.Ofd) - 支持 OFD 生成与签章。

## JavaScript

- [bestofdview](https://github.com/besthqs/bestofdview) - OFD 查看器，支持签章。
- [caoye-ofd](https://github.com/AndyChao1024/caoye-ofd) - 浏览器端 OFD 预览组件，支持打印、签章外观显示及将档号章作为注释图片写入 OFD。
- [imageConversion](https://github.com/Gary-zy/imageConversion) - OFD、图片与 PDF 转换工具，部分支持验签。
- [jit-viewer-sdk](https://github.com/Drexr9558/jit-viewer-sdk) - 商业级 OFD 查看 SDK。
- [jsOFD](https://github.com/Hufe921/jsOFD) - 基于 PDF.js 的浏览器端 PDF 转 OFD 工具；不转换注解、渐变、图案、Type3 字体与裁剪，Node.js 22 以下需补充 `process.getBuiltinModule`。
- [local-doc-viewer](https://github.com/LocalDoc-Viewer/local-doc-viewer) - 基于 Tauri 的桌面文档阅读器，支持 OFD，采用 AGPL-3.0 许可证。
- [ofd-lzy](https://github.com/Yusuf-dz/ofd-lzy) - 浏览器 OFD 查看器，支持验签、发票提取与批注，采用 BUSL-1.1 许可证。
- [liteofd](https://github.com/SignitDoc/liteofd) - 支持 OFD 预览、验签与 HTML 输出。
- [ofd-core](https://github.com/LaoJia803/ofd-core) - 基于 SVG 的浏览器 OFD 阅读引擎，支持 PDF、SVG 导出、SM2 验签与全文检索，部分支持 PDF 转 OFD。
- [ofd-online](https://github.com/betgo/ofd-online) - 在线 OFD 预览工具，支持 SVG 导出。
- [ofd-reader](https://github.com/Maple-pro/ofd-reader) - TypeScript 浏览器 OFD 阅读器，支持 Canvas 预览与图片导出。
- [ofd-to-pdf](https://www.npmjs.com/package/@miconvert/ofd-to-pdf) - 浏览器与 Node.js 端 OFD 转 PDF 工具，支持发票。
- [ofd.js](https://github.com/DLTech21/ofd.js) - 支持 OFD 预览与 HTML 输出，部分支持验签。
- [ofd.js-js-nuxt](https://github.com/astonmario/ofd.js-js-nuxt) - 基于 Nuxt 的 ofd.js 服务端渲染版本，部分支持验签。
- [ofd.js (LaanChae)](https://github.com/LaanChae/ofd.js) - 采用 PDF.js 界面的 OFD 阅读器，支持 GM/T 0099 加解密、PDF 与 OFD 互转及签章验签。
- [OFDee](https://github.com/gityongzhong/OFDee) - 基于 Tauri 与自研内核的桌面 OFD 阅读器，支持 PNG 与图片型 PDF 导出。
- [quirekit](https://github.com/quirekit/quirekit) - 浏览器端文档编辑生态，提供 OFD 读写、生成、验签与编辑；PDF/OFD 转换、Word 导出、归档及 OFD 编辑器等组件按商业许可提供。
- [ofd_editor_frontend](https://github.com/LamplightShadow/ofd_editor_frontend) - 带可视化编辑器的 OFD 前端项目，支持文档生成与修改。
- [ofdjs](https://github.com/isee15/ofdjs) - 基于 Canvas 的浏览器 OFD 预览库，不直接生成 HTML DOM 或 SVG。
- [ofdjs-viewer](https://github.com/Atw-Lee/ofdjs-viewer) - 基于 ofdjs 的 OFD 查看器，支持文本提取。
- [ofdviewer](https://github.com/xxss0903/ofdviewer) - 纯前端 OFD 查看器。
- [ofdh5](https://github.com/iwlking/ofdh5) - 基于 Canvas 的移动端 OFD 预览工具。
- [ofd-to-pdf (campfire)](https://github.com/campfire-code/ofd-to-pdf) - JavaScript OFD 转 PDF 工具。
- [ofdrw-viewer](https://github.com/ofdrw/ofdrw-viewer) - ofdrw 的浏览器 OFD 查看器，支持打印与全文检索。
- [DocPaw-Reader](https://github.com/bushizhuan/DocPaw-Reader) - OFD/H 浏览器阅读器，支持检索、TXT、PNG 导出与打印。
- [file-viewer](https://github.com/flyfish-dev/file-viewer) - 多格式浏览器预览工具，支持 OFD 与 HTML 输出。
- [ofdview](https://github.com/moxudocs/ofdview) - 基于 USDOC WASM 的浏览器 OFD 阅读器，支持验签与发票预览。
- [OFDView](https://github.com/guinanlin/OFDView) - 支持 OFD 预览与 HTML 输出。
- [piaopinpin](https://github.com/qq87636108/piaopinpin) - 发票 OFD 解析与预览工具。
- [webofd](https://github.com/zsc347/webofd) - 在线 OFD 预览工具。
- [ycsx-ofd.js](https://github.com/ycsx/ofd.js) - 浏览器 OFD 解析与渲染库，支持 DOM 页面输出、缩放与 JBIG2 图像。

## Pascal

- [tinyofd](https://github.com/miemiekurisu/tinyofd) - 轻量 OFD 查看器，支持文本提取，采用 PolyForm-NC 非商业许可证。

## Dart

- [odf-flutter](https://github.com/KongValley/odf-flutter) - 纯 Dart / Flutter 实现的 Windows OFD 阅读器，支持矢量渲染、全文检索与签章信息展示，未明确开源许可证。

## 非开源库与工具

本分类收录未开放源码的 OFD 软件与服务；免费使用不等于开源，具体授权与收费以产品说明为准。

- [数科 OFD 阅读器](https://suwell.cn/product) - 支持 OFD、PDF 阅读、签名印章验证、批注与电子发票管理。
- [福昕 OFD 版式办公套件](https://www.fuxinsoft.cn/products) - OFD、PDF 版式文档处理软件，支持文档阅读、编辑、批注与电子签章。
- [OFD Reader（5AIBC）](https://www.5aibc.com/) - OFD 阅读器，提供免费下载；未找到明确的开源许可证。
- [友虹 OFD 在线阅读器](https://fp.scofd.com/) - 免费在线 OFD 阅读工具，支持浏览器及微信等环境；未找到明确的开源许可证。

## Contributing

欢迎补充与修正，请先阅读[贡献指南](CONTRIBUTING.md)。

## Footnotes

- 功能描述与兼容性说明参考各项目文档及 [ofd-benchmark 测试结果（2026-12-23 快照）](https://github.com/zc310/ofd-benchmark/blob/759a713fef556f605be8c35aa8f4d1def0b03818/docs/benchmark-results.yaml)；适用版本见快照中的 `benchmark_versions` 及同一提交的测试报告，历史测试另附日期与来源。单次测试结果不代表所有文档的兼容性，请以项目最新文档为准。
- 部分项目未明确开源许可证，或采用限制商业使用的许可证，使用前请核对其授权条款。
- 清单内容采用 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/)，代码仓库许可证见 [LICENSE](LICENSE)。
