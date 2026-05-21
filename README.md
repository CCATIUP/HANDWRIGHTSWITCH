# Handwright Switch 手写生成器

Handwright Switch 是一个本地网页手写稿生成工具。用户可以输入文字或导入 TXT 文本，在浏览器中通过 Canvas 渲染出接近真实手写效果的练习稿，并支持选择字体、调整纸张和导出 PNG 图片。

## 项目特点

- 单页 HTML 应用，主入口为 `index.html`
- 内置多种手写字体和字体预览资源
- 支持上传 TTF / OTF 字体并应用到 Canvas
- 支持调节工整度、自然抖动、墨迹深浅、字间距、字号和行距
- 支持纸张背景素材和 PNG 导出
- 可直接双击 `index.html` 本地运行，也可以用 VS Code Live Server 预览

## 目录说明

- `index.html`：网页主体、样式和 Canvas 渲染逻辑
- `fonts/`：项目字体资源
- `paper-assets/`：纸张背景素材
- `字体库/`：额外字体、样张和纸张模板资源
- `netlify.toml`：静态站点部署配置

## 使用方式

1. 直接用浏览器打开 `index.html`。
2. 输入文字或导入 TXT 文本。
3. 选择字体、纸张和手写参数。
4. 在预览区查看效果。
5. 导出 PNG 图片。

## 维护说明

本项目保留原有 V6 Canvas 渲染逻辑。后续修改时应优先保护字体加载、`renderHandwriting()`、字体映射、上传字体、参数调节和 PNG 导出功能，避免为了轻量化而破坏手写渲染效果。
