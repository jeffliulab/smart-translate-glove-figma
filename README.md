# Smart Translate Glove · Figma 作品集

智能翻译手套 —— Figma 产品设计作品集展示页。

## 在线预览

启用 GitHub Pages 后可访问：
<https://jeffliulab.github.io/smart-translate-glove-figma/>

## 功能

- 6 张作品（由 Figma 导出的 PDF 渲染为 8000×3000 高清 WebP）
- 点击卡片打开 lightbox 大图预览
- **滚轮缩放**、**拖拽平移**、**双击切换 1×/2.5×**
- 键盘：`← →` 切图、`+ -` 缩放、`0` 复位、`Esc` 关闭
- 移动端支持双指捏合缩放

## 本地预览

在项目根目录运行一个静态服务器即可：

```bash
python3 -m http.server 8080
# 然后打开 http://localhost:8080
```

## 部署到 GitHub Pages

1. 推送改动到 `main` 分支
2. 打开仓库 **Settings → Pages**
3. **Source** 选择 `Deploy from a branch`，**Branch** 选择 `main` / `/ (root)`，保存
4. 等待约 1 分钟后访问上面的链接

> 仓库根目录包含 `.nojekyll` 以跳过 Jekyll 处理。

## 文件结构

```
.
├── index.html          # 作品集主页（含 lightbox 缩放/平移交互）
├── .nojekyll           # 禁用 Jekyll
├── images/
│   └── 1-6.webp        # 网页展示用：从 PDF 渲染的高清 WebP（~1 MB 每张）
└── 源文件/
    ├── 02page1-6.pdf   # 原始 Figma 导出的高清 PDF
    └── 1-6.avif        # 早期版本的缩略图（已被 PDF 版本替代）
```

## 重新生成图片

若更新了 `源文件/02pageN.pdf`，可重新渲染：

```bash
for i in 1 2 3 4 5 6; do
  magick -density 200 "源文件/02page${i}.pdf[0]" -quality 82 -define webp:method=6 "images/${i}.webp"
done
```
