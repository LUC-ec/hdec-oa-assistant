# OA 弹窗与输入操作

先运行本机 `ego-browser skill` 并使用其当前版本 API。使用者需安装并具备 ego-browser 工具，且网络可访问 OA。共享 Skill 的文件并不携带登录态或浏览器工具。

## 页面与 iframe

门户 → 出差管理 → 新出差申请可能有多层 iframe。先取 `page.snapshot({scope: "full_page"})`，再按 iframe 的当前 ref 取子树 `page.snapshot({scope: "subtree", root: "@当前iframe编号"})`。城市选择弹窗可能位于门户层的另一个 iframe。弹出后重新读取完整 snapshot，找到弹窗中的字段，使用新 ref。读取顶层 document 找不到内嵌表单时，继续定位对应 frame。

`page.fill("@当前可编辑字段编号", "内容")` 可用于城市弹窗中的「到达城市」查询框、出差事由和出差报告。页面快照是定位依据。表单正文中到达地显示框为只读，只读控件需要使用右侧选择按钮。日期和城市从选择器选定后会更新隐藏业务值和联动字段。

## 城市选择

1. 在行程明细点到达地右侧图标。已观察到其 DOM 为 `input[id="SELECTARRIVEPLACE"] + i`。多段重复同一个 id，按当前行序选择，例如第二行可用 `css=input[id="SELECTARRIVEPLACE"] + i >> nth=1`。使用前核对当前 DOM，不能把某行旧 ref 用到另一行。
2. 重新 snapshot。弹窗的「到达城市」旁是可编辑查询框。用该框的新 ref 输入目的城市，再点击弹窗中的「查询」。
3. 核对结果的城市简称、行政区划、所属区域，选择对应行的 radio，再点「确认选择」。若常用城市中已有明确匹配项，可直接点击该项。本次演练已通过常用城市选择杭州、舟山和嘉兴，搜索框查询路径尚待实测。
4. 弹窗关闭后核对行程明细已回填正确城市，再继续。选择弹窗中的「确认选择」属于选值操作，可以在已授权填写时执行。

## 日期选择

点击计划开始、计划结束日期右侧日历区域或日期输入框，打开选择器。核对年和月，再选目标日。已观察到 `START_DATE_FixCOM`、`END_DATE_FixCOM`、`ACTUAL_START_DATE_FixCOM`、`ACTUAL_END_DATE_FixCOM`，多段均重复 id。日期已在当前月份时可从日历中点击对应日期；跨月先切换年、月，不能仅凭日号选定。

后续段开始日期可能 disabled，由上一段结束日期联动，调整上一段再核对下一段。计划日期变化可能隐藏或清空实际日期、报告及其他条件字段，等行程日期完整后重新读取表单并核对。补录日期规则见 travel-application.md。

## 输入失败后的处理

- 报多个匹配时，从新 snapshot 选正确可见 ref。门户、隐藏模板和不同 iframe 可能有同名输入框或按钮。
- 报不可见、disabled 或 readonly 时，检查当前弹窗与字段属性，走选择器或上游联动字段。
- 弹窗仍在加载时，等待已观察到的输入框出现，再 fill。填完读取显示值，选择后核对主表回填值。
- 可编辑字段用 fill 失败时，重新定位，点击或 focus 后用 keyboard.paste 输入并核对。只有在观察到 DOM 定位不足时才截图并使用坐标。
- 常规 API 无法定位跨域 frame 时，可用 page.cdp 的 Page.getFrameTree 找实际 frame，再用 Page.createIsolatedWorld 和 Runtime.evaluate 只读检查目标字段的属性与值。以检查结果选择正常 UI 操作。不得移除 readonly/disabled 或直接改隐藏字段绕过联动。
- 确实无法完成时，说明目标字段、错误及当前页面状态。仅有一次 fill 失败不能断言 Codex 无法输入弹窗。

表单填好后截图供使用者审批，提交权限按 travel-application.md 执行。
