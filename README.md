# Cake Atelier 蛋糕作品集

这是一个不需要后端、可直接部署到 GitHub Pages 的静态网页。

## 文件说明

- `index.html`：网页脚本，包含全部样式和切换逻辑。
- `cake-files/开心果.jpg`、`cake-files/咸法酪.jpg`：网页使用的两张蛋糕图片。

## 部署到 GitHub Pages

1. 新建一个 GitHub 仓库。
2. 将 `index.html` 上传到仓库根目录，并将整个 `cake-files` 文件夹一起上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. 选择 `main` 分支和 `/ (root)` 文件夹并保存。
6. 等待 GitHub Pages 完成部署，页面会生成一个可分享的链接。

## 修改蛋糕信息

打开 `index.html`，搜索 `const cakes = [`。每个 `{ ... }` 对象对应一款蛋糕，可以修改：

- `name`：名称
- `price`：价格，例如 `¥168 / 6寸`
- `description`：简介
- `ingredients`：材料构成
- `tags`：风味关键词
- `image`：图片文件名

图片文件名需要和 `cake-files` 文件夹中的实际文件名保持一致。
