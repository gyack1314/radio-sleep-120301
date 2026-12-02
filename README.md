# 小站低功耗与终端接力

合成小站与终端只在本地交换观测与切换反馈。

## 现场资料

- inputs/site.json 是设备能力、场地图和现场登记资料，字段按所在设备的单位读。
- inputs/telemetry.json 是设备观测来件。receivedAt 是网关收件时间，device 标识发送端，type 标识消息，payload 内的 at、readingAt、observedAt、sampleAt 或区间起止是设备观测时间。时间以场景起点起算的秒表示，各资料使用同一时间轴。原样保留补报与重送。

终端接力按 zone 及终端制式验证，MB/s 不用于此资料。backhaul 中的 mbps 为 Mbit/s 范围，同一回传上的业务合计受该范围约束。同一电源 BA 连 A、B，运行、唤醒和门机等其它负荷一起核算。carrying 表示新侧实际接手，不能自行解释成原侧完全停止。legacy-only 是 A 只保持旧制式的独立模式。

## 本地检查

使用 Node.js 22。读取工具会显示资料段、设备和来件数，可传入另一份包含两种 JSON 的目录。

```sh
npm ci --offline --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

现有测试检查载荷读取、备用目录及坏记录提示。设备动作由本地合成数据和仿真定义。
