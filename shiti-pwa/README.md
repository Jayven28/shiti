# 拾题 · 我的错题库

## GitHub Pages 部署（无需 Android Studio）
1. 登录 github.com，新建公开仓库，例如 shiti。不要上传任何个人错题备份。
2. 解压项目 ZIP，将里面所有文件上传至仓库根目录（index.html 必须在根目录）。提交到 main 分支。
3. 仓库 Settings → Pages → Build and deployment → Source 选择 Deploy from a branch，选择 main / (root)，Save。
4. 等待 Pages 显示发布网址，通常为 https://你的用户名.github.io/shiti/ 。用安卓 Chrome 打开实际网址。
5. 等待页面加载，刷新一次，Chrome 菜单 → 安装应用 / 添加到主屏幕。关闭网络后重新打开测试。

## 数据
错题、图片、复习记录存储在当前浏览器和站点的 IndexedDB。图片压缩为最长边 1800 像素 JPEG。无账号、无服务器上传、无自动跨设备同步。设置页导出 JSON，导入会替换现有记录。清理站点数据、换网址或卸载时可能丢失数据，务必备份。旧版 HTML 数据不会自动迁移。

## 本地开发
在项目目录执行 python -m http.server 8000，打开 http://localhost:8000。不要直接双击 HTML 测试 PWA；Service Worker 需要 HTTPS 或 localhost。修改静态资源时更新 sw.js 的 CACHE 版本，重新打开应用以获取更新。
