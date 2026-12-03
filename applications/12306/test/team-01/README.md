# 12306 第 01 组测试提交

组员：杨佳源（组长）

测试基于课程仓库 `cfacdb1322043bbd3b34b90ac74ad65fef9595c7`。进入 `applications/12306`，Windows 下运行 `.\start.bat`，Linux/macOS 下运行 `sh start.sh`，在 Chrome 打开终端所示的本地 URL。日期按系统内置的 2026 年 7 月时钟填写。涉及订单和乘客的用例适合在干净的本地实例独立运行，尤其避免给退票测试账号留下同车次同日的未取消订单。

每份用例列出可手工复现的操作、需求规定的预期，以及在目标实现上观察到的结果。预期依据仓库中的需求和相应参考材料。

| 用例 | 方法 | 观察到的差异 |
| --- | --- | --- |
| [01](01-invalid-calendar-date.md) | 黑盒，等价类和边界值 | 7 月 32 日被接受为查询日期 |
| [02](02-same-name-passengers.md) | 白盒，分支测试 | 新增同名不同护照的乘客覆盖已有乘客 |
| [03](03-keyword-across-fields.md) | 白盒，条件测试 | 关键词跨字段拼接时出现历史订单误匹配 |
| [04](04-duplicate-seat.md) | 白盒，循环测试 | 同一订单的两名二等座乘客获得重复座位 |
| [05](05-refund-stale-result.md) | 白盒，状态转换路径 | 退票成功后关闭弹窗，列表仍显示已退订单 |
| [06](06-empty-popular-stations.md) | 白盒，分支测试 | Popular 标签页没有任何可选站点 |
| [07](07-duplicate-passport-same-name.md) | 白盒，条件测试 | 同名时重复护照被误判为新增成功 |

扩展测试见 [Keep 第 01 组](../../../keep/test/team-01/README.md)。
