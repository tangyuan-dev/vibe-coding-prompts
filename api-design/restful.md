# 🔌 API 设计模板

适用于：REST API 设计、微服务接口、前后端接口定义

## 基础信息

```
接口名称：[接口名称]
接口路径：[如 /api/users/:id]
请求方法：[GET/POST/PUT/DELETE]
所属模块：[用户管理/订单管理/支付等]
```

## 请求参数

### 请求头（Headers）
| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|-------|
| Authorization | string | 是 | Bearer Token | Bearer xxx |
| Content-Type | string | 是 | 请求类型 | application/json |

### 路径参数（Path Parameters）
| 参数名 | 类型 | 必填 | 说明 | 示例 |
|--------|------|------|------|-------|
| id | string/number | 是 | 资源 ID | 123 |

### 查询参数（Query Parameters）
| 参数名 | 类型 | 必填 | 默认值 | 说明 | 示例 |
|--------|------|------|---------|------|-------|
| page | number | 否 | 1 | 页码 | 1 |
| limit | number | 否 | 20 | 每页数量 | 20 |
| sort | string | 否 | created_at | 排序字段 | created_at |
| order | string | 否 | desc | 排序方向 | asc/desc |

### 请求体（Body）
```json
{
  "field1": "类型(string/number/boolean)",
  "field2": "类型",
  "field3": {
    "nested_field": "类型"
  }
}
```

## 响应格式

### 成功响应（200 OK）
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 123,
    "name": "示例",
    "created_at": "2024-01-01T00:00:00Z"
  },
  "pagination": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "total_pages": 5
  }
}
```

### 错误响应
```json
{
  "code": 400,
  "message": "错误描述",
  "error": "详细错误信息"
}
```

## 状态码说明

| 状态码 | 说明 |
|--------|------|
| 200 | 成功 |
| 201 | 创建成功 |
| 400 | 请求参数错误 |
| 401 | 未授权 |
| 403 | 权限不足 |
| 404 | 资源不存在 |
| 500 | 服务器错误 |

## 示例

### 用户创建接口

```
接口名称：创建用户
接口路径：POST /api/users
```

**请求体：**
```json
{
  "username": "string (必填, 3-20字符)",
  "email": "string (必填, 邮箱格式)",
  "password": "string (必填, 6-20字符)",
  "nickname": "string (可选)"
}
```

**成功响应：**
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 123,
    "username": "testuser",
    "email": "test@example.com",
    "created_at": "2024-01-01T00:00:00Z"
  }
}
```

**错误响应：**
- 400: 用户名已被注册
- 400: 邮箱格式不正确
- 401: 未登录

---

## 相关模板

- [REST API 完整开发](./restful.md)
- [数据库设计](./database.md)
- [前端调用示例](./frontend-calls.md)