# 地下综合管廊的班组进退场与失联清点

## 现场口径

gallery 给仓入口与共享通道。reader 的 seen 无方向，paired 提供 from/to。clock 时间以演练秒，读头独立 boot。roster 中 accepted 是接班责任，roll 的 assembled、left 是人员实地确认，no-admit 不是人已撤出。

capacity 的 slots 是已配置的作业班组额度，有人失联不能将其班组名额视为已交回。W 到 E 的内部通道两仓共用；N 无共用读取或入口。transfer 中 accepted 表示新领班确认接该人，不能替代集合点证明。

## 本地终端

使用 Node.js 24 及 npm，现场资料为合成数据。启动时输出本地端口 port。每个终端可使用单独的 JSON 资料文件。第二个参数可指定本机端口。

    node tools/local-site.mjs inputs.json
    npm test

GET /observations 按 stream 指定资料中顶层数组，cursor 为已读取条数，size 为页长（1 至 100）。响应包含原 records、下一游标 next 与 complete。游标仅反映传输位置，同一游标重复读取不会推进任何设备动作。

POST /receipt 接收含 id、payload 的 JSON，先把收到的对象输出到终端，再以 HTTP 202 回同 id 的 received。该回执仅证明字节已收到，真实现场与业务进度分别由各端资料给出。

## 下一次办理的合成资料

handover-scenario.json 中 before 是共用前序。每次单独选一组后续，和已有历史资料分开回放。at 为同一合成时钟。一条共用通道的现场关闭不含人员已经撤出。两方接受新的保管范围后才能变更清点责任。新班从独立入口进入不占用原班待清额度，但若它请求实际借用旧班范围，就须查当地通路和保管回执。
