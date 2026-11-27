# 同济高数同步测试卷复查

时间：2026-11-27 13:34（Asia/Taipei）。

改动文件：`references/同济高数/同步测试卷/01-函数与极限-A卷.md` 至 `08-期中同步测试-B卷.md`、`同济高数同步测试卷.tex`、`A4/同济高数同步测试卷.pdf`、`iPad/同济高数同步测试卷.pdf`。源目录按项目规则保存在本地。

32 张 HEIC 均由 FFmpeg 解码并经 RapidOCR 识别；横向存储照片按正文方向旋转，逐图检查全部可见题目、选项和小问。IMG_2190 另补局部 OCR，公式以原图复查为准。全部八卷各 17 题，源照片与题号覆盖表见该目录 `README.md`。导数与微分 B 卷第 5 题题干与选项分居 IMG_2175、2176，题目出处同时标注两图。

TeX 由校对后的 Markdown 转换而成；所有数学内容为原生公式，未以原图裁片代替题干。两版各 273 页、145 个书签，136 题均各占一页并紧接对应解析。逐页文字坐标检查通过：题号与出处、星号同基线，正文未越界。最短演算留白为 A4 384.8 bp、iPad 151.1 bp。编译日志无警告、缺字、Overfull 或 Underfull。

以下图片均由本次最终编译 PDF 新生成，文件非空。使用 PyMuPDF 渲染比例 1.4；本次未进行 iPad 实机验证。

| 页面路径与页码 | 页面尺寸 | 渲染视口 | 图片文件 | 观察结果 |
| --- | --- | --- | --- | --- |
| `references/同济高数/同步测试卷/A4/同济高数同步测试卷.pdf` 第 42 页 | A4，595.3×841.9 bp | 834×1179 px | `tongji-calculus-a4-choices.png` | 四个选项完整，两个分段函数的分式与区间可读；题干在上方，下方保留演算区。 |
| 同一 A4 PDF 第 200 页 | A4，595.3×841.9 bp | 834×1179 px | `tongji-calculus-a4-limit-question.png` | 两个幂式极限分段独立排版，指数、分式和极限下置条件清楚，出处及难度与题号同行。 |
| `references/同济高数/同步测试卷/iPad/同济高数同步测试卷.pdf` 第 199 页 | 800×600 bp，4:3 | 1120×840 px | `tongji-calculus-ipad-condition-solution.png` | 提问、提示、推导和检查各自成段；最大值取得位置的条件说明、证明及反例完整，无裁切。 |
| 同一 iPad PDF 第 269 页 | 800×600 bp，4:3 | 1120×840 px | `tongji-calculus-ipad-parameter-solution.png` | 参数导数为原生上下分式，极值、凹凸方向及拐点对应清楚，文字和页脚无重叠。 |

![A4 分段函数选项](tongji-calculus-a4-choices.png)

![A4 幂式极限题面](tongji-calculus-a4-limit-question.png)

![iPad 条件辨析解析](tongji-calculus-ipad-condition-solution.png)

![iPad 参数曲线解析](tongji-calculus-ipad-parameter-solution.png)
