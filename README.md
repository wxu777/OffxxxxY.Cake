# OffxxxxY.Cake 静态图片展示页

这是一个没有后端、没有登录和交易功能、可直接部署到 GitHub Pages 的静态网页。

## 展示规则

- 分类按钮顺序：热销款、简约款、女士款、男士款、纪念日款。
- 热销款每组展示 2 张图片，上下排列。
- 其他四个分类每组展示 4 张图片，四宫格排列。
- 图片不足一组时，剩余位置自动显示带 `OffxxxxY.Cake` 标签的空白占位图。
- 底部按钮为 `《上一组》` 和 `《下一组》`。

## 目录和命名

```text
index.html
cake-files-rexiao/
├── 热销001-0.jpg
└── 热销001-1.jpg
cake-files-jianyue/
├── 简约001.jpg
├── 简约002.jpg
├── 简约003.jpg
└── 简约004.jpg
cake-files-nv/
└── 女士001.jpg
cake-files-nan/
└── 男士001.jpg
cake-files-jinianri/
└── 纪念日001.jpg
```

热销款按“组编号-图片编号”命名，例如：

```text
热销001-0.jpg
热销001-1.jpg
热销002-0.jpg
热销002-1.jpg
```

其他分类按连续编号命名，例如简约款第 5 到第 8 张图片会组成第二组：

```text
简约005.jpg
简约006.jpg
简约007.jpg
简约008.jpg
```

## 增加图片

GitHub Pages 是静态网页，浏览器不能自动读取文件夹目录，因此增加图片后要同步修改 `index.html` 中的 `catalog` 配置：

- 热销款增加一组时，把 `groupCount` 加 1，并上传新的 `热销002-0.jpg`、`热销002-1.jpg` 等文件。
- 其他分类增加图片时，把对应的 `imageCount` 加上新增数量。

例如简约款有 5 张图片：

```js
imageCount: 5
```

第二组会显示第 5 张图片，并自动用 3 张 `OffxxxxY.Cake` 占位图补齐四宫格。

## 部署到 GitHub Pages

1. 将 `index.html` 和 5 个分类文件夹上传到 GitHub 仓库根目录。
2. 打开仓库的 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. 选择 `main` 分支和 `/ (root)` 文件夹并保存。
5. 等待 GitHub Pages 完成部署。
