# iOS 风格秒表

复刻 iOS 时钟 App 秒表页的单文件网页。黑底白字，内嵌 Apple 官方 SF Pro 字体，安卓手机也保持 iOS 字形。

![运行态](preview-run.png)

## 特性

- 百分秒显示 `00:00.00`，点击大数字或按 `M` 切换毫秒 `00:00.000`
- 内嵌 SF Pro Display Light/Regular（base64 woff2），开启 tabular-nums，跳秒不抖动
- 启动 / 停止 / 继续 / 计次 / 复位，计次自动标出最快（绿）与最慢（红）
- `requestAnimationFrame` 刷新，`performance.now()` 计时，切后台不丢时间
- 纯黑底、iOS 系统色（#30D158 / #FF453A）、安全区适配、运行时申请 Wake Lock

## 使用

直接用浏览器打开 `index.html`，或部署到任意静态托管服务。

## 快捷键

| 按键 | 功能 |
| --- | --- |
| 空格 / 回车 | 开始 / 暂停 |
| L | 计次 |
| R | 复位 |
| M | 切换百分秒 / 毫秒 |

## 说明

`index.html` 为单文件，字体已内嵌，无需联网加载任何外部资源。
