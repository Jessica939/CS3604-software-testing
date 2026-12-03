# 05 · 退票成功后列表仍把该票显示为待出行

需求：[REQ-5.4.1、REQ-5.5](../../requirements/requirements.yaml)。Upcoming trips 展示已付款的未来行程，成功退款的订单转为 Refunded 并归入 History orders。

方法与基线差异：白盒状态转换路径。[`frontend/js/pages-personal.js`](../../frontend/js/pages-personal.js) 的 `openRefund` 在请求成功后更新弹窗和缓存，但保留原列表；点 Close 可到达这一可见状态。[基线](../baseline/REQ-5.5.spec.ts)成功后立即跳往 History orders 并刷新，未检查关闭弹窗后仍停留的 Upcoming trips。

1. 在干净实例用 `orders_refund_user` / `Password123!` 登录。在 My Passengers 新增一名独立 Adult 乘客，如 `Lab Zhao` / `P86010511`，China、Female、生日 `2000-01-15`、护照到期日 `2028-12-31`。
2. 在模拟退票截止时刻 `2026-07-22 00:00 +08:00` 之前，查询 2026-07-22 上海至北京。选择 G2002 和该乘客，选 Business-class seat，依次 Place order、Confirm、Pay，点击 View Upcoming trips。
3. 在该订单行点击 Refund，再点 Confirm refund。看到 Refund successful 后，点击弹窗右上角 Close，留在 Upcoming trips。
4. 检查该行及 Refund 操作。刷新后再检查 Upcoming trips，随后到 History orders 核对状态。

预期：成功退票后，从 Upcoming trips 移除此订单，进入 History orders 可查到 Refunded。

实际：关闭提示后原行及 Refund 按钮仍存在。刷新后该行才从 Upcoming trips 消失，History orders 中已是 Refunded。

[关闭弹窗后的截图](assets/12306-05.png)
