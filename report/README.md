# 实验报告：基于 NumPy 的 OpenCLIP 图文检索

本目录是基于深圳大学实验报告模板编写的最终报告，在 Overleaf 上用 **XeLaTeX** 编译。

| 文件 | 说明 |
| --- | --- |
| `main.tex` | 报告源文件（SZU Experiment Report Template，XeLaTeX） |
| `main.pdf` | Overleaf 编译产物，共 10 页：封面 1 页 + 正文 8 页 + 批阅页 1 页 |
| `verification.txt` | `python test.py --check` 的完整输出 |
| `results.json` | 报告第 4 节数值与检索结果的原始记录 |
| `figs/vit_overview.png` | ViT 结构示意（模板附图） |
| `figs/similarity_matrix.png` | 10 个演示图文对的余弦相似度矩阵（报告图 2） |
| `figs/patch_grid.png` | 预处理图像与 49 个 patch 的编号（补充分析图，正文未引用） |
| `figs/retrieval_margins.png` | 10 个演示查询的 Top-1/次高分（补充分析图，正文未引用） |

## 编译

把 `main.tex` 和 `figs/` 上传到 Overleaf，编译器选择 **XeLaTeX**。模板默认使用
Overleaf 自带的 `Noto Serif CJK SC`；没有该字体的本机环境会回退到 TeX Live 的
Fandol 字体。

## 说明

本目录不属于题目要求的六个 Python 文件；它只包含报告及验证记录。模型代码和运行方式见
项目根目录的 `README.md`。
