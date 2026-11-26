# 校招推荐函的定向核验与撤回的交换资料

就业指导中心提供分岗位的推荐核验，院系提供资格与委托证明，招聘网站回报实际领取与后续引用。

basis 为 identity 时只授权校验结论，excerpt 才包括函件片段。聘用关系和委托的日期为自然日，起止日期均在范围内。委托可独立说明指定实践的代签权，明确否认委托的证明自指名的原范围追溯生效。院系负责人负责核对实践确由签署人或有权委托人负责。
各操作的 target 是核验编号。proposed、ready 仅表明网站收到了拟办理的核验；claimed 表示对应岗位已领取一次。citation 是已领取内容被用于岗位评审的回执。withdrawn 表示没有领取后已关停，already_claimed 是无法收回的既有领取，notified 表示该网站已登记后续失效提示。

已开通的来源流为 `faculty`、`placements`。除 target 外，各操作的报文字段如下。

- `submit-verification` 的提交字段为 `opening`、`basis`、`proof`。
- `claim-result` 的提交字段为 `verification`、`opening`、`payload_ref`。
- `withdraw-verification` 的提交字段为 `verification`、`submission_request`。
- `notice-invalid` 的提交字段为 `opening`、`verification`、`claim`。

## 本地联调端

地址默认是 `http://127.0.0.1:8091`。交换格式为 UTF-8 JSON。来源编号的作用域由上面的业务约定定义。各来源的 `sequence` 只表示该来源的送达次序，从 1 开始，和业务时刻无关。

- `GET /feeds/{stream}?after=0&limit=20` 返回当前可见的 `items`、`cursor` 和是否还有可见页的 `has_more`。`after` 为上次已收到的序号，`limit` 可取 1 至 100。每一条有 `kind` 和 `data`。按同一位置重读可以看到原报文。
- `POST /operations/{action}/{request_id}` 提交该操作。JSON 中带 `target` 及该操作约定的字段。请求号在同一操作内唯一，重送相同随附值不会执行第二次，改变报文则返回 409。请求号和来源名采用 URL 单段，避免斜杠。
- `GET /operations/{action}/{request_id}` 查询回执，正面回执有 `action`、`request_id`、`target` 和 `status`。提交返回 503 时，外方可能已受理。查询暂时返回 404 只有“查不到证明”的含义，业务最终拒绝以相应明确回执为据。
- `POST /lab/advance` 接受包含正整数 `steps` 的对象。它只推进联调端送达阶段，不修改任何业务日期。阶段从 0 开始。清空联调应另用一个数据库文件，保留该文件重启可继续查询既有回执。

`materials/partner.json` 内的 `feeds` 记录可供演练的来源报文，`visible_at` 是联调的最早送达阶段。`actions` 记录提交字段与外方回执。各操作可以为特定 `target` 单独设定延迟等传输条件。目录内资料均为合成内容。
