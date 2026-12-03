# 02 · 新增同名乘客覆盖不同护照的已有记录

需求：[REQ-7.2](../../requirements/requirements.yaml)。提交有效数据应新增一条持久记录，重复证件号才触发相应的重复证件校验。

方法与基线差异：白盒分支测试。针对 [`backend/app.py`](../../backend/app.py) 的 `_passenger_add`，让新护照的 `existing` 为空、`same_name` 为真，检验程序是否错误进入更新旧记录的分支。[基线](../baseline/REQ-7.2.spec.ts)覆盖单次新增、空表单、不同姓名使用已有护照、无效邮箱，未覆盖同名且护照不同的两人。

1. 以 `passenger_manager_user` / `Password123!` 登录，打开 My 12306 → Information management → My Passengers。
2. 点击 Add new passengers，填写姓名 `Lab Lin`、护照 `P86010111`、China、到期日 `2028-12-31`、生日 `2000-01-15`、Female、Adult，点击 Determine。确认第一条记录出现。
3. 再新增一位 `Lab Lin`，护照 `P86010112`，生日 `1999-02-20`，其余同上，点击 Determine。重跑时使用新的姓名后缀与两张未使用的护照。
4. 刷新页面，检查两张护照是否分别出现在列表中。

预期：两条有效身份以不同护照号分别保留。

实际：两次都完成新增流程，但刷新后只剩第二张护照。截图来自相同步骤的自动复现，姓名与护照带有当次运行的数字后缀。

[实际结果截图](assets/12306-02.png)
