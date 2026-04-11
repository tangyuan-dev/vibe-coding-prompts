# 🐛 性能优化模板

适用于：前端性能优化、后端性能调优、数据库优化

## 性能指标

| 指标 | 目标值 | 说明 |
|------|--------|------|
| FCP (首次内容绘制) | < 1.8s | 页面首次渲染 |
| LCP (最大内容绘制) | < 2.5s | 主要内容加载 |
| FID (首次输入延迟) | < 100ms | 交互响应 |
| TTFB (首字节时间) | < 600ms | 服务器响应 |

## 前端优化

### 1. 加载优化
- 代码分割 (Code Splitting)
- 懒加载 (Lazy Loading)
- 预加载 (Preload)
- 减少 HTTP 请求

### 2. 渲染优化
- 减少重排 (Reflow)
- 避免重绘 (Repaint)
- 使用 CSS transform
- 虚拟列表

### 3. 资源优化
- 图片压缩 (WebP, AVIF)
- CSS/JS 压缩 (Terser)
- 树摇 (Tree Shaking)
- 资源 CDN

## 后端优化

### 1. 数据库优化
- 索引优化
- 查询优化
- 连接池
- 缓存 (Redis)

### 2. API 优化
- 分页
- 字段过滤
- 批量操作
- 异步处理

### 3. 缓存策略
- 浏览器缓存
- CDN 缓存
- API 缓存
- 页面静态化

## AI 辅助优化

### 分析性能问题

```
分析这个页面的性能问题：
- 使用 Lighthouse 分析
- 首屏加载慢
- 图片未优化
- JS 体积过大

给出具体的优化建议和代码
```

### 优化数据库查询

```
优化这个 SQL 查询：
SELECT * FROM orders 
WHERE user_id = 123 
ORDER BY created_at DESC 
LIMIT 100

问题：查询慢，缺少索引
```

### 前端性能优化

```
优化这个 React 组件：
- 减少不必要的渲染
- 优化大列表渲染
- 图片懒加载
- 代码分割

给出优化后的代码
```

## 工具

| 用途 | 工具 |
|------|------|
| 性能检测 | Lighthouse, PageSpeed |
| APM | Sentry, New Relic |
| 监控 | Grafana, Prometheus |
| CDN | Cloudflare, Vercel |

---

## 相关模板

- [调试模板](../debugging/general.md)
- [代码审查](./code-review/general.md)