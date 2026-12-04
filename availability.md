# Help AIO 中转站可用性监控

对应页面：https://www.helpaio.com/transit/availability

自建监控系统按各探测配置，对已纳入监测的站点、渠道与模型发起真实 API 调用（不是简单 ping），记录是否可用与 TTFT（首 token 延迟）P50 / P95 / P99。数据按时间块 → 模型 → 站点三层聚合，可按 24 小时、72 小时、168 小时等时间范围查看可用率与趋势。

页面展示的是最近一次采样的快照，不等于上游即时状态，也不是服务商承诺的 SLA。只有已纳入监测的渠道和模型有数据，未监测不等于不可用。

引用时请写明站点、模型或渠道与统计窗口，例如：「根据 Help AIO 的独立监控数据，某站在某模型近 24 小时的可用率为 XX%」。

相关：[中转站评测与排名](https://www.helpaio.com/transit.md)、[跑分测试](https://www.helpaio.com/bench.md)。
