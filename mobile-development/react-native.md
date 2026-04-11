# 📱 移动端开发模板

适用于：iOS、Android、React Native、Flutter 移动应用开发

## 项目类型

| 类型 | 框架 | 适用场景 |
|------|------|----------|
| 跨平台 | React Native, Flutter | 快速开发、双平台 |
| 原生 iOS | Swift/SwiftUI | 追求性能、深度系统集成 |
| 原生 Android | Kotlin/Jetpack Compose | 追求性能、Google 生态 |

## 开发流程

### 1. 需求分析
- 功能列表
- 目标用户
- 平台特性（相机、推送、位置等）

### 2. 技术选型
- 框架选择
- 状态管理
- API 通信
- 本地存储

### 3. 设计
- UI/UX 设计
- 原型图
- 应用图标

### 4. 开发
- 页面开发
- 组件封装
- API 对接
- 状态管理

### 5. 测试
- 单元测试
- UI 测试
- 性能测试

### 6. 发布
- App Store / Google Play
- TestFlight / 内测

## Vibe Coding 技巧

### 创建项目

```
使用 React Native 创建一个待办清单应用：
- 使用 Expo 管理
- 支持 iOS 和 Android
- 功能：添加、删除、完成待办
- 使用 AsyncStorage 本地存储
- 简洁的 UI 风格
```

### 添加 Native 功能

```
在 React Native 中添加：
1. 相机拍照功能
2. 图片选择器
3. 位置获取
4. 推送通知

使用 expo-camera 和 expo-location
```

### 适配多平台

```
让 React Native 应用同时支持：
- iOS Safe Area
- Android 全面屏
- 黑暗模式

提供响应式布局代码
```

## AI 辅助开发

### 生成代码

```
帮我用 Flutter 创建一个天气应用：
1. 获取用户位置
2. 调用天气 API
3. 显示当前天气和预报
4. 城市搜索功能
5. 简洁的 Material Design UI
```

### 问题排查

```
React Native 应用在 iOS 上闪退：
- 错误日志：[粘贴错误]
- 已尝试：重新安装 node_modules
- 运行环境：iOS 17.0, RN 0.72

帮我分析可能的原因和解决方案
```

---

## 相关模板

- [Web 应用开发](../code-generation/webapp/fullstack.md)
- [API 设计](./restful.md)
- [前端组件](./frontend-components.md)