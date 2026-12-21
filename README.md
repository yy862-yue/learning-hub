# 90 Days English

一个面向 Android Chrome 的轻量 PWA：中级英语、每天约 30 分钟。

## 文件
- `index.html`：应用界面与功能
- `manifest.json`：安装信息
- `sw.js`：离线缓存
- `icons/`：应用图标

## 免费部署到 GitHub Pages
1. 登录 GitHub，创建一个新的 Public repository，例如 `90-days-english`。
2. 将本文件夹内的所有文件和 `icons` 文件夹上传到仓库根目录（不要只上传 ZIP）。
3. 打开仓库 Settings → Pages。
4. 在 Build and deployment 中选择 Deploy from a branch；Branch 选 `main`，目录选 `/ (root)`，保存。
5. 等待 GitHub Pages 发布，打开页面给出的 HTTPS 地址。

## Android Chrome 安装
1. 用 Chrome 打开 GitHub Pages 的 HTTPS 地址。
2. 点右上角 ⋮，选择“安装应用”或“添加到主屏幕”。
3. 安装后可从桌面启动。首次联网打开一次，等待离线缓存完成，之后可离线访问。

## 数据说明
打卡、词汇和笔记保存在当前浏览器的 localStorage。进入“数据备份”定期导出 JSON。换手机或清除网站数据前，先导出；新设备打开应用后导入 JSON。
