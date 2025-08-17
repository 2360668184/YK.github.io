# 🚀 GitHub Pages 部署指南

## 步骤 1：创建 GitHub 仓库

1. 访问 [GitHub.com](https://github.com)
2. 点击右上角的 "+" → "New repository"
3. 仓库名称填写：`snake-game`（或你喜欢的名字）
4. 选择 **Public**（公开仓库）
5. 不要勾选 "Initialize this repository with a README"
6. 点击 "Create repository"

## 步骤 2：上传代码

### 方法 A：使用 Git 命令行（推荐）

1. 打开终端/命令提示符，进入项目目录：
```bash
cd d:\项目位置\贪吃蛇
```

2. 初始化 Git 仓库：
```bash
git init
```

3. 添加所有文件：
```bash
git add .
```

4. 提交代码：
```bash
git commit -m "Initial commit: Snake game"
```

5. 添加远程仓库（替换为你的仓库地址）：
```bash
git remote add origin https://github.com/你的用户名/snake-game.git
```

6. 推送到 GitHub：
```bash
git push -u origin main
```

### 方法 B：直接上传文件

1. 在 GitHub 仓库页面，点击 "uploading an existing file"
2. 拖拽或选择所有文件：
   - index.html
   - style.css
   - game.js
   - README.md
   - .gitignore
3. 点击 "Commit changes"

## 步骤 3：启用 GitHub Pages

1. 在仓库页面，点击 "Settings"
2. 左侧菜单选择 "Pages"
3. 在 "Source" 部分：
   - Branch 选择：`main` 或 `master`
   - 文件夹选择：`/ (root)`
   - 点击 "Save"
4. 等待几分钟，GitHub 会显示你的网址：
   `https://你的用户名.github.io/snake-game/`

## 步骤 4：验证部署

1. 打开生成的网址
2. 应该能看到你的贪吃蛇游戏
3. 分享这个网址给朋友们！

## 🎯 注意事项

- 确保所有文件名都是小写，没有空格
- GitHub Pages 需要几分钟来部署更改
- 如果页面不显示，检查浏览器控制台是否有错误
- 确保仓库是公开的，否则别人无法访问

## 🆘 常见问题

### 页面空白怎么办？
- 检查文件是否全部上传
- 检查浏览器控制台错误
- 确保 index.html 在根目录

### 样式不生效？
- 检查 style.css 文件路径是否正确
- 确保 CSS 文件已上传

### 游戏不工作？
- 检查 game.js 文件是否上传
- 查看浏览器开发者工具中的错误信息