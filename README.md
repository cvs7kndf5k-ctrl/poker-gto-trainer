# GTO 德州扑克专项训练

纯前端单机 PWA，支持移动端、错题本、本地统计和离线缓存。

## 本地运行

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

手机和电脑在同一网络时访问电脑的局域网地址即可。iPhone 添加到主屏幕后，会以独立窗口打开。

## 部署

把整个 `poker-gto-trainer` 目录上传到任意静态网站托管平台即可，例如 GitHub Pages、Vercel、Netlify 或 Cloudflare Pages。

部署后用 iPhone Safari 打开公网地址，点分享按钮，选择“添加到主屏幕”。第一次打开完成缓存后，后续可以离线进入训练器。
