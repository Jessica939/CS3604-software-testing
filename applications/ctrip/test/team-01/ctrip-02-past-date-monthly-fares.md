# Ctrip · 月历允许选过去的日期

**需求** REQ-2.3、REQ-2.8。系统模拟时间为 2026-07-19，早于 7 月 19 日的日期不可用。结果页的 Monthly fares 是选择出发日期的另一个入口，仍要遵守出发日期规则。需求位于仓库 `applications/ctrip/requirements/requirements.yaml`。

**设计与基线差异** 黑盒边界值和入口一致性。预约区间下边界的前一天为 7 月 18 日。`test/baseline/REQ-2.3.spec.ts` 已测首页日历禁用 7 月 18 日，`REQ-2.8.spec.ts` 测月历里显示 7 月 22 日及次周导航。本用例经月历点击下边界前一天，检查结果页是否接受。白盒定位可查 `frontend/pages-flights.js` 的 `openMonthlyFares`，从 18 日开始生成日期按钮，点击处理未校验最早出发日期。

1. 在 `applications/ctrip` 下运行 `.\start.bat` 或 `sh start.sh`。在首页填写 Origin 为 Chengdu、Destination 为 Guangzhou。
2. 打开 Departure date，确认 `2026-07-18` 禁用。改选 `2026-07-21`，点击 Search flights。
3. 在结果页的 Date bar 点击 More dates。尝试在 Monthly fares 中点击 `2026-07-18`。
4. 核对 Flight results 的 Departure date。

**预期** 月历中的 7 月 18 日不可选，或被拒绝且查询日期保留在 7 月 21 日。

**实际** 月历中 7 月 18 日可用，点击后结果页使用该过去日期执行查询。

[月历](assets/ctrip-02-calendar.png) · [查询后的结果页](assets/ctrip-02.png)
