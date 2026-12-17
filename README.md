# Model datasheets

公开模型价表与能力表。网关通过 HTTPS 读取两份 JSON。下表直链跟随 `main` 分支。要固定版本，请将两条直链的 `/main/` 同时替换成同一个完整的 Git 提交哈希，避免混用不同版本的价格和参数。

| 数据 | 编辑源文件 | 网关直链 |
| --- | --- | --- |
| 价格 | [pricing.json](./pricing.json) | [Pricing Datasheet URL](https://raw.githubusercontent.com/yangshun2005/oneai-datasheet/main/pricing.json) |
| 参数 | [model-parameters.json](./model-parameters.json) | [Model Parameters URL](https://raw.githubusercontent.com/yangshun2005/oneai-datasheet/main/model-parameters.json) |

## 更新

1. 在仓库中搜索模型键，核对 `provider` 和 `mode`。每个模型占一行，修改时保留其他字段。大文件若超出网页预览限制，可用 Git 客户端编辑后提交。
2. `input_cost_per_token` 与 `output_cost_per_token` 的单位是 USD/token。每百万 token 0.20 美元对应 `0.0000002`。单独核对缓存、分时和长上下文费率。
3. 修改参数表时，按供应商实际能力更新 `supports_*`、`supported_endpoints` 和 `model_parameters`。
4. 校验 JSON，审阅改动后合入 `main`。核对两条实际使用的直链与提交内容，触发网关同步并检查生效值。固定版本回滚时，将两条直链一起切回上一版本并重新同步。

**本仓库公开可读。** 只提交允许公开的数据。不得写入密钥、客户资料、内部采购价或协议折扣。

## 来源

初始快照来自 Bifrost 的[公开价表](https://getbifrost.ai/datasheet)及[公开参数表](https://getbifrost.ai/datasheet/model-parameters)，只调整了换行和缩进。此后由仓库维护者更新，不自动跟随上游。

## 如何判断一条记录能否用于计费

- 先匹配供应商、模型版本、服务地区、部署范围和请求类型。同名模型跨渠道的价格和能力可能不同。
- 对已核对的记录，`catalog_evidence` 给出 `checked_on`、`urls` 和核对状态。标记为 `verified` 的字段有对应的公开资料。标记为 `partial` 时，先读 `note` 了解限制。未标记的上游记录不在本次核对范围。
- `pricing.json` 用 `price_basis=public_list` 表示公开刊例基准，`estimate` 表示网关存在简化、换算或沿用历史值。遇到 `no_current_exact_match` 应重新核定具体版本，不能据此报价。使用人民币费率时保留原币和汇率假设，美元换算值不随汇率自动更新。
- 网关按支持的顶层定价字段计算。核对 `catalog_rates` 中的币种、计价单位、分档、缓存和思考模式，再判断计算结果能否用于对账。该字段仅供查询。以 [Qwen Plus 新加坡区](https://www.alibabacloud.com/help/en/model-studio/qwen-plus) 为例，输入超过 256K 或开启思考时，基础输出单价无法覆盖所有情形。
- `model-parameters.json` 中的 `context_length` 是总上下文，输入与输出共用时不能直接把两项上限相加。`catalog_limits` 补充思考模式、向量维度及音视频限制。未公开或未核实的上限可能缺省。请同时维护价格表中重复的长度字段。
- 模型能力取自公开文档。接入权限、在线可用性和供应商最终账单需要单独确认。同步只读取已提交的 JSON，无法自动发现供应商调价。
