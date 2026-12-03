# Keep · 重开便签丢失开头空行

**需求** REQ-2.2、REQ-2.3。新建便签关闭时保存输入的多行正文，重开编辑器应该显示已输入的完整正文。需求位于仓库 `applications/keep/requirements/requirements.yaml`。

**设计与基线差异** 黑盒边界值。把换行放在正文第一个字符，`test/baseline/REQ-2.2.spec.ts` 测的是两行之间的换行，`REQ-2.3.spec.ts` 用单行正文验证重开和编辑。也可从 `frontend/app.js` 的 `renderEditor` 复核，正文直接作为文本写入 HTML 的 textarea 元素，HTML 解析会略过紧随开始标签的首个换行。

1. 在 `applications/keep` 下运行 `.\start.bat` 或 `sh start.sh`，打开终端打印的 URL。
2. 点 Take a note，填入唯一标题 `Lab note` 并加上本次运行的数字后缀。将光标置于空白 Content 文本框，先按一次 Enter，再输入 `First line`、按 Enter、输入 `Second line`。此时正文为 `\nFirst line\nSecond line`，其中 `\n` 表示实际换行。
3. 点 Close，刷新浏览器，再点便签标题打开编辑器，对照 Content 的首行位置。

**预期** 正文第一行为空白，第二行和第三行分别为 First line 与 Second line。

**实际** 重开后 First line 出现在第一行，编辑器的字段值为 `First line\nSecond line`。

[保存前](assets/keep-02-before.png) · [刷新并重开后](assets/keep-02.png)
