# 03 · 历史订单关键词跨字段误命中

需求：[REQ-5.7.3](../../requirements/requirements.yaml)。搜索范围为订单号、车次或乘客名，结果同时满足出发日期和关键词约束。

方法与基线差异：白盒条件测试。[`backend/app.py`](../../backend/app.py) 的 `query_orders` 先拼接订单号、车次和乘客名，再执行子串匹配。本用例专测关键词的前后两段分别落在车次和乘客名、完整关键词在任一字段中均不存在的情况。[基线](../baseline/REQ-5.7.3.spec.ts)覆盖日期、正常关键词、无匹配和非法关键词，未检验跨字段边界。

1. 用课程预置的 `orders_history_user` / `Password123!` 登录。选择 My 12306 → Order center → Ticket orders → History orders。
2. 选择 Search by departure date，起止日期均设为 `2026-07-19`。
3. 先以 `G1001 Unmatched` 查询，确认出现无结果状态。
4. 保持日期不变，改用 `G1001 Historical` 查询。

预期：仍无匹配。预置订单号为 `E202607180001`，车次为 `G1001`，乘客名为 `Historical Passenger`，任一字段都不包含完整查询词。

实际：查到了这条 G1001 订单。输入正好跨过拼接字符串中车次与乘客名之间的空格。

[实际结果截图](assets/12306-03.png)
