# 上手案例：30 日复购率，为什么不能直接用 3÷6？

这是一份**纯合成演示数据**，不含真实客户，也不代表真实业务收益。计算结果由仓库现有 `cohort_repurchase.py` 实际执行产生；助手组织答案的措辞可能因宿主和模型不同而变化。

## 问题与输入

> 截至 2026 年 2 月 15 日，1 月首购客户的 30 日复购率是多少？请区分观察期完整和不完整的客户，说明分子、分母与局限。

[下载输入 JSON](demo-repurchase-input.json) · [查看脚本实际输出](demo-repurchase-result.json)

全部时间均为北京时间 00:00。首购范围为 `[2026-01-01, 2026-02-01)`，统计截止为 `2026-02-15 00:00+08:00`；复购窗口为首购后经过的 30×24 小时，含边界时刻。

| 演示客户 | 首购 | 第二笔有效订单 | 截止时观察满 30 日？ | 30 日内已复购？ |
| --- | --- | --- | --- | --- |
| A | 1 月 1 日 | 1 月 10 日 | 是 | 是 |
| B | 1 月 2 日 | 无 | 是 | 否 |
| C | 1 月 3 日 | 2 月 10 日 | 是 | 否，第二笔超出窗口 |
| D | 1 月 5 日 | 2 月 4 日 | 是 | 是，恰好位于窗口边界 |
| E | 1 月 25 日 | 2 月 1 日 | 否 | 已观察到复购 |
| F | 1 月 28 日 | 无 | 否 | 尚未观察到，不能判定最终未复购 |

演示中已知这就是每位客户的全部购买历史，因此 `history_complete=true`。真实业务中不能仅因“导出了最近一个月”就声明历史完整。订单均为按截止时点规范化后的有效独立订单，没有取消、退款、重复行或跨渠道身份冲突。

## 计算结果与解释

- 同期群共 **6 人**：成熟客户 **4 人**，未成熟客户 **2 人**。
- 成熟客户中有 **2 人**在 30 日内复购，因此**成熟客户 30 日复购率为 2÷4=50%**。
- E 虽已复购，但观察期尚未完整，不混入成熟客户的分子；单独记录为“未成熟已复购 1 人”。
- `3÷6` 也恰好是 50%，但它混合了不同观察成熟度，不能据此声称完整同期群的最终复购率已确定。这个例子刻意展示：数字相同，不代表统计含义相同。
- 未核验未来退款与历史修订的稳定性，因此 `bounds_policy=unverified`，脚本不输出完整同期群最终比率的上下界。

这是截止时点的观察快照。成熟客户可能偏向更早首购的人群；不能默认其表现代表整个同期群，也不能由复购率推断发券会有效。

## 方式一：让助手执行

在已启用本 Skill、具备文件读取及 Python 执行能力的宿主中，上传输入 JSON，发送：

```text
请使用 data-analysis-general，读取我上传的 demo-repurchase-input.json。
按文件中的首购范围、截止时间与 30 日窗口，执行包内固定复购计算脚本。
请给出成熟/未成熟人数、成熟复购率、分子分母，以及不能下结论的部分。
不要将演示数据解释为真实业务成果；如果无法运行 Python，请明确说明，不能声称已经执行。
```

本 JSON 已按方法契约归一化。换成自己的 CSV/Excel 时，应先确认客户身份、独立订单、退款规则和完整历史，再转换输入；仅有汇总销售额不能复原这些信息。

## 方式二：直接复现计算

需要 Git、Python 3.9+ 和可用的 IANA 时区数据库。在终端运行：

```bash
git clone https://github.com/hzzhaoyang/data-analysis-general.git
cd data-analysis-general
python3 scripts/cohort_repurchase.py demo-repurchase-input.json
```

成功时退出码为 `0`，输出应包括：

```json
{
  "status": "ok",
  "counts": {
    "cohort_customers": 6,
    "mature_customers": 4,
    "mature_repeat_customers": 2,
    "immature_customers": 2,
    "immature_observed_repeat_customers": 1
  },
  "mature_repeat_rate": 0.5,
  "full_cohort_rate_bounds": null
}
```

上面是关键字段节选，完整结果见[实际输出](demo-repurchase-result.json)。脚本还会提供输入哈希、方法版本及警告，便于核对。完整规则见[复购方法](references/cohort-repurchase.md)。

[返回首页](README.md) · [反馈问题](https://github.com/hzzhaoyang/data-analysis-general/issues)
