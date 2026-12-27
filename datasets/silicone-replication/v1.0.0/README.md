# Silicone-Tool Vacuum Casting: Bilingual Vocabulary and Process Annotation Guide

硅胶复模（真空浇注）：双语术语与工序标注指南

Version / 版本: 1.0.0 · MechanoFab · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Separates the master, silicone tool and resin replica and marks undocumented operations as unknown. The dataset contains 20 English–Simplified Chinese terms and three synthetic examples.

区分母模、硅胶工装和树脂复制件，不推断未记录的工序。 共含 20 条英中术语和 3 条自编示例。

## Files and scope / 文件与边界

- terms.csv: stable local IDs and bilingual definitions; the source column refers to SOURCES.md. / 稳定词条 ID 与双语释义，来源见参考文件。
- examples.jsonl: ordered steps with named objects and optional material roles; see example.schema.json. Missing evidence remains unknown. / 工序对象、顺序及可选材料角色分别标注；缺失证据不推定。
- CITATION.cff: machine-readable citation metadata. / 机器可读的引用信息。

The examples represent no customer, supplier or actual measurement. Use them to annotate manufacturing workflows, not to infer process capability, tolerances, recommended settings or conformance. / 示例不含客户、供应商或实际观测，适用于工序标注，不用于推断制造能力、公差、建议设置或合格状态。

Cite [Zenodo version DOI](https://doi.org/10.5281/zenodo.25678771). The [official dataset guide](https://www.mechanofab.com/lab/datasets/silicone-replication) and [MCP access guide](https://www.mechanofab.com/developers/mcp) are separate from this snapshot.

The license covers the original files only, not linked references or live cases. / 许可不覆盖外链参考资料及动态案例。
