# 12306 第 01 组测试提交

组长为杨佳源（Jessica939）。本组另有 Roxxxannee 和 qry-Sylvia 提交的独立补充用例。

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

扩展应用见 [Keep 第 01 组](../../../keep/test/team-01/README.md)和 [Ctrip 第 01 组](../../../ctrip/test/team-01/README.md)。

## 同组独立提交

### Roxxxannee

Roxxxannee 在三个独立 PR 中记录了 8 项实测用例。其个人汇总将 R01 标为与第 05 组用例 05 触发同一校验机制，保留实测记录供查阅。 [个人用例汇总及复现说明](https://github.com/Roxxxannee/CS3604-software-testing/blob/948745639959cbfee38854e022af3c9520da026b/applications/12306/test/team-01/roxy/roxy-test-summary.md)

[PR #6](https://github.com/code-philia/CS3604-software-testing/pull/6) · `roxy/`

- [R01 · 待出行搜索拒绝带撇号的乘客姓名](https://github.com/Roxxxannee/CS3604-software-testing/blob/93e9e6819ef766450da48aeee79af2b5a3d4de61/applications/12306/test/team-01/roxy/roxy-01-apostrophe-in-passenger-name.md)（与 [第 05 组用例 05](https://github.com/YAH0723/CS3604-software-testing/blob/3ec618665b47f11993c31c673af76bb3c34e1d03/applications/12306/test/team-05/case-05.md) 重叠）
- [R02 · 搜索后退票预览缺少车次、出发日期和金额](https://github.com/Roxxxannee/CS3604-software-testing/blob/93e9e6819ef766450da48aeee79af2b5a3d4de61/applications/12306/test/team-01/roxy/roxy-02-refund-preview-after-search.md)
- [R03 · 再次点击同一指南问题链接未重新定位](https://github.com/Roxxxannee/CS3604-software-testing/blob/93e9e6819ef766450da48aeee79af2b5a3d4de61/applications/12306/test/team-01/roxy/roxy-03-repeat-guide-question-link.md)

[PR #12](https://github.com/code-philia/CS3604-software-testing/pull/12) · `roxy-followup/`

- [BB-01 · 新增常用乘客时接受不存在的生日](https://github.com/Roxxxannee/CS3604-software-testing/blob/ad27575e26bb34792ad2826a30b49b33ab48536c/applications/12306/test/team-01/roxy-followup/black-box-01.md)
- [WB-01 · 迟到的旧查询响应覆盖新日期的结果](https://github.com/Roxxxannee/CS3604-software-testing/blob/ad27575e26bb34792ad2826a30b49b33ab48536c/applications/12306/test/team-01/roxy-followup/white-box-01.md)

[PR #14](https://github.com/code-philia/CS3604-software-testing/pull/14) · `roxy-side/`

- [BB-01 · 键盘切换发车时间排序时按钮失焦](https://github.com/Roxxxannee/CS3604-software-testing/blob/5db1b8998a72c68fb3b55e44d8987662c16811c9/applications/12306/test/team-01/roxy-side/black-box-01-keyboard-sort.md)
- [WB-01 · 变更手机区号后仍按原区号规则校验](https://github.com/Roxxxannee/CS3604-software-testing/blob/5db1b8998a72c68fb3b55e44d8987662c16811c9/applications/12306/test/team-01/roxy-side/white-box-01-mobile-region.md)
- [WB-02 · 没有可选乘客时仍能勾选全选](https://github.com/Roxxxannee/CS3604-software-testing/blob/5db1b8998a72c68fb3b55e44d8987662c16811c9/applications/12306/test/team-01/roxy-side/white-box-02-empty-batch-selection.md)

### qry-Sylvia

以下用例和运行说明位于 `new-cases/`，由 [PR #7](https://github.com/code-philia/CS3604-software-testing/pull/7) 单独提交。

- [08 · 售票日历把星期二的日期排到了星期日列](https://github.com/qry-Sylvia/CS3604-software-testing/blob/b3c3671c681160bad3f79e830d1c766a8bcc4d18/applications/12306/test/team-01/new-cases/08-calendar-weekdays.md)
- [09 · 首次登录已出现从未添加的常旅客](https://github.com/qry-Sylvia/CS3604-software-testing/blob/b3c3671c681160bad3f79e830d1c766a8bcc4d18/applications/12306/test/team-01/new-cases/09-extra-seeded-passenger.md)
- [10 · 同一未支付订单在列表里丢失具体车站](https://github.com/qry-Sylvia/CS3604-software-testing/blob/b3c3671c681160bad3f79e830d1c766a8bcc4d18/applications/12306/test/team-01/new-cases/10-order-stations.md)
- [13 · 注册表单的出生日期无法从日历选择](https://github.com/qry-Sylvia/CS3604-software-testing/blob/b3c3671c681160bad3f79e830d1c766a8bcc4d18/applications/12306/test/team-01/new-cases/13-registration-date-picker.md)
- [复现命令与两轮实测记录](https://github.com/qry-Sylvia/CS3604-software-testing/blob/b3c3671c681160bad3f79e830d1c766a8bcc4d18/applications/12306/test/team-01/new-cases/README.md)
