# 10 — API 接口设计

---

## 1. 设计原则

| 原则 | 说明 |
|------|------|
| RESTful 风格 | 资源导向，语义化 URL |
| 版本控制 | `/api/v1/` 前缀，向后兼容 |
| 统一响应 | `{code, message, data}` |
| JWT 认证 | 无状态鉴权，支持刷新 |
| 分页标准 | `page + page_size`，返回 `total` |
| 错误码规范 | 业务错误码与 HTTP 状态码解耦 |
| 幂等性 | 支付/入库等关键操作支持幂等键 |

---

## 2. 统一响应格式

```json
{
  "code": 0,
  "message": "success",
  "data": {},
  "request_id": "uuid",
  "timestamp": 1718496000
}
```

### 错误码规范

| 区间 | 含义 |
|------|------|
| 0 | 成功 |
| 1xxx | 参数错误 |
| 2xxx | 认证/授权错误 |
| 3xxx | 业务规则错误 |
| 4xxx | 系统错误 |

---

## 3. 接口清单

### 3.1 认证模块 `/api/v1/auth`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/auth/login` | 账号密码登录 |
| POST | `/auth/refresh` | 刷新Token |
| POST | `/auth/logout` | 登出 |
| GET | `/auth/me` | 获取当前用户信息 |
| PUT | `/auth/password` | 修改密码 |

### 3.2 商品模块 `/api/v1/products`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/products` | 商品列表（分页+搜索+筛选） |
| GET | `/products/{id}` | 商品详情+SKU列表 |
| GET | `/products/{id}/skus` | 商品下所有SKU |
| POST | `/products` | 创建商品 |
| PUT | `/products/{id}` | 更新商品 |
| DELETE | `/products/{id}` | 删除商品（软删除） |
| PUT | `/products/{id}/status` | 上下架 |
| GET | `/products/search` | 快速搜索（POS用） |
| GET | `/products/relations/{id}` | 查询关联商品 |
| POST | `/products/relations` | 创建关联关系 |
| DELETE | `/products/relations/{id}` | 删除关联关系 |
| POST | `/products/import` | 批量导入 |
| GET | `/products/export` | 批量导出 |

### 3.3 库存模块 `/api/v1/inventory`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/inventory` | 库存列表（按商品汇总） |
| GET | `/inventory/batches` | 批次库存列表 |
| GET | `/inventory/batches/{id}` | 批次详情 |
| POST | `/inventory/stock-in` | 入库 |
| POST | `/inventory/stock-out` | 出库（非销售） |
| POST | `/inventory/transfer` | 调拨 |
| POST | `/inventory/loss` | 损耗登记 |
| GET | `/inventory/expiry-warnings` | 效期预警 |
| POST | `/inventory/check` | 创建盘点任务 |
| PUT | `/inventory/check/{id}` | 提交盘点结果 |
| GET | `/inventory/check/{id}` | 盘点详情 |
| POST | `/inventory/check/{id}/confirm` | 确认盘点调整 |
| GET | `/inventory/records` | 出入库流水 |

### 3.4 收银模块 `/api/v1/pos`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/pos/orders` | 创建订单（收银） |
| GET | `/pos/orders/{id}` | 订单详情 |
| POST | `/pos/orders/{id}/pay` | 支付 |
| POST | `/pos/orders/{id}/refund` | 退货 |
| GET | `/pos/orders/today` | 今日订单列表 |
| POST | `/pos/orders/hold` | 挂单 |
| GET | `/pos/orders/holds` | 取挂单列表 |
| POST | `/pos/orders/hold/{id}/restore` | 恢复挂单 |
| GET | `/pos/weight/read` | 读取秤重量（WebSocket） |
| POST | `/pos/weight/calibrate` | 秤校准记录 |

### 3.5 会员模块 `/api/v1/members`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/members` | 会员列表 |
| GET | `/members/{id}` | 会员详情 |
| POST | `/members` | 创建会员 |
| PUT | `/members/{id}` | 更新会员信息 |
| POST | `/members/{id}/bind-sales` | 绑定/更换业务员 |
| POST | `/members/{id}/recharge` | 储值充值 |
| GET | `/members/{id}/balance-log` | 储值流水 |
| GET | `/members/{id}/consumption` | 消费记录 |
| POST | `/members/{id}/subscription` | 创建周期购 |
| PUT | `/members/{id}/subscription/{sid}` | 修改周期购 |
| DELETE | `/members/{id}/subscription/{sid}` | 取消周期购 |
| GET | `/members/{id}/constitution` | 体质记录 |
| POST | `/members/{id}/constitution` | 添加体质检测 |

