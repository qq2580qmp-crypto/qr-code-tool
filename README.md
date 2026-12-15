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


## 精确原图模块提取：PhoenixQR 引擎

当前 QR Vector Studio 的普通重建功能会重新编码内容，不能作为原图模块一致性的证明。需要从图片提取原始模块矩阵时，推荐先使用独立开源项目 [PhoenixQR](https://github.com/Yamonov/PhoenixQR)。

PhoenixQR 的实现特点：
- 使用 OpenCV QRCodeDetector、浏览器 BarcodeDetector 和 jsQR 组合检测二维码区域；
- 对图像进行透视校正，再从校正图提取模块矩阵；
- 在校正预览上叠加模块，可逐格点击或拖动修正；
- 支持 TIFF、PNG、SVG、PDF、EPS 导出。

### Windows 本地运行 PhoenixQR

1. 下载 [PhoenixQR ZIP](https://github.com/Yamonov/PhoenixQR/archive/refs/heads/main.zip) 并解压。
2. 在解压目录中进入 `docs` 文件夹。
3. 在文件夹地址栏输入 `cmd` 并回车，打开命令提示符。
4. 执行：

```powershell
py -m http.server 8000
```

5. 浏览器打开 `http://127.0.0.1:8000/`，把二维码图片拖进去。
6. 在校正预览中检查并按需手动修正模块，再导出 SVG/PDF/EPS。

注意：不要双击 `index.html` 直接打开；WebAssembly 需要通过本地 HTTP 服务运行。

### 授权与边界

PhoenixQR 使用 Apache-2.0 许可证。本仓库目前提供引擎来源和独立运行说明；尚未将 PhoenixQR 的完整源码与 OpenCV WebAssembly 二进制合并进本项目。微信圆角模块、中心 Logo 的原始外观仍需图像轮廓层单独处理；标准模块矩阵重建不等于复刻圆角轮廓。请对导出结果重新扫码验证。
