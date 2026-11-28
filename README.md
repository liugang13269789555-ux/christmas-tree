# 🎄 christmas-tree — Grand Luxury Tree v17.6.5

单文件 HTML 版「圣诞树」：Three.js 粒子圣诞树 + MediaPipe Hands 手势控制，全部逻辑集中在 `index.html` 一个文件里，双击即可运行，也可直接托管到 GitHub Pages。

## 在线访问

- GitHub Pages（启用后）：https://liugang13269789555-ux.github.io/christmas-tree/
- 免部署直看（htmlpreview 渲染仓库里的 HTML）：
  https://htmlpreview.github.io/?https://raw.githubusercontent.com/liugang13269789555-ux/christmas-tree/main/index.html

## 本地运行

直接双击 `index.html`，或在项目目录执行：

```bash
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

手势控制需要浏览器授予摄像头权限；用 `http://localhost` 或 HTTPS 访问才能拿到摄像头。

## 部署说明

`.github/workflows/pages.yml` 已就绪：

1. 仓库 Settings → Pages → Build and deployment → Source 选择 **GitHub Actions**（一次性操作）；
2. 之后每次 push 到 `main` 都会自动构建并发布到 Pages；
3. 也可在 Actions 页手动 Run workflow 触发。

## 来源

- 原始工程：[Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)（Three.js + MediaPipe Hands，v17.6.5）
- 本仓库仅做单文件化与 Pages 自动化部署。
