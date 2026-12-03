# Ctrip · 改出发日期后保留无效返程

**需求** REQ-2.3。返程不能早于出发日。需求位于仓库 `applications/ctrip/requirements/requirements.yaml`。

**设计与基线差异** 黑盒状态转换结合边界值。先选一组合法往返日期，再把出发日移动到原返程之后一天。`test/baseline/REQ-2.3.spec.ts` 验证先选出发日再选返程时能禁用过早日期，此用例反过来检验修改出发日后的已有返程值。白盒定位可查 `frontend/pages-core.js` 的 `renderQuickForm`，日历回调更新出发日，仍以原返程计算时长。

1. 在 `applications/ctrip` 下运行 `.\start.bat` 或 `sh start.sh`，打开终端打印的 URL。
2. 在首页 Departure date 选 `2026-07-21`，点 Add return，选 `2026-07-25`。确认显示 `4 days`。
3. 再点 Departure date，改选 `2026-07-26`。查看 Departure date、Return date 和时长。

**预期** 表单阻止该日期组合，或要求重新选择返程日期。不会把返程早于出发的行程显示成有效时长。

**实际** 出发日期变为 7 月 26 日，返程仍是 7 月 25 日，页面显示 `-1 days`。

[实际结果截图](assets/ctrip-01.png)
