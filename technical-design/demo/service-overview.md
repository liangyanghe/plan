# 商城订单与库存服务现状

> [订单超时关闭与支付冲突处理](./requirement.md)的改造前快照。仓库、接口、表结构和 Go 代码位置均为虚构示例，供配套方案引用。本文只记录现有行为。

## 仓库与部署服务

| 仓库 | 部署服务 | 当前职责 |
|---|---|---|
| `mall-web` | `mall-web` | 订单详情、主动取消、进入收银台 |
| `order-service` | `order-server`、`order-job` | 前者处理 HTTP、RPC 和支付消息，后者运行订单定时任务 |
| `stock-service` | `stock-server` | 库存预占、扣减及释放 |
| `payment-service` | `payment-server` | 支付结果核实、支付渠道回调、退款 |

后端使用 Go，服务间同步调用使用 RPC，业务事件通过 Kafka 传递。订单库和库存库均使用 MySQL，分别由所属服务维护。

## 订单服务

### 主动取消

商城调用 `POST /api/orders/cancel`，请求包含必填的 `orderId`（int64），成功响应包含 `success`（bool）。现有处理如下。

1. `order-server` 校验用户身份与订单归属，读取本地订单状态。
2. `internal/order/cancel.go` 中的 `CancelOrder` 仅允许待支付订单进入取消流程。仓储方法 `MarkCancelled` 以订单 ID 和待支付状态为更新条件。
3. 取消提交后，同步调用 `StockService.ReleaseStock`，等待返回后响应前端。当前未核实渠道支付状态，也没有发布订单取消事件。

`GET /api/orders/detail` 返回的相关字段为 `orderId`、`status`、`createdAt`。商城根据 `status` 展示「已取消」，无法区分取消来源。

### 支付成功消息

`order-server` 的消费组 `order-payment` 订阅 `PAYMENT_SUCCEEDED`。`internal/payment/consumer.go` 中的 `HandlePaymentSucceeded` 按订单状态处理。

| 当前状态 | 当前行为 |
|---|---|
| 待支付 | 条件更新为已支付，记录支付流水号，调用 `StockService.ConfirmStock` 扣减预占库存。 |
| 已支付，支付流水号相同 | 确认已处理，不重复扣减。 |
| 已取消 | 记录告警并结束消费，由客服核对实收款后人工退款。 |

### 调度与存储

- `order-job` 已有按分钟调度和分页扫描能力，用于订单提醒。当前没有超时关单任务，也没有供任务调用的关单 RPC。订单写操作由 `order-server` 负责。
- `t_order` 相关字段为 `id BIGINT`（主键）、`user_id BIGINT`、`status TINYINT`（0 待支付、1 已支付、2 已取消）、`created_at DATETIME`、`payment_id VARCHAR(64)`（可空）。现有列表索引为 `(user_id, created_at)`，没有面向待支付订单的时间索引。
- 历史订单没有取消来源字段，库中仍有创建超过 30 分钟的待支付订单。支付回调、订单更新及消息到达是不同的时间点。

## 库存服务

库存按订单明细记录预占状态，预占不会自行过期。以下能力由 `stock-server` 通过 RPC 提供。

| 方法 | 已有行为 |
|---|---|
| `StockService.ReserveStock` | 创建订单时预占商品库存。 |
| `StockService.ConfirmStock` | 将仍处于预占状态的明细转为已扣减。 |
| `StockService.ReleaseStock` | 按订单释放仍处于预占状态的明细。重复释放不会再次增加可用库存。 |

`internal/stock/reservation.go` 中的 `ReleaseByOrderID` 在同一事务中更新锁定记录和可用数量。当前只有同步调用入口，未订阅订单取消消息。

## 支付服务

| 现有能力 | 契约与限制 |
|---|---|
| `PaymentService.QueryPayment` | 按订单 ID 查询支付状态，返回未支付、处理中、已支付或未知。查询只反映当时状态，不会关闭支付通道。 |
| `PAYMENT_SUCCEEDED` | 支付服务确认收款后发布。消息包含 `orderId`（int64）、`paymentId`（string）、`paidAmount`（int64，分）和 `paidAt`（int64，毫秒）。可能延迟或重复投递。 |
| `PaymentService.Refund` | 已供售后系统使用。传入支付流水号、退款金额（分）和业务退款单号。重复提交同一业务退款单号返回原退款单，受理成功不代表退款已到账。 |

订单取消后商城不再允许发起新支付，但用户在取消前打开的渠道收银台可能仍有在途交易。支付渠道晚确认收款时，支付服务仍会发布支付成功消息。这与支付服务早已确认、只有消息投递延迟的情况不同。
