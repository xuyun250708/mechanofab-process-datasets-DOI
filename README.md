# Thermoplastic Injection Molding and Tooling: Bilingual Vocabulary and Process Annotation Guide

**模具与热塑注塑：双语术语与工序标注指南**

Dataset version / 数据版本: **1.0.0** · Example schema / 示例规范: **1.0.0**

This reference dataset pairs 28 English–Simplified Chinese terms with four constructed annotation examples. It shows how to record tool design and manufacture, mold trials, thermoplastic molding, and part inspection without confusing the tool, part, and insert or treating a drawing requirement as a measurement. Insert molding, overmolding, and two-shot molding are adjacent concepts; terminology can overlap in industry usage. This dataset does not describe liquid silicone rubber molding, compression molding, vacuum casting, or metal die casting.

本资料包含 28 个英中术语和 4 个自编标注示例，说明如何记录模具设计与制造、试模、热塑注塑和制件检验，并区分模具、制件、制件嵌件，以及图纸要求与实测。嵌件注塑、包胶和双色／双料注塑作为相邻概念；行业用词可有重叠。本数据不覆盖液态硅胶成型、模压、真空复模或金属压铸。

## Files / 文件与字段

| File | Meaning / 含义 |
|---|---|
| `terms.csv` | UTF-8, one term per row. `id` is a public key scoped to this dataset; `category` is a teaching group (`process`, `tooling`, `material` for material or component roles, `characteristic`); `en`/`zh` and `definition_en`/`definition_zh` are parallel labels and definitions; `reference` resolves in `SOURCES.md`. / 每行一个术语；ID、类别、双语词名和定义、出处编号。 |
| `examples.jsonl` | UTF-8, one example per line; `steps` is the known order in that example. Step IDs are local to each example. `term_id` points to the vocabulary; `object` names what the step concerns; `materials` gives roles and labels for that step only. `claim` is optional and marks a design requirement only in this release. / 每行一个例子，工序 ID 仅在该例内有效；对象、材料角色、可选的设计要求标记均在工序内记录。 |
| `example.schema.json` | JSON Schema for a single example line; use `terms.csv` to check referenced IDs and categories. / 单条示例结构；术语引用与类别另用 CSV 核对。 |
| `SOURCES.md`, `CITATION.cff` | Background references and citation metadata. / 背景参考与引用元数据。 |

## Annotation rules / 标注规则

1. **Record the step and its object.** A mold trial concerns tooling and trial parts; production molding concerns the part. The worked sequence is illustrative, not a mandatory production workflow. / **工序与对象同时记录。** 试模关注工装和试模件；成型记录制件。示例流程并非强制生产顺序。
2. **Keep roles local to the step.** Tool steel in a tooling step does not describe the molded part. A threaded insert incorporated into a part is not a replaceable mold insert. A known material family is not evidence of a grade. / **材料用途按工序归属。** 模具钢不是注塑件材料；留在制件里的螺纹嵌件不是模具镶件；知道材料族并不等于知道牌号。
3. **Separate requirements, observations and ratings.** Treat a drawing limit as a requirement. A measured deviation requires an observation and an explicit comparison basis for that feature. A press rating applies to the machine, not to a dimension of the part. No measured or rated values are included here. / **区分设计要求、实测和额定值。** 图纸限值属于要求；实测偏差需同时有观测结果和同一特征的比较基准；注塑机额定值不是制件尺寸能力。此版本不含实测或额定数值。
4. **Leave unobserved details unset.** `materials: []` means no material information is stated for that step, not a material-free process. An omitted `claim` is not a passing inspection. / **缺失不推定。** 空材料数组表示该工序未记录材料；未写 `claim` 不等于检测合格。

## Method and limits / 方法与局限

Definitions use newly written wording for a small, editorial selection of concepts. The examples are synthetic teaching records built to contrast correct annotation with common misreadings; they were not sampled from manufacturing operations. Use them for bilingual terminology, documentation and schema examples, not for benchmarking, statistical inference, tolerances, machine settings, compliance, supplier comparisons, or quoting. The glossary is not a normative standard or an exhaustive taxonomy.

词条按教学目标选取并重新撰写；示例是为说明正反标注而构造的记录，不来自真实生产抽样。适用于双语查词、文档与结构示例，不用于统计、能力判定、公差推荐、设备设置、合规判断、供应商比较或报价。本词表不是行业标准或全量分类体系。

## Citation and live references / 引用与案例入口

To cite this snapshot, use the [Zenodo version DOI](https://doi.org/10.5281/zenodo.25676134). The [MechanoFab standard injection molding page](https://www.mechanofab.com/capabilities/processes/standard-injection-molding) is the related process page. For current public cases see [MechanoFab Lab](https://www.mechanofab.com/lab) and the [MCP access guide](https://www.mechanofab.com/developers/mcp). Live cases change over time; cite the individual case page with an access date. They are not part of this dataset. / 固定资料用该版本 DOI 引用；官网标准注塑页是相关工艺入口。线上案例随时间变化，请引用个案页并标记访问日期。线上案例不属于本数据集。

MechanoFab licenses the original contents of this dataset under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Linked third-party sources and live case material are outside its scope. / MechanoFab 本数据集原创内容采用 CC BY 4.0；不覆盖外链资料或动态案例。
