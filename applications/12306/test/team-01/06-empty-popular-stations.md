# 06 · Popular 标签页没有可选站点

需求：[REQ-3.1.1、REQ-3.1.2](../../requirements/requirements.yaml)。首页地点选择器提供 Popular 和字母分组。[课程参考图](../../requirements/reference/location-selector-form.png)中，Popular 已选中，列表包含北京和上海，两座城市都在课程规定的站点目录内。

方法与基线差异：白盒分支测试。[`frontend/js/core.js`](../../frontend/js/core.js) 的 `renderGroup` 用分组值筛选站点，[`backend/app.py`](../../backend/app.py) 的 `CITIES` 为这些站点配置了字母分组。`Popular` 和 `ABCDE` 分别覆盖筛选无匹配和有匹配的路径。[基线](../baseline/REQ-3.1.2.spec.ts)检查 Popular 标签可见，随后切到 ABCDE 选北京，未检查 Popular 里的可选站点。

1. 未登录访问首页。清空 From，点入该输入框以打开地点选择器。
2. 选择 Popular，查看分组下是否有可选的 Beijing (北京) 和 Shanghai (上海)。
3. 切到 ABCDE 并尝试选择 Beijing (北京)，确认同一个输入框可以通过字母分组完成选站。

预期：Popular 显示北京、上海等热门站点，可以从该分组选择出发地。

实际：Popular 显示 `No stations in this group.`，没有任何可选站点。切换到 ABCDE 后可正常选择北京，From 变为 `Beijing`。

[实际结果截图](assets/12306-06-popular.png)
