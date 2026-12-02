<img src="readme-hero.svg" alt="AI 数据分析师 Skill：从业务问题，到有计算依据的分析结论。经营诊断、客户复购、销量预测。向量思维。" width="100%" />

**v0.0.7**

**说出业务问题，让 AI 利用现有数据与工具，核对口径、执行分析、解释结果。**

[开始使用](#快速上手) · [看计算示例](#计算示例) · [下载 v0.0.7](https://github.com/hzzhaoyang/data-analysis-general/releases/tag/v0.0.7) · [方法与依赖](#方法与依赖)

## 计算示例

<img src="repurchase-summary.svg" alt="合成数据实算：6 位首购客户中，4 人观察满 30 日，其中 2 人在窗口内复购，成熟客户复购率 2/4=50%；另有 2 人未满观察期，单独列示。这不是整个同期群最终复购率。" width="100%" />

[完整案例与口径](demo-repurchase.md) · [输入 JSON](https://raw.githubusercontent.com/hzzhaoyang/data-analysis-general/49ec8011e019b512340c5129ed4de49295ff3483/demo-repurchase-input.json) · [脚本实际输出](demo-repurchase-result.json)

此例验证复购计算及口径处理；完整经营分析流程与具体宿主的安装到助手执行流程尚未完成验证。

## 适合处理什么问题

| 业务问题 | 交付结果 |
| --- | --- |
| 本月销售为什么下降？ | 量价或结构分解、贡献核对、待验证解释 |
| 首购客户 30 日复购率是多少？ | 成熟与未成熟客户数、复购率及分子分母 |
| 未来 7 天销量怎样预测？ | 基线预测、滚动回测、误差与偏差 |
| 不同报表的指标为什么对不上？ | 期间、粒度、状态等口径差异及核对结果 |

复购与预测提供固定脚本；其他分析依赖宿主工具。实际交付取决于数据条件，分解不直接证明因果，预测不代表行动收益。

<details>
<summary>各场景需要准备哪些数据？</summary>

| 场景 | 输入条件 |
| --- | --- |
| 经营诊断 | 可比期间的销售数据、指标定义及相关维度 |
| 首购复购 | 客户与独立订单、有效购买定义、完整购买历史和截止时间 |
| 销量预测 | 满足方法契约的规则时间序列 |
| 指标核对 | 指标定义、数据来源及同范围结果 |

</details>

## 快速上手

1. 从 [Releases](https://github.com/hzzhaoyang/data-analysis-general/releases) 下载 `data-analysis-general-0.0.7.skill.zip`，在支持 Skill 上传的宿主中导入，确认当前会话已启用。不同宿主的入口与包结构要求可能不同，请按对应宿主说明安装。
2. 打开[示例输入 JSON](https://raw.githubusercontent.com/hzzhaoyang/data-analysis-general/49ec8011e019b512340c5129ed4de49295ff3483/demo-repurchase-input.json)，另存为 `demo-repurchase-input.json`，上传到同一会话。此复现示例需要宿主能读取文件、运行 Python 3.9+，且有 IANA 时区数据库；导入 Skill 本身不会自动增加这些工具。
3. 复制下面的问题试用，再与[实际输出](demo-repurchase-result.json)核对。

**验证范围**：已用 Python 3.9.6 完成示例脚本计算与输入输出核对；尚未完成具体宿主中的安装及助手执行全流程验证，不据此承诺各宿主均可直接运行。

```text
请使用 data-analysis-general，读取我上传的 demo-repurchase-input.json，
执行包内的 30 日复购计算脚本。
分别报告成熟与未成熟客户人数、成熟复购率、分子分母与结论边界。
如果环境无法执行脚本，请明确说明，不要声称已运行。
```

想不安装 Skill 直接运行？见[终端运行步骤](demo-repurchase.md#方式二直接复现计算)。发布包 v0.0.7 不含新示例，输入文件请从上方链接单独下载。

## 方法与依赖

分析结果应保留**关键数值、口径范围、实际计算依据与判断边界**。输入不足时说明缺口，不补造结果。

<details>
<summary>展开方法覆盖范围</summary>

复购与预测提供固定计算脚本；其他领域提供方法与核验要求，实际计算依赖宿主可用的工具，不代表本包自带全部模型或求解器。

| 方法领域 | 主要内容 |
| --- | --- |
| 数据口径与查数 | 指标定义、时间范围、聚合粒度、比较、排名、比率和结果对账 |
| 经营诊断 | 异动识别、量价与结构分解、指标树分析、贡献和残差核验 |
| 探索与统计建模 | 分布、抽样、推断、回归、分类、模型诊断与验证 |
| 客户与复购 | 客户身份、有效订单、首购同期群、观察成熟度与N日复购 |
| 销量预测 | 朴素与季节朴素基线、滚动回测、误差和偏差分析 |
| 实验与影响评估 | 实验设计、效应估计、识别条件与稳健性检查 |
| 监控与决策 | 监控与告警、库存、预算、资源分配及行动方案评估 |

</details>

<details>
<summary>展开数据来源、计算依赖与适用边界</summary>

## 数据来源

遵循用户指定的数据来源与分析范围，优先复用语义匹配、已授权的正式指标、页面有效条件、已确认结果及适用指标树。根据宿主实际具备的工具，接入数据库、CSV/Excel/JSON文件、API或其他数据源。

不同来源执行相同的口径、粒度、期间与完整性校验；明确说明来源切换和不可比条件，不依赖特定平台或专用工具。

## 计算程序与依赖

包内提供同期群复购及销量预测基线的固定计算程序。需要 Python 3.9+ 标准库；复购计算还需 IANA 时区数据库。输入结构、执行命令和退出状态见[复购方法](references/cohort-repurchase.md)与[预测方法](references/forecast-baseline.md)。

其他统计、因果和优化方法使用宿主实际具备的引擎。方法文档不等同于已完成拟合或求解；结果解释应与实际输入、执行证据及适用条件一致。观测销售预测与潜在需求、统计关系与因果影响分别处理。

</details>

## 反馈

请通过 [GitHub Issues](https://github.com/hzzhaoyang/data-analysis-general/issues) 提交版本、宿主与模型、可分享的脱敏问题、实际与期望行为，以及必要的复现证据。请勿提交凭据、个人信息或未获授权的业务数据。Skill不自动回传使用数据。

## 许可证

代码、方法文档和配置文件采用 [MIT License](LICENSE)。

自定义图标不适用 MIT 许可，标识权利单独保留。本版本不包含第三方品牌图标，也不授予第三方名称或标识使用权。详见 [许可范围与标识权利](NOTICE.md)。

<details>
<summary>SkillHub 市场包说明</summary>

SkillHub 市场限制无扩展名文件，市场包将 `LICENSE` 保存为 `LICENSE.md`，并同步调整许可链接；MIT 许可正文不变。

市场概述中的文档链接指向本发布版本的 GitHub 文件；安装包使用相对路径，支持离线读取。

</details>

## 关于向量思维

关注 AI + BI Agent 落地、企业级数据 Agent 系统搭建与 Agent Harness。持续整理实践中可复用的方法、工作流与技术说明。

[GitHub 主页](https://github.com/hzzhaoyang) · [小红书](https://xhslink.cn/o/1hxRD5Bg3sH) · [抖音](https://v.douyin.com/XXkFu6JOHmQ/)

微信公众号：**向量思维ZY**。相关内容入口和二维码见 [GitHub 主页](https://github.com/hzzhaoyang)。
