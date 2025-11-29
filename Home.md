## 📋 Wiki 主页 (Home)

### 项目简介

**指尖签名板** (Finger Drawing App) 是一个基于手势识别的创新网页应用，允许用户通过摄像头使用手指在空中书写和绘画。

![项目状态](https://img.shields.io/badge/状态-活跃开发中-brightgreen)
![技术栈](https://img.shields.io/badge/技术栈-HTML5%2FCSS3%2FJavaScript-blue)
![许可证](https://img.shields.io/badge/许可证-MIT-lightgrey)

### ✨ 核心功能

- 🖐️ **手势控制** - 使用食指在空中自然书写
- 🎨 **自定义线条** - 实时调节线条粗细和颜色
- 💾 **作品保存** - 一键导出绘画为 PNG 图片
- 🔄 **镜像模式** - 符合直觉的视觉反馈
- 📱 **响应式设计** - 适配各种设备屏幕

### 🚀 快速开始

**在线体验**
```
https://laddzhao.github.io/finger-drawing-app
```

**本地运行**
```bash
# 克隆项目
git clone https://github.com/laddzhao/finger-drawing-app.git

# 进入目录
cd finger-drawing-app

# 启动本地服务器
python -m http.server 8000

# 访问 http://localhost:8000
```

## 📖 使用指南 (User-Guide)

### 基本操作

1. **允许摄像头访问**
   - 首次使用时，点击"启用摄像头"按钮
   - 允许浏览器访问您的摄像头

2. **开始书写**
   - 伸出**食指**在摄像头前移动
   - 系统会自动跟踪您的手指轨迹
   - 在画布上看到实时绘制效果

3. **结束书写**
   - **张开手掌**停止当前笔画
   - 状态指示器会显示当前状态

4. **控制面板**
   - **线条粗细**: 拖动滑块调整线条宽度 (1-20像素)
   - **线条颜色**: 点击颜色选择器更改线条颜色
   - **镜像开关**: 切换摄像头镜像显示
   - **清除画布**: 清空所有绘制内容
   - **保存图片**: 将作品保存为 PNG 文件

### 手势说明

| 手势 | 动作 | 状态指示 |
|------|------|----------|
| ✋ 张开手掌 | 停止绘制 | 🔴 红色指示灯 |
| 👆 伸出食指 | 开始绘制 | 🟢 绿色指示灯 |

### 最佳实践

- 确保良好的光线条件
- 保持手部在摄像头视野内
- 背景避免复杂图案
- 距离摄像头 0.5-1.5 米为佳

## 🔧 开发文档 (Development)

### 项目结构

```
finger-drawing-app/
├── index.html          # 主页面文件
├── style.css           # 样式文件
├── script.js           # 主要逻辑
├── README.md           # 项目说明
└── .gitignore          # Git忽略配置
```

### 技术架构

**核心技术栈**
- **前端**: HTML5, CSS3, JavaScript (ES6+)
- **手势识别**: Google MediaPipe Hands
- **图形渲染**: Canvas 2D API
- **响应式设计**: CSS Flexbox & Media Queries

**主要依赖**
- MediaPipe Camera Utils
- MediaPipe Control Utils  
- MediaPipe Drawing Utils
- MediaPipe Hands

### 核心算法

**手部状态检测**
```javascript
function detectHandState(landmarks) {
    // 计算各指尖与手腕距离
    // 判断手指伸展状态
    // 返回 'drawing' | 'open' | 'other'
}
```

**坐标转换**
```javascript
function convertCoordinates(landmark, mirrorEnabled) {
    // 处理镜像模式下的坐标翻转
    // 将标准化坐标转换为画布坐标
}
```

### 扩展开发

**添加新功能**
1. 在 `script.js` 中找到相应函数
2. 修改手势检测逻辑
3. 更新 UI 控制元素
4. 测试各种使用场景

**自定义样式**
- 修改 `style.css` 中的 CSS 变量
- 调整控制面板布局
- 添加新的视觉反馈

## 🐛 故障排除 (Troubleshooting)

### 常见问题

**Q: 摄像头无法启动**
- 检查浏览器权限设置
- 确保没有其他程序占用摄像头
- 尝试刷新页面重新授权

**Q: 手势识别不准确**
- 改善照明条件
- 调整与摄像头的距离
- 确保手部完全在画面内

**Q: 绘制延迟严重**
- 关闭其他占用资源的程序
- 使用性能更好的浏览器 (推荐 Chrome)
- 检查网络连接 (CDN 资源加载)

**Q: 保存的图片空白**
- 确保画布上有绘制内容
- 检查浏览器下载权限
- 尝试使用其他文件名保存

### 浏览器兼容性

| 浏览器 | 版本 | 支持状态 | 备注 |
|--------|------|----------|------|
| Chrome | 80+ | ✅ 完全支持 | 推荐使用 |
| Firefox | 75+ | ✅ 完全支持 | 良好兼容 |
| Safari | 13+ | ✅ 基本支持 | 部分功能可能受限 |
| Edge | 80+ | ✅ 完全支持 | 基于 Chromium |

### 性能优化

**提升识别精度**
- 保持稳定的手部姿势
- 避免快速大幅度移动
- 使用 720p 或更高分辨率摄像头

**减少资源占用**
- 关闭不必要的浏览器标签页
- 定期清除浏览器缓存
- 更新显卡驱动程序

## 🔄 版本历史 (Changelog)

### v1.0.0 (当前版本)
- ✅ 基础手势识别功能
- ✅ 实时绘制反馈
- ✅ 线条粗细颜色调节
- ✅ 作品保存功能
- ✅ 镜像模式切换
- ✅ 响应式界面设计

### 计划功能
- 🔄 多种笔刷样式
- 🔄 撤销/重做功能
- 🔄 背景图片支持
- 🔄 多语言国际化
- 🔄 手势快捷操作

## 🤝 贡献指南 (Contributing)

### 如何参与

我们欢迎各种形式的贡献！

**报告问题**
- 使用 Issue 模板提交 bug 报告
- 提供详细的重现步骤
- 包含浏览器版本和系统信息

**功能建议**
- 描述新功能的使用场景
- 提供实现思路或参考
- 讨论技术可行性

**代码贡献**
1. Fork 本仓库
2. 创建功能分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 创建 Pull Request

### 开发规范

**代码风格**
- 使用 ESLint 进行代码检查
- 遵循 JavaScript Standard Style
- 添加必要的代码注释

**提交信息**
- 使用英文撰写提交信息
- 采用 Conventional Commits 格式
- 详细描述修改内容和原因

**测试要求**
- 新功能需要添加相应测试
- 确保不影响现有功能
- 在多浏览器环境下测试

## 📄 许可证 (License)

本项目采用 **MIT 许可证** - 查看 [LICENSE](LICENSE) 文件了解详情。

### 第三方资源

- **MediaPipe Hands**: Apache License 2.0
- 图标和表情符号: 开源表情符号

## 🌐 相关链接

- **[在线演示](https://laddzhao.github.io/finger-drawing-app)** - 立即体验
- **[问题反馈](https://github.com/laddzhao/finger-drawing-app/issues)** - 报告问题或建议
- **[源代码](https://github.com/laddzhao/finger-drawing-app)** - 查看完整代码
- **[发布版本](https://github.com/laddzhao/finger-drawing-app/releases)** - 下载稳定版本

---

*最后更新: {{当前日期}}*

---

**使用方法**：
1. 在您的 GitHub 仓库中启用 Wiki 功能
2. 创建以上各个页面（Home、User-Guide、Development、Troubleshooting、Changelog、Contributing、License）
3. 将对应内容复制到每个页面中
4. 替换 `[您的用户名]` 为实际的 GitHub 用户名

这个 Wiki 提供了完整的项目文档，包括用户指南、开发文档和贡献指南，能够帮助用户更好地理解和使用您的指尖签名板项目。