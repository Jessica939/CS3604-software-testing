# 07 · 同名重复护照被误判为新增成功

需求：[REQ-7.2](../../requirements/requirements.yaml)。提交已有护照号时，表单应显示 `Passport number already exists.` 并保持打开。

方法与基线差异：白盒条件测试。[`backend/app.py`](../../backend/app.py) 的 `_passenger_add` 已找到同一账号下的非本人常旅客后，还会比较姓名。[基线](../baseline/REQ-7.2.spec.ts)使用不同姓名和已有护照号，覆盖姓名比较为假的分支。本用例使用相同姓名和已有护照号，覆盖比较为真的分支。第 02 例使用两张不同护照，覆盖未找到已有护照的路径。

1. 在本地用课程的 `passenger_manager_user` / `Password123!` 登录，打开 My 12306 → Information management → My Passengers。
2. 点击 Add new passengers，填写 `Lab Du`、未使用的护照 `P86010792`、China、到期日 `2028-12-31`、生日 `2000-01-15`、Female、Adult，点 Determine，确认护照号已出现在列表中。
3. 再开 Add new passengers，填写相同姓名和护照号，把生日改为 `1999-02-20`，其余同上，再点 Determine。重跑时使用另一未使用的护照号。

预期：显示 `Passport number already exists.`，表单保持打开。

实际：表单关闭并提示 `Passenger added successfully.`，列表仅有原护照号的一行。截图来自自动复现，使用带运行后缀的测试姓名和护照号。

[实际结果截图](assets/12306-07.png)
