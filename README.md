# 眼动追踪应用

一个基于WebGazer.js和MediaPipe Face Mesh的实时眼动追踪应用，支持摄像头访问、视线追踪、校准和数据可视化。

## 功能特点

- 📷 **摄像头访问**：实时捕获和显示摄像头视频流
- 👁️ **眼动追踪**：基于WebGazer.js的实时视线追踪
- 🎯 **校准功能**：9点校准流程，提高追踪准确性
- 📊 **数据可视化**：实时显示视线坐标和追踪状态
- 📱 **响应式设计**：适配不同屏幕尺寸
- 🌐 **本地化**：全中文界面，操作友好

## 技术栈

- **前端**：HTML5, CSS3, JavaScript (ES6+)
- **眼动追踪**：WebGazer.js
- **面部识别**：MediaPipe Face Mesh
- **摄像头访问**：WebRTC (getUserMedia API)
- **服务器**：Python HTTP Server

## 安装和运行

### 1. 环境要求

- 现代浏览器（Chrome, Firefox, Edge, Safari）
- Python 3.6+
- 网络摄像头

### 2. 克隆项目

```bash
git clone https://github.com/LLLLeoooooo/gaze-tracking-demo.git
cd gaze-tracking-demo
```

### 3. 运行服务器

```bash
python -m http.server 3000
```

### 4. 访问应用

在浏览器中打开：
```
http://localhost:3000
```

## 使用方法

### 1. 开始追踪

1. 点击「开始追踪」按钮
2. 允许浏览器访问摄像头
3. 等待应用初始化眼动追踪
4. 应用会显示「眼动追踪已成功启动」的提示

### 2. 校准

1. 确保追踪正在进行中
2. 点击「校准」按钮
3. 按照提示点击每个出现的红色校准点
4. 校准完成后，应用会显示「校准完成」的提示

### 3. 停止追踪

1. 点击「停止追踪」按钮
2. 应用会停止摄像头并释放相关资源
3. 校准按钮会被禁用

## 项目结构

```
gaze-tracking-demo/
├── index.html          # 主应用文件
├── mediapipe/          # MediaPipe Face Mesh 依赖
│   └── face_mesh/      # Face Mesh 模型文件
├── README.md           # 项目说明文档
└── https_server.py     # HTTPS 服务器脚本（可选）
```

## 浏览器兼容性

| 浏览器 | 支持情况 |
|--------|----------|
| Chrome | ✅ 完全支持 |
| Firefox | ✅ 完全支持 |
| Edge | ✅ 完全支持 |
| Safari | ✅ 完全支持 |

## 注意事项

1. **权限要求**：首次使用时需要允许浏览器访问摄像头
2. **性能要求**：为获得最佳体验，建议使用性能较好的设备
3. **光线条件**：在光线充足的环境下使用，以提高追踪准确性
4. **隐私保护**：所有数据处理都在本地进行，不会上传任何个人信息

## 故障排除

### 常见问题

1. **摄像头无法访问**
   - 检查浏览器权限设置
   - 确保摄像头未被其他应用占用

2. **追踪数据不准确**
   - 尝试重新校准
   - 确保光线条件良好
   - 保持头部相对稳定

3. **MediaPipe 加载失败**
   - 确保网络连接正常
   - 等待所有依赖文件加载完成

## 许可证

本项目基于 [GPLv3](https://www.gnu.org/licenses/gpl-3.0.html) 许可证。

## 技术参考

- [WebGazer.js](https://webgazer.cs.brown.edu/)
- [MediaPipe Face Mesh](https://google.github.io/mediapipe/solutions/face_mesh.html)
- [WebRTC getUserMedia API](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

---

**版本**: 1.0.0
**最后更新**: 2026-02-02
**开发者**: Leo
