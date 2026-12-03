# 04 · 同一订单的两名二等座乘客显示相同座位

需求：[REQ-8.2.1、REQ-8.3.1 和 REQ-8.4](../../requirements/requirements.yaml)。可为不同乘客选择有余票的座席，确认后支付页显示逐位乘客的锁座和订单明细。在有座席票中，同一趟车上的同一实体座席只能分配给一个乘客。

方法与基线差异：白盒循环测试。[`backend/app.py`](../../backend/app.py) 的 `_create_order` 循环为每位乘客写入支付明细，两个同席别的乘客重复使用同一个车厢与座号组合。[基线支付用例](../baseline/REQ-8.4.spec.ts)只确认一名商务座乘客，没有比较同一订单内两行有座票的车厢和座位号。

1. 用 `booking_payment_user` / `Password123!` 登录。到 My Passengers 新增两名姓名不同且护照号不重复的 Adult 乘客。例如 `Lab Chen` / `P86010411` 与 `Lab Wu` / `P86010412`。其他数据可均选 China、Female、生日 `2000-01-15`、护照到期日 `2028-12-31`。重复运行时换用未使用的姓名和护照号。
2. 在首页查询 2026-07-22 上海至北京，点击 G1002 那一行的 Book。
3. 勾选两位乘客，两行 Ticket class 均选 Second-class seat。点击 Place order，再点 Confirm。
4. 留在 Payment，在 Order details 逐行比较 Coach 和 Seat/berth number。检验完可点 Cancel 取消本地订单。

预期：两位乘客均有二等座，两个车厢与座位号的组合应不同。

实际：两条记录均显示 Coach `03` 和 Seat/berth number `03A`。截图中两名乘客带有当次自动复现的数字后缀。

[实际结果截图](assets/12306-04.png)