### 3.6 业务员模块 `/api/v1/sales`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/sales` | 业务员列表 |
| GET | `/sales/{id}` | 业务员详情 |
| POST | `/sales` | 添加业务员 |
| PUT | `/sales/{id}` | 更新业务员 |
| GET | `/sales/{id}/members` | 名下会员列表 |
| GET | `/sales/{id}/performance` | 业绩概览 |
| GET | `/sales/{id}/commission` | 提成列表 |
| GET | `/sales/{id}/commission/{cid}` | 提成详情 |
| POST | `/sales/commission/settle` | 手动触发结算 |
| PUT | `/sales/commission/{cid}/review` | 审核结算单 |
| PUT | `/sales/commission/{cid}/pay` | 标记已发放 |
| GET | `/sales/commission/export` | 导出提成报表 |
| GET | `/sales/{id}/orders` | 名下会员订单明细 |

### 3.7 营销模块 `/api/v1/promotions`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/promotions` | 活动列表 |
| POST | `/promotions` | 创建活动 |
| PUT | `/promotions/{id}` | 修改活动 |
| PUT | `/promotions/{id}/status` | 暂停/恢复 |
| GET | `/promotions/{id}/stats` | 活动效果统计 |
| GET | `/coupons` | 优惠券列表 |
| POST | `/coupons` | 创建优惠券 |
| POST | `/coupons/distribute` | 发放优惠券 |
| GET | `/members/{id}/coupons` | 会员持有的优惠券 |

### 3.8 报表模块 `/api/v1/reports`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/reports/sales-summary` | 销售汇总 |
| GET | `/reports/sales-trend` | 销售趋势 |
| GET | `/reports/sales-ranking` | 销售排行 |
| GET | `/reports/inventory-summary` | 库存汇总 |
| GET | `/reports/inventory-turnover` | 库存周转率 |
| GET | `/reports/member-summary` | 会员汇总 |
| GET | `/reports/member-rfm` | RFM分析 |
| GET | `/reports/sales-performance` | 业务员业绩 |
| GET | `/reports/commission-summary` | 提成汇总 |
| GET | `/reports/dashboard` | 老板看板数据 |
| GET | `/reports/export/{type}` | 导出报表 |

### 3.9 供应链模块 `/api/v1/supply-chain`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/supply-chain/suppliers` | 供应商列表 |
| POST | `/supply-chain/suppliers` | 添加供应商 |
| PUT | `/supply-chain/suppliers/{id}` | 更新供应商 |
| GET | `/supply-chain/purchases` | 采购单列表 |
| POST | `/supply-chain/purchases` | 创建采购单 |
| PUT | `/supply-chain/purchases/{id}` | 修改采购单 |
| POST | `/supply-chain/purchases/{id}/receive` | 到货验收 |
| GET | `/supply-chain/traces` | 溯源信息列表 |
| POST | `/supply-chain/traces` | 录入溯源信息 |
| GET | `/supply-chain/traces/{id}/qr` | 获取溯源二维码 |

---

## 4. WebSocket 接口

| 路径 | 说明 | 方向 |
|------|------|------|
| `/ws/pos/weight/{device_id}` | 秤重量实时推送 | 服务端→POS |
| `/ws/pos/order-updates` | 订单状态更新 | 服务端→POS |
| `/ws/notifications` | 系统通知推送 | 服务端→客户端 |

### 称重数据推送格式

```json
{
  "device_id": "SCALE-001",
  "weight": 236.5,
  "unit": "g",
  "stable": true,
  "timestamp": 1718496000
}
```

---

## 5. 接口安全

| 措施 | 说明 |
|------|------|
| JWT 认证 | 登录后获取，过期刷新 |
| 接口限流 | 按用户/IP 限制（如 POS 搜索 60次/分钟） |
| 参数校验 | 所有输入校验，防注入 |
| CORS | 仅允许授权域名 |
| 幂等键 | 支付/入库等操作需传 `idempotent_key` |
| 请求签名 | 敏感操作附加签名校验 |

---

## 6. 移动端 API 适配

| 适配点 | 说明 |
|------|------|
| 轻量响应 | 移动端返回精简字段（`fields` 参数控制） |
| 分页优化 | 移动端使用游标分页（cursor） |
| 离线支持 | 关键数据预加载到本地 |
| 版本兼容 | 客户端版本号 + 最低版本要求 |
