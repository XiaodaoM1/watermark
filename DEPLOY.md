# 🚀 部署到 GitHub 指南

## 方式一: 使用 Git 命令(推荐)

### 1. 在 GitHub 网站创建仓库

访问 [GitHub](https://github.com/new) 创建新仓库:
- Repository name: `watermark`
- Description: `🎨 一个基于 Vue 3 的现代化图片水印工具,支持文字和图片水印添加`
- Public/Private: 根据需要选择
- **不要**勾选 "Initialize this repository with a README"

### 2. 推送到 GitHub

创建仓库后,在本地项目目录执行以下命令:

```bash
# 添加远程仓库(将 YOUR_USERNAME 替换为你的 GitHub 用户名)
git remote add origin https://github.com/YOUR_USERNAME/watermark.git

# 推送代码到 main 分支
git branch -M main
git push -u origin main
```

### 3. 配置 GitHub Pages (可选)

如果想让项目在线访问:

1. 在 GitHub 仓库页面,进入 **Settings** > **Pages**
2. Source 选择 `GitHub Actions`
3. 创建 `.github/workflows/deploy.yml` 文件(见下方)

## 方式二: 使用 GitHub Desktop

1. 下载安装 [GitHub Desktop](https://desktop.github.com/)
2. 打开 GitHub Desktop,选择 "Add existing repository"
3. 选择项目文件夹: `d:\opt\Qoder\watermark`
4. 点击 "Publish repository"

## GitHub Actions 自动部署配置

创建文件 `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18

      - name: Install dependencies
        run: npm install

      - name: Build
        run: npm run build

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

## 项目信息

- **项目名称**: 图片水印工具
- **技术栈**: Vue 3 + Vite
- **功能**: 支持文字和图片水印添加
- **特点**: 现代化 UI 设计,流畅动画效果

## 本地运行

```bash
# 安装依赖
npm install

# 开发模式
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview
```

## 在线演示地址

部署完成后,访问地址为:
```
https://YOUR_USERNAME.github.io/watermark/
```

注意: 如果使用 GitHub Pages,需要修改 `vite.config.js` 中的 base 路径:

```javascript
export default defineConfig({
  plugins: [vue()],
  base: '/watermark/'  // 添加这一行
})
```
