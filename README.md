# Model datasheets

公开模型价表与能力表。网关通过 HTTPS 读取 `main` 分支中的 JSON 文件。

| 数据 | 编辑源文件 | 网关直链 |
| --- | --- | --- |
| 价格 | [pricing.json](./pricing.json) | [Pricing Datasheet URL](https://raw.githubusercontent.com/yangshun2005/oneai-datasheet/main/pricing.json) |
| 参数 | [model-parameters.json](./model-parameters.json) | [Model Parameters URL](https://raw.githubusercontent.com/yangshun2005/oneai-datasheet/main/model-parameters.json) |

## 更新

1. 在仓库中搜索模型键，核对 `provider` 和 `mode`。每个模型占一行，修改时保留其他字段。大文件若超出网页预览限制，可用 Git 客户端编辑后提交。
2. `input_cost_per_token` 与 `output_cost_per_token` 的单位是 USD/token。每百万 token 0.20 美元对应 `0.0000002`。单独核对缓存、分时和长上下文费率。
3. 修改参数表时，按供应商实际能力更新 `supports_*`、`supported_endpoints` 和 `model_parameters`。
4. 校验 JSON，审阅改动后合入 `main`。确认上方直链已返回新版，再触发网关同步。回滚时还原对应提交并重新同步。

**本仓库公开可读。** 只提交允许公开的数据。不得写入密钥、客户资料、内部采购价或协议折扣。

## 来源

初始快照来自 Bifrost 的[公开价表](https://getbifrost.ai/datasheet)及[公开参数表](https://getbifrost.ai/datasheet/model-parameters)，只调整了换行和缩进。此后由仓库维护者更新，不自动跟随上游。
