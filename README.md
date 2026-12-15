# QR Vector Studio｜二维码矢量工坊

一个纯前端二维码识别与矢量重建工具。上传普通二维码图片，提取内容后重新编码为标准二维码矩阵，并导出 SVG、EPS 或通过浏览器打印保存为 PDF。

## 功能

- 上传 PNG / JPG / WEBP / GIF 图片并尝试识别二维码
- 手动编辑识别内容，或直接输入文本 / URL
- 新增原图外观矢量描摹：适配圆角二维码模块、中心 Logo 等装饰样式，输出透明背景 SVG（白底深色图案效果最佳）
- 可选择二维码容错等级（L / M / Q / H）
- 生成矢量 SVG，支持 EPS（PostScript）导出
- 提供打印对话框，可保存为 PDF
- 响应式界面，适配桌面与移动设备
- 图片识别与二维码生成均在浏览器本地完成，不会上传服务器

## 使用

直接用浏览器打开 `index.html`，或通过 GitHub Pages 发布。

## 技术说明与限制

标准重建模式采用“解码内容 → 重新编码”，不保证原始模块布局一致。新增的“保留原图外观并矢量化”模式则对上传图片中的深色图案做轮廓描摹，不依赖二维码解码，可保留圆角模块和中心 Logo 的外观；它是图像轮廓矢量化，不保证输出仍可扫码，建议上传单独的白底深色二维码原图，并在使用前实际扫码验证。因此重建后的二维码可能与原码的版本、掩模、纠错等级、模块排布或视觉样式不同。请在使用前重新扫码验证。

微信小程序码、抖音码等专用码可能采用非标准结构、特殊编码或访问限制，通用二维码解码器不保证能够识别，也不保证重建后仍保留原平台的跳转行为。若图片无法解码，可尝试手动输入其实际内容（前提是你已知内容）。

## 依赖

- [jsQR](https://github.com/cozmo/jsQR)：浏览器端二维码识别
- [node-qrcode](https://github.com/soldair/node-qrcode)：二维码矩阵生成

依赖通过 CDN 加载，首次使用需要网络连接。


## PhoenixQR 原图模块提取引擎（已加入子模块）

本仓库通过 Git 子模块固定引用上游 PhoenixQR，不复制或改写其识别算法。PhoenixQR 从图像检测 QR 区域、透视校正并提取原图 cell/module matrix；可叠加显示并逐格手动修正。它不是“只解码内容再重新生成”。

上游： https://github.com/Yamonov/PhoenixQR  
固定版本：`d3a3d0b0d99b298f7c194d2be695514c816c8e62`  
许可证：Apache-2.0（上游 LICENSE 与第三方 notices 随子模块提供）。

### Windows 本地启动（必须递归克隆）

```powershell
git clone --recurse-submodules https://github.com/qq2580qmp-crypto/qr-code-tool.git
cd qr-code-tool\phoenixqr\docs
py -m http.server 8000
```

浏览器打开 `http://127.0.0.1:8000/`。把二维码原图拖入页面，在透视校正预览上检查格子叠加层，可点击/拖动修正后导出 SVG、PDF、EPS、PNG 或 TIFF。

如果之前已克隆主仓库，更新子模块：

```powershell
git pull
git submodule update --init --recursive
```

**重要边界：** PhoenixQR 输出的是从图像采样得到的 QR 模块矩阵；它不保证逐像素还原圆角模块、中心 Logo 或装饰性图案。微信圆角模块的外观描摹需要独立图像轮廓层。导出后仍需实际扫码验证。
