# 🎨 图片水印工具

一个基于 **Vue 3 + Vite** 的现代化图片水印添加工具,支持文字和图片水印,提供流畅的动画效果和精美的用户界面。

![Vue 3](https://img.shields.io/badge/Vue-3.x-42b883?logo=vue.js)
![Vite](https://img.shields.io/badge/Vite-5.x-646cff?logo=vite)
![License](https://img.shields.io/badge/License-MIT-green)

## ✨ 功能特性

### 📤 图片上传
- ✅ 点击上传
- ✅ 拖拽上传
- ✅ 支持多种格式 (JPG, PNG, GIF)

### ✏️ 文字水印
- ✅ 自定义水印文字
- ✅ 调节字体大小 (12-200px)
- ✅ 自由选择字体颜色
- ✅ 透明度调节 (0-1)

### 🖼️ 图片水印
- ✅ 上传自定义水印图片
- ✅ 水印大小调节 (10-100%)
- ✅ 透明度控制

### 🎯 水印定位
- ✅ 9个位置选择 (左上、中上、右上、左中、居中、右中、左下、中下、右下)
- ✅ 平铺模式(全图覆盖)

### 🎨 UI/UX 特色
- ✨ 动态渐变背景
- 💎 毛玻璃效果 (Glassmorphism)
- 🎭 流畅的动画过渡
- 📱 完整响应式设计
- 🌟 现代化卡片布局

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 开发模式

```bash
npm run dev
```

访问 http://localhost:5173 查看应用

### 构建生产版本

```bash
npm run build
```

### 预览生产版本

```bash
npm run preview
```

## 📦 技术栈

- **框架**: Vue 3 (Composition API)
- **构建工具**: Vite
- **语言**: JavaScript
- **样式**: CSS3 (原生)
- **Canvas API**: 图片处理

## 📸 功能演示

### 主界面
- 左侧: 控制面板(上传、设置)
- 右侧: 实时预览

### 操作流程
1. 上传图片
2. 选择水印类型(文字/图片)
3. 调整水印参数
4. 选择位置
5. 应用水印
6. 下载图片

## 🎯 使用说明

### 添加文字水印
1. 选择 "文字水印" 选项
2. 输入水印文字
3. 调整字体大小和颜色
4. 设置透明度
5. 选择水印位置
6. 点击 "应用水印"

### 添加图片水印
1. 选择 "图片水印" 选项
2. 上传水印图片
3. 调整水印大小
4. 设置透明度
5. 选择水印位置
6. 点击 "应用水印"

### 平铺模式
勾选 "平铺模式" 复选框,水印会自动铺满整个图片(文字水印会旋转30度)

## 📁 项目结构

```
watermark/
├── src/
│   ├── components/
│   │   └── WatermarkEditor.vue  # 主组件
│   ├── App.vue                  # 根组件
│   ├── main.js                  # 入口文件
│   └── style.css                # 全局样式
├── public/                       # 静态资源
├── index.html                    # HTML 模板
├── package.json                  # 依赖配置
├── vite.config.js               # Vite 配置
└── README.md                     # 项目说明
```

## 🌐 部署指南

查看 [DEPLOY.md](./DEPLOY.md) 获取详细的部署说明,包括:
- GitHub Pages 部署
- GitHub Actions 自动部署配置
- 其他部署方式

## 📄 License

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request!

## 📮 联系方式

如有问题或建议,欢迎提交 Issue。

---

⭐ 如果这个项目对你有帮助,欢迎给个 Star!
