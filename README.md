# 小耳朵兔舍 - 官网项目

这是一个基于 React + Vite + Tailwind CSS 开发的宠物兔专卖店官网。

## 为什么直接打开 index.html 无法显示？

现代网页开发使用了 **ES Modules** 和 **Tailwind CSS v4** 编译技术。浏览器出于安全考虑，不允许直接从本地文件系统（`file://` 协议）加载这些模块。此外，Tailwind CSS 的样式需要通过 Vite 编译器实时生成。

**必须通过开发服务器运行才能正常查看。**

## 本地运行步骤

### 1. 安装运行环境
确保你的电脑上安装了 [Node.js](https://nodejs.org/) (建议版本 18.0 或更高)。

### 2. 安装依赖
在项目根目录下打开终端（命令行），运行：
```bash
npm install
```

### 3. 配置 API Key (可选)
如果你想使用 AI 重新生成图片功能，请在根目录创建 `.env` 文件并添加：
```env
VITE_GEMINI_API_KEY=你的_GEMINI_API_KEY
```
*注意：在本地开发中，Vite 环境变量需要以 `VITE_` 开头。*

### 4. 启动开发服务器
运行以下命令：
```bash
npm run dev
```
启动后，终端会显示一个地址（通常是 `http://localhost:3000`），在浏览器中打开该地址即可查看。

### 5. 构建生产版本
如果你想发布到服务器，运行：
```bash
npm run build
```
生成的静态文件将存放在 `dist` 目录中。

## 项目技术栈
- **React 19**: 界面构建
- **Vite 6**: 构建工具
- **Tailwind CSS 4**: 样式处理
- **Motion**: 动画效果
- **Lucide React**: 图标库
- **Gemini AI**: 图像生成 (可选)
