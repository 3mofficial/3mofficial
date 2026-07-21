# 量化研究与数据工程作品集

**中文** | [English](README_EN.md)

**量化策略研究 · 数据工程 · 可复现研究**

我关注白盒、可解释、可复现的量化研究流程：明确数据契约与信息可得时点，使用严格的时间序列验证，并通过失败关闭的数据质量检查阻止错误结果进入下游。技术实践覆盖 Python、ClickHouse、Kafka 和分析型数据管线。

## 代表项目

| 项目 | 展示重点 |
| --- | --- |
| [全天候量化研究平台](https://github.com/3mofficial/all-weather-research-platform) | 白盒多资产风险分散、合成宏观状态、数据质量闸门、因果 Walk-Forward 与成本核算 |
| [资金费率机器学习研究框架](https://github.com/3mofficial/funding-rate-ml-research) | 因果特征、防未来数据泄漏、扩展窗口验证、可解释机器学习基线 |
| [数字资产行情数据管线](https://github.com/3mofficial/crypto-market-data-pipeline) | 公共接口采集、确定性分页、字段标准化、数据质量闸门、ClickHouse 表设计 |
| [BTC 方向预测研究框架](https://github.com/3mofficial/btc-direction-research) | 波动率自适应三分类、Purged Walk-Forward、样本外分类评估 |
| [横截面多因子组合实验室](https://github.com/3mofficial/cross-sectional-factor-lab) | 截面去极值与标准化、因子合成、组合换手、交易成本与回撤 |

公开项目均为可复现的脱敏作品集版本，只使用公共或合成数据，不包含密钥、账户连接、实盘下单、私有基础设施、私有数据或生产参数。

## 技术关注

- 量化研究：因子构造、时间序列验证、防数据泄漏、回测边界
- 数据工程：行情采集、数据质量、ClickHouse、批流数据处理
- 工程治理：显式契约、自动化测试、失败关闭、可审查交付
