# 蛋糕静态图片展示页

这是一个不需要后端、没有登录和交易功能、可直接部署到 GitHub Pages 的静态网页。

## 上传后的目录结构

`index.html` 和 5 个分类文件夹放在 GitHub 仓库根目录：

```text
index.html
cake-files-rexiao/
├── 热销001.jpg
└── 热销002.jpg
cake-files-jianyue/
└── 简约001.jpg
cake-files-nv/
└── 女士001.jpg
cake-files-nan/
└── 男士001.jpg
cake-files-jinianri/
└── 纪念日001.jpg
```

当前页面分类顺序为：热销款、简约款、女士款、男士款、纪念日款。

## 图片命名规则

图片按照三位编号命名，例如：`热销001.jpg`、`热销002.jpg`、`热销003.jpg`。不同分类使用各自文件夹中的对应前缀。

GitHub Pages 是静态网页，浏览器不能自动读取文件夹里有多少张图片。因此，增加图片时需要同步修改 `index.html` 中的 `const catalog = [` 配置里的 `count`：

```js
{ label: "热销款", folder: "cake-files-rexiao", prefix: "热销", count: 3, extension: "jpg" }
```

上例表示热销文件夹中有 `热销001.jpg` 到 `热销003.jpg` 三张图片。当前页面显示文字为“欢乐豆：999”，如需修改，搜索 `欢乐豆：999` 即可。

## 部署到 GitHub Pages

1. 将 `index.html` 和 5 个分类文件夹上传到 GitHub 仓库根目录。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. 选择 `main` 分支和 `/ (root)` 文件夹并保存。
5. 等待 GitHub Pages 完成部署，页面会生成一个可分享的链接。
