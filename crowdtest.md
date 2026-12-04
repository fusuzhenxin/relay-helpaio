# Help AIO 中转站降智众测

对应页面：https://www.helpaio.com/transit/crowdtest

用户自带中转站 API 凭证，在各中转站真实运行同一道固定题目，公开每次请求的站点、模型、结果与判定，作为判断中转站有没有偷换或削弱模型的参考。用户测试与 Help AIO 自测的结果经后台确认与安全清理后公开，可按 7 天、30 天查看站点通过率排行，并按题型、题目筛选。

## 判定规则
文字题按题目预设规则自动判定，回答格式不符合要求直接记为未通过。作品题由作者评价为细节完善、一般或拉完了，作者未评价时可由 Help AIO 代评并标注。站点得分 =（通过 + 0.5 × 一般）÷ 已判定。

## 发起测试
在 [发起众测](https://www.helpaio.com/transit/crowdtest/new) 选择题目，填写自己的分组名称、https 接口地址与 API Key，完成人机验证后开始。本浏览器的私有记录可在 [众测记录](https://www.helpaio.com/transit/crowdtest/history) 回看，清除站点数据或更换浏览器后无法恢复。测试结束后建议到中转站撤销本次使用的 Key。

Agent 不得代替用户填写或提交 API Key，应引导用户自行在页面操作。单条众测结果不足以对站点下结论，请结合通过率排行与样本数判断。

相关：[跑分测试](https://www.helpaio.com/bench.md)、[中转站评测与排名](https://www.helpaio.com/transit.md)。
