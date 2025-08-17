# 🐍 贪吃蛇游戏

一个使用纯 Web 技术栈开发的经典贪吃蛇游戏，支持现代浏览器。

## 🎮 游戏特色

- **现代化界面**：采用渐变背景和毛玻璃效果
- **响应式设计**：完美适配桌面和移动设备
- **流畅操作**：支持方向键和 WASD 键控制
- **实时计分**：显示当前得分和历史最高分
- **本地存储**：自动保存最高分记录

## 🎯 操作说明

| 按键 | 功能 |
|------|------|
| ↑ 或 W | 向上移动 |
| ↓ 或 S | 向下移动 |
| ← 或 A | 向左移动 |
| → 或 D | 向右移动 |
| 开始游戏 | 开始新游戏 |
| 暂停/继续 | 暂停或继续游戏 |
| 重置 | 重新开始游戏 |

## 🚀 快速开始

### 在线游玩

直接访问：[GitHub Pages 链接](https://你的用户名.github.io/贪吃蛇/)

### 本地运行

1. 克隆仓库：
```bash
git clone https://github.com/你的用户名/贪吃蛇.git
cd 贪吃蛇
```

2. 使用本地服务器：
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js
npx serve .
```

3. 打开浏览器访问 `http://localhost:8000`

## 📁 项目结构

```
贪吃蛇/
├── index.html      # 主页面
├── style.css       # 样式文件
├── game.js         # 游戏逻辑
└── README.md       # 项目说明
```

## 🛠️ 技术栈

- **HTML5**: 页面结构
- **CSS3**: 样式设计（渐变、动画、响应式）
- **JavaScript ES6**: 游戏逻辑和交互
- **Canvas API**: 游戏渲染

## 📱 兼容性

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ 移动端浏览器

## 🎨 自定义

如果你想自定义游戏，可以修改以下文件：

- `style.css`: 修改颜色、大小、动画效果
- `game.js`: 修改游戏速度、难度、规则
- `index.html`: 修改页面结构和文字

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License - 详见 [LICENSE](LICENSE) 文件