## [2026-12-10 22:28] 扩编三套高数资料的例题手册

- **需求/问题描述**
  > 纳入 27302 阶段模拟卷、302 数学二分节真题集和李林高数上册分节题集的全部题目，按参考页编排大量例题、变式和引导思考。

- **实际实现的功能与改动**
  - 收录 186、234、419 道原题，共 839 道。以 56 个小题型组织 141 道例题与 698 道变式，题干后接先想、提示、推导和答案，题型末附反思。
  - 两套分节题集采用原生 LaTeX 解析。27302 在 TeX/PDF 中引用保留公式层的原解析片段，Markdown 附 186 张完整解析图，另附 6 张真题题图。
  - 实际编译 723 页 800×600 bp 横屏 PDF，核对全部原题题号、画布尺寸、文字边界、62 个书签和 839 个原题跳转。18,173 个 Markdown 公式通过 KaTeX，23 项现有仓库测试通过。
  - 编译器提示 27302 输入 PDF 的版本高于输出 PDF 版本。成品逐页检查通过，186 个原解析的入手角度均可从成品提取。

- **涉及文件**
  - `output/高数模拟卷解题手册/` 内的 Markdown、TeX、iPad PDF 和引用插图
  - `README.md`、`memory/` 下的计划、进度、验收和注意事项

- **Git 提交**　`b4ada87 docs: expand calculus handbook to all three question banks`，已推送至 `origin/main`。

---

## [2026-12-10 22:02] 高数模拟卷解题手册

- **需求/问题描述**
  > 参考例题书的组织方式，详细整理高数模拟卷出现的小题型，交付 Markdown、TeX 和 iPad 4:3 横屏 PDF。

- **实际实现的功能与改动**
  - 将 27302 五套阶段卷、补充练习和中值定理三套阶段卷共 222 道题归入 35 个小题型。逐类编写入手问题、提示、例题推导、答案和反思，提供按题型和按原卷题号的双向索引。
  - 编译 42 页横屏 PDF，逐页检查 800×600 bp 尺寸、文字边界、47 个书签和 331 处原题索引跳转。675 个 Markdown 公式通过 KaTeX，45 项数学复验和 23 项仓库测试通过。

- **涉及文件**
  - `output/高数模拟卷解题手册/高数模拟卷解题手册.md`（773 行）
  - `output/高数模拟卷解题手册/高数模拟卷解题手册.tex`（1,150 行）
  - `output/高数模拟卷解题手册/iPad/高数模拟卷解题手册.pdf`
  - `README.md`、`memory/` 下的计划、进度、验收和注意事项

- **Git 提交**　`eda896e docs: add calculus mock-exam solution handbook`，已推送至 `origin/main`。

---

## [2026-11-13 21:55] 清理高数做题本的原页链接

- **需求**：去掉题目下方的原 PDF 页码链接。
- **实际结果**：从本地 Markdown 移除 746 条原页链接及开头的链接说明。
- **验证**：其余内容逐字节一致，保留 746 条题面与示例和 24 个图示，2,676 个公式通过 KaTeX 渲染。
- **涉及文件**：`references/27李林880/md/【做题本】平板版27考研李林辅导讲义（高数）.md`。
- **Git 提交**：`f8a6163 docs: record removal of calculus PDF page links`。

---

## [2026-11-13 21:53] 逐题复核 27 李林高数做题本

- **需求**：逐题核对已有 Markdown 与平板版原 PDF。
- **实际结果**：对全部 746 个题面页执行第二次数学 OCR，结合原图复核差异和高风险公式。原位修正 43 页的题面或公式，核实首轮标出的四页，保留原图供查阅。
- **验证**：14 章、746 条题面与示例、选择题选项及 24 个图像链接通过检查，2,676 个数学表达式通过 KaTeX 语法检查。两次 OCR 一致的部分未逐式人工核对。
- **涉及文件**：`references/27李林880/md/`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`。
- **Git 提交**：`eb27bcc docs: record Li Lin calculus OCR proofreading`。

---

## [2026-11-13 21:33] 逐题转录 27 李林高数做题本

- **需求**：将平板版高数辅导讲义逐题 OCR 为 Markdown，保存到源文件旁的 `md` 文件夹。
- **实际结果**：覆盖第 2–747 页，按 14 章和原题号整理 746 条题面及示例，附原页链接和 24 张题面或图示。交付文件保存在本地 `references/27李林880/md/`。
- **验证**：检查了题序、选择题选项和链接，2,682 个数学表达式通过 KaTeX 语法检查。4 处标为待核对并附原题图像。
- **涉及文件**：`references/27李林880/md/`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`。
- **Git 提交**：`af8360b docs: record Li Lin calculus OCR delivery`。

---

## [2026-11-12 14:33] 继续逐题校对往年模拟卷

- **需求/问题描述**：
  > 继续校对指定作者的数一、数二题面，只保留标题和题目。
- **实际实现的功能与改动**：
  - 完成往年选填超越数一第六至第十卷 80 题的校对，原位更新紧凑、留白两版。
  - 修复概率分布表、积分上下限、求和下标及伴随矩阵符号；检查题序及每卷四十个选择项，547 个数学表达式通过 KaTeX 渲染。
  - 其余往年选填尚待逐题复核，进度已保存至 memory/progress.md。
- **涉及文件**：
  - `references/302模拟27md/往年模拟卷选填精选/【A4紧凑】数一模拟卷选填精选.pdf.md`
  - `references/302模拟27md/往年模拟卷选填精选/【A4留白】数一模拟卷选填精选.pdf.md`
  - `memory/progress.md`、`memory/verify.md`
- **Git 提交**：当前目录没有 Git 仓库，无法提交或推送。

---

## [2026-11-10 11:49] 清理远端仓库

- **需求/问题描述**：
  > 克隆 `OyamaMeek/codex-question-bank`，将远端 `main` 的文件替换为本地 `docs`、`memory` 和 `output`。

- **实际实现的功能与改动**：
  - 将三个目录复制到克隆副本，移除 `601`、`README.md` 和根目录 `.DS_Store`，共删除 21 个旧文件。
  - 暂存文件树仅有三个指定目录，共 12 个文件。`git diff --cached --check` 通过，`output` 与本地原件逐文件比较一致。
  - 普通推送成功。通过 `git ls-remote` 确认远端 `main` 指向清理提交。

- **涉及文件**：
  - `601/`、`README.md`、`.DS_Store`（删除）
  - `docs/`、`memory/`、`output/`（加入）

- **Git 提交**：`6cdb149a757549d29e7b07ac6edd48edbbaad49c chore: replace repository contents with project deliverables`。

---


## [2026-11-10 23:46] 编写题库 README

- **需求/问题描述**：
  > 为题库编写 README。

- **实际实现的功能与改动**：
  - 添加真题集和阶段模拟卷的下载入口，说明各版式、教材范围及 LaTeX 编译方式。
  - 核对 README 中的相对链接、主要 PDF 的版式及真题集的节数和题量。

- **涉及文件**：
  - `README.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`551d624f281f2faa4a33148af58760f95b866f45 docs: add question bank README`。

---


## [2026-11-10 23:59] 将 README 改为 GPT 试题库总览

- **需求/问题描述**：
  > 说明仓库收录 GPT 生成的试题，并将考研数学归入独立专题。

- **实际实现的功能与改动**：
  - 在首页介绍 GPT 试题和整理后的真题资料，将下载、练习范围和编译说明归入考研数学专题。
  - 核对标题层级及 9 个原有相对链接，确认链接均指向 Git 跟踪的文件。

- **涉及文件**：
  - `README.md`
  - `docs/CHANGELOG.md`

- **Git 提交**：`631abfc55ecb85f845999e955829ebdfbbbb2636 docs: organize README by question bank topic`。

---


## [2026-11-11 00:03] 自动发布 LaTeX PDF

- **需求/问题描述**：
  > 推送后编译本次改动影响的 TeX，发布 PDF 和简短中文说明。版本从 `v0.0.1` 逐次递增，达到 `v0.0.999` 后等候批准。

- **实际实现的功能与改动**：
  - 在 `main` 启用串行发布工作流，按推送差异编译受影响的 TeX，附件上传成功后公开 Release。同一次运行重试沿用草稿或跳过已发布的版本。
  - 八项回归测试通过，五份现有 TeX 均通过 Tectonic 0.17.0 编译。工作流静态检查单独核对了 `actionlint` 尚未支持的 `queue: max`。
  - GitHub Actions 首次运行成功。安装工作流的推送未修改 TeX，编译和发布步骤均跳过，远端尚未使用 `v0.0.1`。

- **涉及文件**：
  - `.github/workflows/release-tex.yml`、`.github/scripts/release_tex.py`、`.github/scripts/test_release_tex.py`
  - `.gitignore`、`README.md`、`memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：`829d693157071059f48e9275646aee774d09a0b5 feat: publish changed LaTeX documents as PDFs`。

---

## [2026-11-09 23:19] 批量提取李林题本 PDF

- **需求/问题描述**：
  > 将 `27李林880做题本（先保存后打开）` 中的 PDF 提取为 Markdown，保存到 `27302模拟`。

- **实际实现的功能与改动**：
  - 保留相对目录结构，为 63 份 PDF 分别生成 Markdown，每页附原 PDF 页码链接。
  - 验证了文件对应关系和 16,915 个页段的编号、链接及正文格式。11,250 页使用文字层，5,661 页使用本机 OCR，4 页标记为无可提取文字。
  - 两份《27李林880删减题汇总》原 PDF 的第 6 页均有对象引用警告，两份 Markdown 均保留该页的 OCR 文字和原页链接。数学公式请以原页为准。

- **涉及文件**：
  - `27302模拟/**/*.md`（63 份）
  - `memory/`（任务计划、进度和验证记录）

- **Git 提交**：当前目录没有 Git 仓库，无法提交及推送。

---

## [2026-11-09 23:42] 批量提取 09–26 年考研数学真题与解析

- **需求/问题描述**：
  > 按上次的方式将 `考研数学一二三09-26年真题&解析` 中的 PDF 转成 Markdown，保存到 `302真题`。

- **实际实现的功能与改动**：
  - 保留目录结构和原文件名，生成 151 份 Markdown，每页附原 PDF 页码链接。
  - 核对了 7,404 个页段的编号、链接和正文。7,398 页使用本机 OCR，6 页使用 PDF 文字层，每页均有提取文字。97 份 PDF 中出现读取警告的 677 页已在对应页段标记。
  - 《2026考研数学（一）答案解析》的首页写的是“2025 年考研数学一”，保留原文件名和页内年份。

- **涉及文件**：
  - `302真题/**/*.md`（151 份）
  - `memory/plan.md`、`memory/progress.md`

- **Git 提交**：当前目录没有 Git 仓库，无法提交及推送。

---

## [2026-11-10 07:59] 编排 27302 阶段模拟卷

- **需求/问题描述**：
  > 从 `27302模拟` 选取《工科数学分析基础》第三版上册第一章至第二章第四节范围内的题目，按考研题型编成 LaTeX 试卷，保存至 `output`。

- **实际实现的功能与改动**：
  - 选取 22 道题，编为单选 10 道、填空 6 道、解答 6 道，满分 150 分。LaTeX 逐题注明出处，并编译为四页 A4 试卷。
  - 复算客观题，检查解答题所用知识和 22 条出处页码。Tectonic 编译成功，核对 PDF 的题序、分节、页码和文字边界。

- **涉及文件**：
  - `output/27302阶段模拟卷.tex`（新增 204 行）
  - `output/27302阶段模拟卷.pdf`（新增 4 页）
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：当前目录没有 Git 仓库，无法提交及推送。

---

## [2026-11-10 10:05] 扩充 27302 阶段模拟卷

- **需求/问题描述**：
  > 沿用第一章至第二章第四节的范围，编排更多试卷并尽量收录题库中的范围内题目。

- **实际实现的功能与改动**：
  - 新增第二至第五卷，每卷 22 道、满分 150 分，另收录 76 道补充练习。按原题和小问去重，逐题标注出处。
  - 核对各卷题型、分值、来源页码及范围内解法。编译为 22 页 A4 PDF，检查了题号、页码、文字边界和各卷书签。

- **涉及文件**：
  - `output/27302阶段模拟卷（第二至五卷及补充练习）.tex`（新增 735 行）
  - `output/27302阶段模拟卷（第二至五卷及补充练习）.pdf`（新增 22 页）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：当前目录没有 Git 仓库，无法提交及推送。

---

## [2026-11-10 10:36] 按教材分节编排 302 数学二真题

- **需求/问题描述**：
  > 根据《工科数学分析基础》第三版上册大纲逐节归类 302 真题，在 `output` 交付 LaTeX。不要自行安装 TeX 编译器。

- **实际实现的功能与改动**：
  - 收录 2009–2026 年数学二 18 份原卷，共 408 题。236 题归入教材四章 19 节，172 题按多元微分、二重积分、曲率及线性代数列入附录。
  - 保留逐题原卷裁片、考点、题号和 PDF 页码。核对题型、原卷题序、两道跨页题的续页、410 个裁片的内容和 LaTeX 引用。未安装、未调用 TeX 编译器。

- **涉及文件**：
  - `output/302数学二分节真题集.tex`（新增 656 行）
  - `output/302-question-facsimiles.pdf`（410 页题面资源）
  - `.gitignore`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：当前目录没有 Git 仓库，无法提交及推送。

---

## [2026-11-10 12:06] 编排 302 数学二 iPad 横屏版

- **需求/问题描述**：
  > 新增 iPad 4:3 横屏版。每页上方放一道题，下方留空，每节开头整理对应教材定理。

- **实际实现的功能与改动**：
  - 生成 432 页 PDF 与同顺序的 LaTeX 源稿。408 道题各占一页，两道跨页题的续题与题干同页。19 个教材节各有定理页，保留四个附录分组。
  - 核对 85 条编号定理及教材页码、410 个题面裁片、题页留白、29 个书签和 894 个内部链接。PDF 直接生成，未安装或调用 TeX 编译器。

- **涉及文件**：
  - `output/302数学二分节真题集（iPad横屏版）.pdf`（新增 432 页）
  - `output/302数学二分节真题集（iPad横屏版）.tex`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：`23da9f44541b5dcc275b94ee01b186e194b28d38 feat: add iPad landscape question bank`。

---

## [2026-11-10 12:38] 将 302 数学二真题转录为原生 LaTeX

- **需求/问题描述**：
  > 将 302 真题写成可编辑 LaTeX，按《工科数学分析基础》第三版上册分节，另提供 iPad 4:3 横屏一题一页版。

- **实际实现的功能与改动**：
  - 转录 2009–2026 年 408 道题，包括题干、公式、选项和小问。六道图题用 10 幅 TikZ 矢量图表达。
  - 上册 19 节共 234 题，保留节首 113 条定理和要点。174 道上册范围外的题按考点归入附录。每题保留原卷年份、题号和 PDF 页码。
  - 验证 432 页横屏 PDF 的题序、页面比例、留白、无嵌入图片和 455 个内部链接。验证 A4 入口生成 89 页，题序与横屏版一致。使用应用自带的 TeX 运行环境，无缺字或溢出警告，未安装编译器。

- **涉及文件**：
  - `output/302数学二分节真题集（原生LaTeX横屏版）.tex`（新增 5144 行）
  - `output/302数学二分节真题集（原生LaTeX横屏版）.pdf`（新增 432 页）
  - `output/302数学二分节真题集（原生LaTeX常规版）.tex`（新增 4 行）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`

- **Git 提交**：`d6e1216ea9368dee11399e44ee8c10799d2150a6 feat: transcribe math questions into native LaTeX`。

---

## [2026-11-10 12:51] 修正 302 真题集极限排版

- **需求/问题描述**：
  > 将趋近条件排到 `lim` 正下方，题面不再显示原卷 PDF 页码。

- **实际实现的功能与改动**：
  - 横屏版与 A4 版共用极限排版，两个题头均移除原卷 PDF 页码。LaTeX 源稿保留原卷定位信息。
  - 两版编译成功，均无缺字或溢出警告。核对了 2017 年第 3 题的 8 个极限条件位置、全书 408 道题的顺序及原卷页码移除情况。横屏版为 432 页，A4 版为 89 页。

- **涉及文件**：
  - `output/302数学二分节真题集（原生LaTeX横屏版）.tex`（+3 / -3）
  - `output/302数学二分节真题集（原生LaTeX横屏版）.pdf`（432 页）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`

- **Git 提交**：`8b1f9612491f6aa98c933e2c1f070cd4a8479296 fix: center limit conditions in the question bank`。

---

## [2026-11-10 13:06] 统一 302 真题集两版题头

- **需求/问题描述**：
  > 将年份、题号和知识点排成同一行的小号灰字，A4 常规版同步更新，覆盖现有交付文件。

- **实际实现的功能与改动**：
  - 调整横屏版与 A4 常规版共用的 LaTeX 源稿，原路径更新横屏 PDF。A4 编译产物仅用于验证。
  - 两版均编译通过。逐题验证 408 道题的题头颜色、字号、基线和顺序，复核极限条件位置、原卷页码及内部链接。

- **涉及文件**：
  - `output/302数学二分节真题集（原生LaTeX横屏版）.tex`（+2 / -3）
  - `output/302数学二分节真题集（原生LaTeX横屏版）.pdf`（432 页）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`

- **Git 提交**：`d2781a8dd47cfe18d5197271e6098d9ae3d4c15a fix: unify question headings across layouts`。

---

## [2026-11-10 13:11] 删除旧版 iPad 横屏真题集

- **需求/问题描述**：
  > 删除原卷截图排版的旧版 iPad 横屏真题集，并同步到远端仓库。

- **实际实现的功能与改动**：
  - 删除旧版 PDF 和 LaTeX 源稿。检查了引用和删除范围，核对原生版及共用裁片资源的校验值。
  - 通过 Git 核对远端 `main` 的提交及文件树，确认两份旧版文件均已删除，历史版本仍可恢复。

- **涉及文件**：
  - `output/302数学二分节真题集（iPad横屏版）.pdf`（删除 432 页）
  - `output/302数学二分节真题集（iPad横屏版）.tex`（-649 行）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：`ad4bdcb23aaf359f8910f257590b03c7ba4e6c13 chore: remove obsolete iPad question bank`。

---

## [2026-11-10 13:19] 规定在原路径更新已有文件

- **需求/问题描述**：
  > 将修改后直接覆盖原文件的要求写入 `AGENTS.md`。

- **实际实现的功能与改动**：
  - 在第 7 节规定在原路径更新已有文件。需要副本、备份或版本文件时，以用户明确要求为准。

- **涉及文件**：
  - `AGENTS.md`（+1 行）

- **Git 提交**：当前目录没有 Git 仓库，无法提交及推送。

---

## [2026-11-10 13:35] 合并 27302 阶段模拟卷 iPad 版

- **需求/问题描述**：
  > 合并两份 27302 阶段模拟卷，制作每页一道题、下方留白的 iPad 4:3 版。

- **实际实现的功能与改动**：
  - 合并第一至五卷及补充练习。保留原题号和分值，设置六个分组书签。
  - Tectonic 编译通过，最终日志无缺字或溢出警告。逐题核对题面文本和页序，验证 186 页均为 800 × 600 点，每页下方至少留白 375 点，书签均指向正确页面。未进行截图或 iPad 实机验证。

- **涉及文件**：
  - `output/pdf/27302阶段模拟卷（iPad横屏版）.pdf`（新增 186 页）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：`842c3ef69b28dd9ed4178270052aff2c5401612b feat: add merged iPad practice exam`。

---

## [2026-11-10 18:14] 为 302 数学二真题逐题加入解析

- **需求/问题描述**：
  > 每道题后附详细解析，写明入手角度，题目与解析分别分页。

- **实际实现的功能与改动**：
  - 为 408 道题补写入手角度、推导及答案，解答题覆盖各小问。两版均在对应题目后一页开始解析。
  - 核对原卷或配套解析后，修正了题面中部分漏录的指数、积分上限、导数符号和选项顺序。
  - 编译并逐页核对 840 页横屏版和 819 页 A4 版，两版均无缺字或溢出警告。156 道选择题答案与答案表一致。A4 PDF 仅用于编译和分页验证。

- **涉及文件**：
  - `output/302数学二分节真题集（原生LaTeX横屏版）.tex`（+4303 / -31）
  - `output/302数学二分节真题集（原生LaTeX横屏版）.pdf`（原位更新为 840 页）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：`22d22704a021a665e52ed250286d9c6822c89cd3 feat: add worked solutions to every exam question`。

---

## [2026-11-10 18:23] 将带解析的数学二真题集限定为教材上册

- **需求/问题描述**：
  > 只保留《工科数学分析基础》第三版上册涵盖的内容。

- **实际实现的功能与改动**：
  - 保留四章 19 节的定理与要点以及 234 道真题和解析。移除范围外的 174 道题、解析及目录项，更新封面总题数和横屏页题号。
  - 按教材大纲核对节名和起始页，逐题比对保留题面与解析。横屏 488 页、A4 471 页均编译通过，解析在对应题目后一页，目录链接和书签有效。

- **涉及文件**：
  - `output/302数学二分节真题集（原生LaTeX横屏版）.tex`（+235 / -4079）
  - `output/302数学二分节真题集（原生LaTeX横屏版）.pdf`（原位更新为 488 页）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：`59e8a54f8827f3734ea42fdfc101818cd592a9da chore: limit question bank to the upper volume`。

---

## [2026-11-10 23:26] 为 27302 阶段模拟卷添加逐题解析

- **需求/问题描述**：
  > 在每道题后单独附详细解析，说明如何入手。题目和解析分开分页。

- **实际实现的功能与改动**：
  - 为第一至五卷及补充练习的 186 道题分别编写入手角度、演算或证明和答案，覆盖解答题各小问。每道题翻一页即见对应解析。
  - 编译解析并验证 372 页均为 4:3 横向。比对原题文字和几何位置，确认原有手写区保留，六个书签跳转有效。未进行截图或 iPad 实机验证。

- **涉及文件**：
  - `output/pdf/27302阶段模拟卷（iPad横屏版）.pdf`（原位更新，新增 186 页解析）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`

- **Git 提交**：`02c3daee420a5320b27b1e9bd9059252f8a9d9aa feat: add worked solutions to the iPad mock exams`。

---

## [2026-11-10 23:44] 统一 LaTeX 分数与教材记号

- **需求/问题描述**：
  > 将 `output` 中 LaTeX 算式的分数改为上下排列，检查数学写法，沿用教材中的英文术语。

- **实际实现的功能与改动**：
  - 改写可编辑题面、解析及定理中的斜杠分数，统一极限下标、微分号、自然常数和定理术语。原生 A4 入口读取共用源稿，裁片版的知识点名称按教材更新。
  - 5 个入口均通过 Tectonic 编译。第一卷 4 页，扩充模拟卷 22 页，原生真题横屏版 488 页、A4 版 471 页，裁片版 63 页。扫描五份源稿，可编辑算式无斜杠分数。核对两种原生版的 234 道题、逐题解析和内部跳转，通过 PDF 字形坐标确认 2012 年第 10 题解析中的分数上下排列。裁片版编译使用 Git 副本中的原卷资源，编译器提示 PDF 版本和重复页锚点。未做截图检查。

- **涉及文件**：
  - `output/27302阶段模拟卷.tex`、`output/27302阶段模拟卷（第二至五卷及补充练习）.tex`
  - `output/302数学二分节真题集.tex`、`output/302数学二分节真题集（原生LaTeX横屏版）.tex`
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`

- **Git 提交**：`f13c25523eb43256691c59d5db6fe966c6089789 fix: standardize LaTeX fractions and textbook notation`。

---

## [2026-11-11 21:58] 转换 302模拟27 题面

- **需求/问题描述**：
  > 将李林、张宇、合工大、超越、武忠祥、李艳芳的题面转成 Markdown，图片文字使用 OCR，解析暂缓。

- **实际实现的功能与改动**：
  - 保留源目录层级及原 PDF 页码。合集按书签或目录筛选指定卷次，题解合订本按分界提取试题页。
  - 转换 60 份 PDF 的 4,950 页，生成 865 段 OCR 文本。检查全部原页链接、输出编码及题面范围，无失败页或空白页。

- **涉及文件**：
  - `references/302模拟27md/`（60 份题面 Markdown 和 1 份转换报告）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`

- **Git 提交**：当前工作目录没有 Git 仓库，未提交。

---

## [2026-11-12 14:44] 校对张宇往年八套数一、数二选填

- **需求/问题描述**：
  > 校对张宇八套数一、数二各八卷。
- **实际实现的功能与改动**：
  - 对照两科紧凑版第 71–94 页，逐题校对 256 题，原位更新紧凑及留白两种版式的题面。
  - 修正分段函数漏项、积分限、单侧极限、向量与矩阵分量、导数阶数及概率选项上划线，补全图题文字描述，保留各科原选项顺序及来源写法。
  - 两科留白版第 140–187 页与紧凑版的正文文字层一致，嵌入图示数据哈希一致。四份 Markdown 各有 128 道张宇八套题及 320 个选项，逐卷与校对稿一致，其他作者分组哈希未变；1463 个独立数学表达式通过 KaTeX 检查，无警告。
  - 未独立复算全部答案，未继续其他作者的校对。
- **涉及文件**：
  - `references/302模拟27md/往年模拟卷选填精选/【A4紧凑】数一模拟卷选填精选.pdf.md`
  - `references/302模拟27md/往年模拟卷选填精选/【A4留白】数一模拟卷选填精选.pdf.md`
  - `references/302模拟27md/往年模拟卷选填精选/【A4紧凑】数二模拟卷选填精选.pdf.md`
  - `references/302模拟27md/往年模拟卷选填精选/【A4留白】数二模拟卷选填精选.pdf.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
- **Git 提交**：`937f7e5c052370e37fede71c2825f7bf7a663416 chore: manage project at repository root and save proofread exams`，已推送至 `origin/main`。

---

## [2026-11-11 22:08] 精简 302模拟27 题面 Markdown

- **需求/问题描述**：
  > 题面 Markdown 只保留标题和题目。

- **实际实现的功能与改动**：
  - 原位整理 60 份题面。保留卷次、题型、题号、题干、选项和小问，去掉页码、原页链接、OCR 标签、代码框、封面目录、考试说明和水印。移除单独的转换报告。
  - 用同版文字层核对李林六套卷截图中第 14、15 题的公式。两份 A3 试卷分半页 OCR，按原题序合并。检查 60 份文件格式及合集卷数。

- **涉及文件**：
  - `references/302模拟27md/`（原位更新 60 份题面 Markdown）
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`

- **Git 提交**：当前工作目录没有 Git 仓库，未提交。

---

## [2026-11-12 14:51] 在项目根目录管理 Git 仓库

- **需求/问题描述**：
  > 将当前目录设置为 Git 仓库，按既有规则提交并自动推送校对结果。
- **实际实现的功能与改动**：
  - 将 remote-checkout/.git 迁至项目根目录，保留历史、origin 和 main，移入既有 README 和 GitHub Actions。迁移前工作区干净，HEAD 与远端均为 64700e1。
  - 合并两处开发及验证记录，记录正确仓库位置，加入缓存、原始 PDF、环境文件与日志的忽略规则。
  - 将四份包含张宇八套校对结果的选填 Markdown、项目规则与相关记录纳入提交。其他既有资料及缺失的裁片 PDF 不纳入本次提交。
  - 复查题面结构和 1463 个数学表达式；发布脚本与工作流保持原内容。
- **涉及文件**：
  - `.gitignore`、`AGENTS.md`、`docs/CHANGELOG.md`、`memory/` 的五份记录。
  - `references/302模拟27md/往年模拟卷选填精选/` 的数一、数二紧凑及留白四份 Markdown。
- **Git 提交**：`937f7e5c052370e37fede71c2825f7bf7a663416 chore: manage project at repository root and save proofread exams`，已通过远端引用核对推送成功；本条哈希补记由后续文档提交保存。

---

## [2026-11-12 14:54] 停止跟踪 references 目录

- **需求/问题描述**：
  > references 不纳入 Git。
- **实际实现的功能与改动**：
  - 将整个 `/references/` 加入 `.gitignore`，取消四份已跟踪 Markdown 的索引记录，保留本地资料。
  - 对比取消跟踪前后的文件 SHA-256，检查忽略规则和索引中没有 references 文件。
- **涉及文件**：
  - `.gitignore`、`memory/gotchas.md`、`memory/progress.md`、`docs/CHANGELOG.md`。
  - `references/302模拟27md/往年模拟卷选填精选/` 中四份 Markdown（取消跟踪）。
- **Git 提交**：`2f3cdb1fc6bfee1600df49d5f96d5601c93435d8 chore: keep references local and untracked`，已推送并核对远端 main；哈希补记由后续文档提交保存。

---

## [2026-11-12 20:13] 为数学二分节真题增加难度及详细解析

- **需求/问题描述**：
  > 每道题增加一至五星难度，各节由易到难排序；面向基础薄弱的学习者写清条件、方法依据、推导与检查，并修正分数排版。
- **实际实现的功能与改动**：
  - 为全部 234 题增加文字星级，同难度保留原先后次序，显示题序连续，原卷年份、题号及小节归属保留。
  - 逐题扩写已知与目标、方法与条件、推导、结论与检查，补足初次使用的必要术语解释、关键计算、各小问及适用条件；清除紧缩分式和斜杠分数，修正括号命令和缺字。
  - 234 份题干、选项和图形与修改前完全一致。五项回归检查通过，第四章独立复核及 48 项数值检查通过。
  - 横屏和 A4 共用源稿编译成功，分别为 488 页、471 页，日志无缺字、警告或溢出。两版均核对 234 道题和解析、逐题星级、解析分页、23 个书签及文字边界；抽查字形坐标确认上下分式。覆盖现有横屏及 iPad PDF；未进行截图或实机验证。
- **涉及文件**：
  - `output/302数学二分节真题集（原生LaTeX横屏版）.tex`
  - `output/302数学二分节真题集（原生LaTeX横屏版）.pdf`
  - `output/iPad/302数学二分节真题集.pdf`
  - `.github/scripts/test_question_bank.py`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`
- **Git 提交**：`a8e46659df271d2027e6a038826fe477b28d00a6 feat: grade math questions and expand step-by-step solutions`，已推送至 `origin/main`；本条哈希补记由后续文档提交保存。

---

## [2026-11-12 21:23] 编写中值定理阶段三套模拟卷

- **需求/问题描述**：
  > 使用 302模拟27md 中的试题，参考教材上册大纲，截至微分中值定理编成三套稍有难度的模拟卷。采用 LaTeX、上下分式、lim 下置条件，适配 iPad 4:3 横屏，一题一页并留白，下一页提供耐心、严谨的详细解析。
- **实际实现的功能与改动**：
  - 选编李林、张宇、李艳芳、武忠祥的 36 道题或独立小问；每卷 4 道选择、4 道填空、4 道解答，共 100 分，建议 120 分钟。逐题记录作者、卷次、原题号及改编情况。
  - 按教材第一章至第二章 4.2 确定范围，使用导数定义、极限性质和中值定理完成推导。每份解析包括已知与目标、方法与条件、推导、结论与检查，证明逐项说明定理条件。
  - 交付三份独立可编辑 LaTeX 和三份 800×600 bp PDF，每份 25 页，题页与解析页严格交替。题页最少留白分别为 274.3、233.2、213.7 bp；各卷均有 13 个导航书签。
  - Tectonic 编译全部通过，最终日志无缺字、警告或溢出；17 项回归测试通过，覆盖题解结构、关键极限、参数导数、函数关系与数列递推。检查全部页数、题序、题解对应和文字边界，抽查 lim 条件及上下分式的 PDF 坐标。未进行截图或 iPad 实机检查。
  - 保留任务开始前的旧模拟卷文件删除、裁片 PDF 删除及未跟踪 iPad 模拟卷，不将其纳入本次提交。
- **涉及文件**：
  - `output/中值定理阶段模拟卷1.tex`、`output/中值定理阶段模拟卷1.pdf`
  - `output/中值定理阶段模拟卷2.tex`、`output/中值定理阶段模拟卷2.pdf`
  - `output/中值定理阶段模拟卷3.tex`、`output/中值定理阶段模拟卷3.pdf`
  - `.github/scripts/test_mean_value_exams.py`、`README.md`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
- **Git 提交**：`763b2e294e7c7396e975a405689fe7bb09301c00 feat: add three mean-value theorem mock exams for iPad`，已普通推送至 `origin/main`；本条实际哈希通过后续文档提交保存。

---

## [2026-11-12 22:17] 线性代数第七版 OCR 提取

- **需求/问题描述**：
  > 将 references 中同济大学《线性代数》第七版 OCR 提取成 Markdown，放入线性代数md。
- **实际实现的功能与改动**：
  - 复用本机 Vision 和现有识别缓存，逐页提取 184 页，保存一份 UTF-8 Markdown 至 `references/线性代数md/`，保留原 PDF 页码及链接，共 132,773 字符。
  - 页码连续、184 个原页链接、源文件路径、页段正文及无替换字符断言通过。第 5 页未识别到文字，像素统计接近全白，正文保留说明；其余 183 页均识别出文字。
  - 教材及输出仅保存在本地，不纳入 Git。未逐字、逐式或视觉校对；数学公式仍可能存在 OCR 偏差。
- **涉及文件**：
  - `references/线性代数md/线性代数第七版 (同济大学线性代数第七版).md`（仅本地）。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。
- **Git 提交**：`76b06902ecd1d6006043bd05b43fbe9418a5e3ea docs: record linear algebra textbook OCR extraction`，已普通推送至 `origin/main`；仅提交任务记录，保留已有文件删除和未跟踪文件。本条哈希通过后续文档提交保存。

---

## [2026-11-13 22:47] 编写李林高数上册分节题集

- **需求/问题描述**：
  > 按《工科数学分析基础》第三版上册目录整理指定李林高数讲义的适用题目，使用 LaTeX 上下分式和 lim 下置条件；适配 iPad 4:3 横屏，一题一页、下方留白，下一页写详细解析及思路。
- **实际实现的功能与改动**：
  - 处理 435 条题目与示例，收录 419 条；按教材四章19节编排，跨节题仅收录一次。4.3 无完整对应原题，保留说明；16 条超范围题记录排除理由。
  - 各题保留原章、组别、题号及源稿定位注释，逐题写出入手依据、推导和结论。原图辅助判断的题目已检查；据原 PDF 修正8处公式或条件，原题自身存在的条件疑义在解析说明。
  - 提供独立 LaTeX 源稿、配图与 PDF。原始教材、讲义 Markdown 和 PDF 保持原路径及内容；仅筛选教材上册范围。
  - 最终PDF共843页，全部800×600bp；419组题解分开且下一页开始解析，24个书签有效，题页最少留白149.6bp。第348题解析4页，其余各1页。实际编译日志无缺字、警告或溢出，检查全部页面边界，并抽查lim下标和上下分式坐标。
  - 新增3项回归检查，全部20项项目测试通过。另完成微分、积分及微分方程的数值复核；数值检查用于补验，不代替解析中的证明。
  - 用户授权后查看原页并抽查最终渲染，图片及 Markdown 记录保存于 `.agent/visual/`。未进行 iPad 实机验证。
- **涉及文件**：
  - `output/李林高数上册分节题集.tex`、`output/李林高数上册分节题集.pdf`、`output/lilin-figures/`
  - `.github/scripts/test_lilin_workbook.py`、`README.md`、`.agent/visual/`
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`
- **Git 提交**：`e269fbf445c23377cd381965821ebeeca1d2561d feat: add sectioned Lilin calculus workbook for iPad`，已普通推送至 `origin/main`；实际哈希补记通过后续文档提交保存。保留任务开始前的五个删除、未跟踪 iPad 模拟卷及线性代数校对记录修改。

---

## [2026-11-13 23:23] 校订线性代数第七版OCR全文

- **需求/问题描述**：
  > 对同济大学《线性代数》第七版OCR Markdown进行校对修正。
- **实际实现的功能与改动**：
  - 按版面分别识别正文与公式，按章节逐页对照源PDF，原位修订全部184页，恢复矩阵、行列式、方程组、分式、上下标、不等号、条件及题号。最终302,429字符。
  - 保留184个原页入口和12个必要图像引用。源PDF缺印刷页80，明确标注第三章第15题续文及第16–23题缺失；第124页第28题模糊下标保留原公式图像。87、106页原书疑点保留原式并加校注。
  - 4,312个数学表达式通过KaTeX解析，无解析失败；中文处于数学模式时有兼容性提示。实际文件的页码、链接、图片解码、UTF-8及重点公式回归检查通过。7项矩阵和二次型算例复算通过；5张本地原页核对图片的路径与尺寸检查通过。
  - 教材、校订Markdown和原页图片均仅保存在本地，不纳入Git。未独立证明教材全部结论，未复制全部二维码及装饰图标。保留用户已有删除和未跟踪文件。
- **涉及文件**：
  - `references/线性代数md/线性代数第七版 (同济大学线性代数第七版).md`、同目录 `assets/`（仅本地）。
  - `.agent/visual/linear-algebra-review.md`、`memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`、`docs/CHANGELOG.md`。
- **Git 提交**：`c38e36a06235695b7de298d40465919f2ba87b51 docs: record proofread linear algebra textbook`，已普通推送至 `origin/main`；仅提交校订记录，教材及输出仅保存在本地。本条实际哈希通过后续文档提交保存。

---

## [2026-11-14 10:20] 为李林题集评级、排序并扩写解析

- **需求/问题描述**：
  > 添加一至五星难度，各节由易到难排序，扩写完整解析；难度放在题号与题干之间，单独一行，用小号灰字。
- **实际实现的功能与改动**：
  - 原位更新全部419题，按方法、运算量与推理层数评级，一至五星依次为11、152、226、29、1题。各节稳定升序，同星保留原顺序，显示题号连续。
  - 星号使用9pt灰字，独立排在题号下方、题干上方。419份题干、选项、配图、小问与节归属均与初稿逐题比较一致。
  - 419份解析补足已知与目标、如何入手、逐步推导、结论与检查。展开换元上下限、分部积分、隐式求导、递推收敛、辅助函数来源、定理条件、方程零解和定义区间；保留原题条件疑义。
  - 22项项目测试及10695个数学表达式的严格KaTeX检查通过。补验极限与递推45项、微分33项、积分52项、ODE及跨章35项，并交叉复核六条证明及条件。
  - 最终PDF为858页，全部800×600bp；419题的解析均从紧邻下一页开始，续页保持同号，24个书签有效，题页最少留白117.7bp。逐题检查星号字号、灰度和位置，抽查lim下标及上下分式坐标；日志无缺字、警告或溢出。
  - 重新渲染并查看七张最终页面，更新视觉记录。未进行iPad实机检查。保留任务开始前五个删除及未跟踪iPad模拟卷。
- **涉及文件**：
  - `output/李林高数上册分节题集.tex`（+6385/-3153）、同名PDF。
  - `.github/scripts/test_lilin_workbook.py`、`README.md`、`.agent/visual/lilin-ipad-review.md`及七张渲染图。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`。
- **Git 提交**：`ae058c9ee66f3f5fffc5da28798b0097479fd621 feat: grade Lilin questions and expand complete solutions`，已普通推送至`origin/main`；实际哈希补记由后续文档提交保存。

---

## [2026-11-14 10:26] 调整李林题集难度星号位置

- **需求/问题描述**：
  > 将难度星号移至截图红框，紧靠右侧题源左边。
- **实际实现的功能与改动**：
  - 419 题的 9 pt 灰色星号与题号、题源同行。
  - 重新编译 858 页 PDF，逐页核对星号位置和题解分页，22 项测试通过。视觉抽查包含截图中的第 120 题。
- **涉及文件**：
  - `output/李林高数上册分节题集.tex`、同名 PDF、资料说明及版面核查记录。
- **Git 提交**：`b6e73cbf8aafdc697e315db5bbdca6e75d453126 fix: align Lilin difficulty stars beside sources`，已推送至 `origin/main`。

---

## [2026-11-14 15:21] 记录数学题集与模拟卷排版规范

- **需求/问题描述**：
  > 将 LaTeX 公式、iPad 4:3 排版、题解分页及面向初学者的详细解析要求写入项目 AGENTS.md。
- **实际实现的功能与改动**：
  - 规定上下分式和极限条件下置，每道题单独一页并下方留白，解析从紧接的下一页开始，逐步说明解题线索、方法和推导依据。
  - 逐项核对规范内容，`git diff --check` 通过。
- **涉及文件**：
  - `AGENTS.md`、`docs/CHANGELOG.md`。
- **Git 提交**：`39ca84da0c2057046209cc7dc35b6ff89e052c5d docs: define math workbook layout requirements`，已推送至 `origin/main`。

---

## [2026-11-14 15:23] 规定题集同时保留 A4 和 iPad 版

- **需求/问题描述**：
  > 分页规范要求各保留一份 A4 版和 iPad 版。
- **实际实现的功能与改动**：
  - 规定每套题集或模拟卷各保留一份 A4 版 PDF 和一份 iPad 4:3 横屏版 PDF，两版均一题一页、下方留白，解析从下一页开始。
  - 核对规范措辞和文档差异，`git diff --check` 通过。
- **涉及文件**：
  - `AGENTS.md`、`docs/CHANGELOG.md`。
- **Git 提交**：`9f156437705fd88a8c719547bcbdfbe8534d8b59 docs: require A4 and iPad workbook editions`，已推送至 `origin/main`。

---

## [2026-11-14 23:19] 转录电子科技大学 2026 年数学分析试卷

- **需求/问题描述**：
  > 对 `references/杭电27数分/` 中的试卷逐题 OCR、校对，并按项目要求整理成 TeX。
- **实际实现的功能与改动**：
  - 以截图卷头命名，转录 15 道题及原分值，补写分步解析。第 14、15 题的局部遮挡按上下文补字。第 10 题解释通量的奇点，第 15 题保留原式并在解析说明边界条件和积分变量。
  - 两版共用可编辑题解，分别输出 A4 和 iPad 横屏 PDF。实际编译均为 33 页，核对题解分页、公式、文字边界、留白和书签。22 项项目测试和关键结果独立复算通过。
- **涉及文件**：
  - `output/电子科技大学2026年数学分析试卷.tex`、`output/电子科技大学2026年数学分析试卷（iPad横屏版）.tex`、`output/电子科技大学2026年数学分析试卷.pdf`、`output/iPad/电子科技大学2026年数学分析试卷.pdf`、`memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`。
- **Git 提交**：`d061691bfd62ac3670556b0e52a633b160d57c50 feat: typeset the 2026 UESTC mathematical analysis exam`，已推送至 `origin/main`。

---

## [2026-11-15 21:26] 转录并核对数学分析期中1115

- **需求**
  > 将数学分析期中1115逐题 OCR 为 Markdown，并逐题核对。
- **实际结果**
  - 逐题对照四页原 PDF，转录五部分 30 道题及全部选项和小问。按原文保留题型标题，标记两处公式缺自变量及题型名称差异。
  - 核对 40 个选项、75 分、4 个编号小问及 4 条原页链接。98 个 LaTeX 表达式通过 KaTeX 渲染。
- **涉及文件**
  - `references/数学分析期中1115.md`、`memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。
- **Git 提交** `8fb958cae80c64b21c92f2c0fa9377b2729f5e1a docs: record midterm exam OCR and proofreading`，已推送至 `origin/main`。Markdown 按仓库约定保存在本地 `references/`。

---

## [2026-11-15 21:50] 排版数学分析期中1115并编写详解

- **需求**
  > 按项目要求将已校对的数学分析期中1115转为 TeX。
- **实际结果**
  - 以一份可编辑正文生成 A4 和 iPad 4:3 两版。30 道题共 75 分，每道题独占一页并留出手写区，下一页给出详细解析。
  - 前两组按实际题型命名。第 4 题的正弦和第 18 题 B 项的对数按题意补入自变量，两处原字样在对应解析注明。
  - 两版各 61 页。题序、选项、分页、留白、31 个书签及公式字形位置通过检查，编译无缺字或溢出。关键极限和导数通过独立复算，22 项项目测试通过。
- **涉及文件**
  - `output/数学分析期中1115.tex`、`output/数学分析期中1115（iPad横屏版）.tex`、`output/数学分析期中1115.pdf`、`output/iPad/数学分析期中1115.pdf`。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。
- **Git 提交** `c8d201dfc5207de0d009b9fc1cf521fad054066e feat: typeset the mathematical analysis midterm`。

---

## [2026-11-15 21:54] 选编线性代数前两章三套模拟卷

- **需求**
  > 从本地 302 真题中的数学一、数学二选用原题，按同济第七版前两章范围编写三套模拟卷。
- **实际结果**
  - 选入 12 道完整原题，每卷 4 题、20 分，保留原题型及条件。两科共用题附双题号，各收录一次。
  - A4 和 iPad 4:3 各三份，每卷 9 页。题目独占一页并留出演算空间，下一页给出原题出处和逐步解析。
  - 复算全部题目。核验题解顺序、纸张尺寸、书签、留白和编译日志，22 项仓库测试通过。
- **涉及文件**
  - `output/` 下三套线性代数试卷的 TeX 源稿、A4 PDF、iPad PDF 和共用排版文件 `linear-algebra-exam.sty`。
  - `README.md`、`memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。
- **Git 提交** `011d190484826595e04419457980e8ae1056742a feat: add three linear algebra practice exams`，已推送至 `origin/main`。

---

## [2026-11-15 22:30] 扩充前两章线性代数真题并重编模拟卷

- **需求**
  > 找出本地题库内全部符合前两章范围的数学一、数学二原题，题量足够就编成三套。
- **实际结果**
  - 复核 36 份逐年原卷及配套解析中的早年引录，收录 35 道独立原题，其中保留原有 12 题，补入 23 题。真题索引列出年份、原题号、知识点及卷内位置。
  - 三卷分别为 12、12、11 题，每卷 100 分，含 5 道单选和 2 道完整解答。所有解析只用教材第 1–2 章知识及直接代入。
  - A4、iPad 各三份，每版分别为 25、25、23 页。核验题序、来源、答案、页面尺寸、逐题留白和紧邻的解析页，22 项仓库测试通过。
- **涉及文件**
  - `output/` 下三卷源稿、两种版式 PDF 和 `linear-algebra-exam.sty`。
  - `docs/线性代数前两章真题索引.md`、`README.md`、`memory/` 中的任务记录、`docs/CHANGELOG.md`。
- **Git 提交** `c339a8d88bf4f90ecea866f866aacc2382a6abac feat: expand linear algebra exams to 35 past questions`，已推送至 `origin/main`。

---

## [2026-11-15 22:42] 调整线性代数试卷 TeX 的题头与详解

- **需求**
  > 在 TeX 中把出处移到题目页，出处右侧用文字星号显示难度，并扩写解析。
- **实际结果**
  - 三卷 35 题逐题评级，出处和星号与题号同行。解析补充公式依据、选项排除、参数分支、代入和验算。
  - 在独立目录编译六个入口，检查 35 题的出处与星号、题解分页和留白。第三卷 iPad 版两道长解析有题号续页。22 项仓库测试与补充算例通过。
- **涉及文件**
  - `output/线性代数前两章模拟卷1.tex`、`output/线性代数前两章模拟卷2.tex`、`output/线性代数前两章模拟卷3.tex`、`output/linear-algebra-exam.sty`。
  - `memory/` 相关记录和 `docs/CHANGELOG.md`。
- **Git 提交** `62b0109c64a72e9096e103e71420b9a93b0ce058 docs: expand linear algebra TeX solutions and rate questions`，已推送至 `origin/main`。

---

## [2026-11-15 22:51] 重编并覆盖三卷线性代数 PDF

- **需求**
  > 依据已更新的 TeX 编译，并覆盖原 PDF。
- **实际结果**
  - 覆盖三卷 A4 与 iPad 共六份 PDF。题目页显示出处及右侧星号，解析为扩写版。
  - 六个入口编译通过，逐题检查题头、题解页序、续页和留白，交付文件与验证产物逐字节一致。22 项仓库测试通过。
- **涉及文件**
  - `output/` 和 `output/iPad/` 下六份线性代数模拟卷 PDF。
  - `README.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。
- **Git 提交** `22414b3021cdf99ad56a41e62ce77c088a895e6a docs: rebuild the linear algebra exam PDFs`，已推送至 `origin/main`。

---

## [2026-11-16 06:37] 移出矩阵变换更适合的题目

- **需求**
  > 删除用矩阵变换更简单的题，适应尚未学习矩阵变换的进度。
- **实际结果**
  - 删除初等行列变换、消元讨论、相似对角化和分块相似更直接的题，共 12 道。原卷删题编号为卷一 2、3、12，卷二 2、3、4、5、12，卷三 2、3、6、11。
  - 保留 23 道题，三卷为 9、7、7 题。保留单题分值，卷面分别为 72、64、62 分，更新题号和真题索引。
  - 重编并覆盖六份正式 PDF 及卷一本地预览。核验题面、题号、索引、出处、星号位置、解析分页、留白和编译日志，22 项仓库测试通过。
- **涉及文件**
  - `output/` 和 `output/iPad/` 下三卷 TeX、排版文件及六份正式 PDF。
  - `README.md`、真题索引、`memory/` 中的任务记录、`docs/CHANGELOG.md`。
- **Git 提交** `061342776048645a74c33951c85d631d101cc189 docs: remove matrix transformation questions from the exams`，已推送至 `origin/main`。

---

## [2026-11-16 07:11] 整理 output 目录

- **需求/问题描述**：
  > 分类整理 `output` 中的资料。

- **实际实现的功能与改动**：
  - 按六个系列归类，成品 PDF 放入 `A4/` 或 `iPad/`，LaTeX 源稿与编译资源留在同一系列目录。合并两组逐字节相同的 PDF，编译副产物和卷一本地预览移入 `.question-bank-work/output整理/`。五个原本缺失的文件只迁移已跟踪版本，本地仍保持缺失。
  - 更新 README 下载链接、项目测试和自动发布路径。原内容相同的文件迁移不触发 PDF 发布。
  - 23 项仓库测试通过。核对 26 条 README 链接、18 份成品 PDF 的版式及哈希，19 个 LaTeX 入口从新路径编译成功。
  - GitHub Actions 运行 `43773515662` 成功，发布计划为空，编译和上传步骤依条件跳过。

- **涉及文件**：
  - `output/`、`README.md`、`.github/scripts/`、`.agent/visual/lilin-integrals-source-review.md`、`memory/`、`docs/CHANGELOG.md`。

- **Git 提交**：`d5bb77c1b5ad36d144c10081a8d68c85560b4ca6 docs: organize question bank outputs`，已推送至 `origin/main`。

---

## [2026-11-16 08:56] 记录数学题集的出处、难度与详解规则

- **需求/问题描述**
  > 将截图中的题目出处、难度星号和详细解析要求写入项目 `AGENTS.md`。

- **实际实现的功能与改动**
  - 规定出处与题号在题目页同行，出处右侧紧接一至五个文字星号。解析补充关键中间算式、参数分类依据和各分支、选项排除理由及适用的验算过程。
  - 逐条核对截图要求，`git diff --check` 通过。

- **涉及文件**
  - `AGENTS.md`、`docs/CHANGELOG.md`。

- **Git 提交** `a2f678d721f095c975308b38649ea621007440eb docs: record math question formatting rules`。

---

## [2026-11-18 19:58] 逐题转录与核对同济线代同步测试卷

- **需求**：将同济线性代数同步测试题逐题 OCR 为 Markdown 并核对。
- **实际结果**：对 16 张照片执行本机 OCR，逐题核对行列式和矩阵及其运算两章的 A、B 卷，按原题序转写 68 道题。行列式 B 卷第 13 题保留第三行第三列的原印刷指数并加注。
- **验证**：题号、分值、80 个选项、4 个编号小问和 16 条原图链接通过检查，264 个 LaTeX 表达式通过 KaTeX 渲染。
- **涉及文件**：`references/同济线代/同步测试卷/行列式同步测试.md`、`references/同济线代/同步测试卷/矩阵及其运算同步测试.md`、`memory/`、`docs/CHANGELOG.md`。
- **Git 提交**：`65beaf2e4ed04a797febef1a27f4e16487df747d docs: record Tongji linear algebra test transcription`。题面按 `references/` 规则保存在本地。

---

## [2026-11-18 20:21] 合并同济线代同步测试卷的 TeX

- **需求**：按项目排版要求，将已核对的同济线代同步测试题合进一份 TeX。
- **实际结果**：四卷 68 道题沿用原卷题序与分值，补齐分步解析。题号同行标注原卷、照片编号及难度，题页留出手写演算区。单一 TeX 支持 A4、iPad 4:3 两种版式。
- **验证**：逐题比对 Markdown 与 TeX，核对 80 个选项，复验 124 个数值结果。两版各 137 页、73 个书签，题目和解析页逐对相邻，最小演算留白为 408.4 和 199.7 bp。编译日志无缺字、警告或溢出。23 项仓库测试通过。
- **涉及文件**：`references/同济线代/同步测试卷/`、`memory/`、`docs/CHANGELOG.md`。
- **Git 提交**：`047d36a9948c3283414398fd8a85b07dfb555c06 docs: record the combined Tongji linear algebra tests`。TeX 与 PDF 按本地题源规则保存。

---

## [2026-11-18 20:27] 默认采用引导式数学题解

- **需求**：将类似 Chat 模式的引导式解题设为项目默认写法。
- **实际结果**：新写或修订题解时，先就题目线索提问，再分步提示，最后展开完整推导并按需验算。
- **验证**：核对写作规范、适用范围和文档差异。23 项仓库测试通过。
- **涉及文件**：`AGENTS.md`、`memory/`、`docs/CHANGELOG.md`。
- **Git 提交**：`187998e31154f4893a836b6cfc11c8ed78c8957e docs: default to guided math solutions`。

---

## [2026-11-18 20:38] 重写同济线性代数同步测试卷解析

- **需求**：用引导式写法重写同济线代同步测试题的解析。
- **实际结果**：四卷共 68 道解析逐题加入可动手尝试的问题和提示，复杂题补充第二条提示或推导中的判断问题。原位更新 TeX 以及 A4、iPad 两版 PDF。
- **验证**：核对 68 道题面、80 个选项和 20 道单选答案。124 项数值复验、23 项仓库测试通过。两版各 137 页、73 个书签，逐题检查题解相邻与演算留白，编译无警告。
- **涉及文件**：`references/同济线代/同步测试卷/`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。
- **Git 提交**：`8703588737f43820b678f07974122b7b89aee31b docs: record guided Tongji linear algebra solutions`。TeX 与 PDF 随题源保存在本地。

---

## [2026-11-27 13:34] 逐题识别、复查并排版同济高数同步测试卷

- **需求/问题描述**：
  > 将 `references/同济高数/同步测试卷/` 中的试卷逐题 OCR 并复查，转换为 Markdown，再按项目要求整理为 TeX。

- **实际实现的功能与改动**：
  - 32 张 HEIC 按实际卷头整理为三章及期中 A、B 共八卷、136 题，保留原题号、分值、160 个选项、小问和适用科目标记。
  - 八份 Markdown 逐题附来源、文字难度和引导式解析；生成可独立编译的单文件 TeX，跨页题同时标注题干与选项照片。
  - 保留原题条件，对局部增量、共同最大值取得位置、连接点函数值等疑义在对应解析中分类说明并提供必要反例。
  - 编译 A4 和 iPad 4:3 两版，各 273 页、145 个书签；每题独占一页，下一页开始解析，题号同行包含出处和难度。
  - 1,909 个公式通过 KaTeX，136 道题面及解析与 TeX 生成记录一致，128 项数学复验和 23 项现有仓库测试通过。两版日志无警告、缺字或溢出，全部页序、尺寸、文字边界及题头基线检查通过；最短演算留白为 384.8、151.1 bp。四张新渲染页面检查通过。

- **涉及文件**：
  - `references/同济高数/同步测试卷/01-函数与极限-A卷.md` 至 `08-期中同步测试-B卷.md`、`README.md`、`同济高数同步测试卷.tex`、`A4/同济高数同步测试卷.pdf`、`iPad/同济高数同步测试卷.pdf`，依规则仅保存本地。
  - `.agent/visual/tongji-calculus-review.md` 及四张对应 PNG。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`5d5e9a5a5cd4499bc04ee30590c2e574b1eedfff docs: record Tongji calculus test transcription`，已普通推送至 `origin/main`。仅提交记录和本次渲染检查图，保留原有五处文件删除。

---

## [2026-12-10 11:25] 核对数学分析期中1115题目出处

- **需求/问题描述**：
  > 通过网络检索核对《数学分析期中1115》的题目出处。

- **实际实现的功能与改动**：
  - 整理 30 道题的出处核对表，记录可定位的同题、变式、教材页码及尚待确认的出处。
  - 核对《工科数学分析基础》第三版上册、早期教材与公开试卷。确认第四部分六个小问均可在该教材定位到对应习题。
  - 核对 30 个题号与 TeX 的一致性、Markdown 表格和数学分隔符，以及 28 条本地文件链接与页锚点。

- **涉及文件**：
  - `references/数学分析期中1115题目出处.md`，按 `references/` 规则保存在本地。
  - `docs/CHANGELOG.md`。

- **Git 提交**：`06a63639100a76e311c28956e0e7470d1f712e23 docs: record midterm question source research`。

---

## [2026-12-10 16:06] 核对线性代数期中1122题目出处

- **需求/问题描述**：
  > 沿用数学分析期中卷的查源方式，分析《线性代数期中1122》。

- **实际实现的功能与改动**：
  - 整理 16 道题的出处核对表，给出同济教材题号、早期试卷出处、原题差异和卷面复算结果。
  - 核对试卷题序、题型与 50 分总分，验证 21 条本地引用及其中 18 处教材页码。独立复算四道计算题并回代矩阵方程，确认公开题库该题的所附答案有误。

- **涉及文件**：
  - `references/线代/期中/线性代数期中1122题目出处.md`，按 `references/` 规则保存在本地。
  - `docs/CHANGELOG.md`。

- **Git 提交**：`796c10810a441c714a399abd31e2cef98a66affe docs: record linear algebra midterm source research`。

---

## [2026-12-16 19:03] 同济线代 261216 逐题识别与复核

- **需求/问题描述**：
  > 将同济线代 261216 照片中的题目逐题转成 Markdown 并复核。

- **实际实现的功能与改动**：
  - 按卷整理 170 道同步测试题，按章整理 19 道考研真题。用补图补齐第三章 A 卷第 16、17 题，逐题链接来源，嵌入第四章 B 卷第 2 题图。
  - 对照原图核对题面，单独标注两处原式疑点。检查题序、58 道单选的选项、52 道填空的空位、图片链接和矩阵列数，1,164 个数学片段均通过 KaTeX 渲染检查。

- **涉及文件**：
  - `references/同济线代/261216/` 下的 6 份 Markdown、补图及题图仅保存在本地。
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`f6cf4bbc4ed8f04769f8004e22b2d964b9ba9bca docs: record review of 189 Tongji linear algebra questions`。

---

## [2026-12-16 20:52] 工科数分 302 真题复习卷

- **需求/问题描述**：
  > 在《工科数学分析基础》第三版上册范围内，优先依据复习重点，结合 1115 期中卷及出处表，从 302 真题中选题组卷并交付 Markdown。

- **实际实现的功能与改动**：
  - 选取 2009–2026 年数学二 108 道真题，编成六卷，每卷 18 题、100 分。各题标注原卷年份、题号和参考难度，卷末列出期中题号和复查要点。配套 A4 与 iPad 解析合卷逐题分页。
  - 检查题号、题型、分值、选项、小问及重复题，核对 36 道单选答案。539 个数学表达式通过 KaTeX 检查，21 项数值复算与 23 项仓库测试通过。两版各 216 页，页序、纸型、文字边界、留白、书签和链接检查通过。未做视觉检查。

- **涉及文件**：
  - `output/工科数分302真题复习卷/` 下六份 Markdown 及 A4、iPad 两份 PDF。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`be2b40ac90abe640ab4ff2022cae951bdbdfff97 feat: assemble six engineering analysis papers from 302 past exams`。

---

## [2026-12-16 21:03] 工科数分六卷混排及页眉修正

- **需求/问题描述**：
  > 修复页眉分隔线与文字重叠，按标准试卷的题型组织六套综合卷，混排不同考点。

- **实际实现的功能与改动**：
  - 将 108 道题按题型跨卷重排，更新卷末复查题号和所有题解跳转。卷名和书签不含专题提示，页眉改用留白分隔。
  - 先用 PDF 坐标复现压线，再检查两版共 432 页。页眉与文字无压线，距下一行至少 13.2 bp。每卷覆盖 9–13 个教材小节，按原卷号核对 108 道题面与解析。539 个数学表达式、21 项数值复算、23 项仓库测试及分页和导航检查通过。未另行截图。

- **涉及文件**：
  - `output/工科数分302真题复习卷/` 下六份 Markdown 及 A4、iPad 两份 PDF。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`memory/gotchas.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`36f90e9fc5228f8a54fdb6dbda524bdfe1b1b1d2 fix: mix topics across all six exams and separate page headers`。

---

## [2026-12-17 10:55] 同济高数 261212 同步测试与考研真题试卷

- **需求/问题描述**：
  > 把高数 261212 中的 261212.md 转为试卷。

- **实际实现的功能与改动**：
  - 按原序编排 10 套同步测试和 5 章真题，共 196 题。每题附题源、难度、演算空间、下一页引导解析和双向跳转。保留原稿中的重复题和科目标记。
  - A4、iPad 各 392 页。核对题面公式、分值、小问、220 个文字选项及 6 张题图，检查页序、纸型、文字边界、书签和跳转。2,116 个表达式、43 项数值复核、23 项仓库测试通过。只查看获准的原题图，成品按 PDF 坐标验证。

- **涉及文件**：
  - 本地 `references/数学/高数/261212/` 下的 `高数261212.tex`、`A4/高数261212.pdf`、`iPad/高数261212.pdf`，按项目规则不纳入 Git。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`57eefb8f7e2f5ff247e20214a45d8623975165bb docs: record conversion of Tongji calculus 261212 exams`。

---

## [2026-12-17 11:27] 高数 261212 考研真题前置

- **需求/问题描述**：
  > 将第三至第七章的考研真题放到试卷最前面。

- **实际实现的功能与改动**：
  - 将 26 道真题及解析移到第 1–52 页，十套同步测试从第 53 页开始。两版正文和书签同步更新。
  - 两版各 392 页。按新旧页码逐页比对，正文文字一致。核对每版 211 个书签、392 个题解链接、六幅题图和页码。2,116 个公式与 23 项仓库测试通过。

- **涉及文件**：
  - 本地 `references/数学/高数/261212/` 下的 `高数261212.tex`、`A4/高数261212.pdf`、`iPad/高数261212.pdf`。
  - `memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`a20d89f0fd12c44de101431e98b2a6adb36e7101 docs: record past exams first in calculus 261212`。

---

## [2026-12-17 11:48] 线性代数 302 真题复习卷

- **需求/问题描述**：
  > 优先参考 12 月 17 日复习重点，结合 1122 期中试卷和题目出处，从 302 真题中选编线性代数试卷。

- **实际实现的功能与改动**：
  - 选取数学二 25 题、数学一 5 题，编成三份 50 分综合卷。每卷 4 道单选、4 道填空、2 道解答，逐题标明出处和难度，附引导式解析。
  - 复核题号和题面，用 SymPy 复算并检验反例。双版共 120 页通过文字、纸型、留白、书签和跳转检查，23 项仓库测试通过。

- **涉及文件**：
  - `output/线性代数302真题复习卷/` 下的 `review.sty`、三卷正文、三个 A4 入口及六份 PDF。
  - `README.md`、`memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`1d201aab3df138b1cfb7198e36e47914b27cc500 feat: add three linear algebra past exam review papers`。

---

## [2026-12-17 11:56] 同济线代 261216 考研真题与同步测试合卷

- **需求/问题描述**：
  > 将 261216 目录中的试卷整理成一份 PDF，考研真题排在其他试卷前面。

- **实际实现的功能与改动**：
  - 第 1–19 页为第三至第五章考研真题，第 20–189 页依次为第三章、期中、第四章、第五章和期末的 A、B 卷。每题一页，保留分值、题源、题图和两处复核注，添加难度星号和书签。
  - 逐页核对题序、文字、选项、纸型和留白，204 个书签目标正确。1,164 个数学表达式通过 KaTeX 检查，编译日志无缺字及溢出。23 项仓库测试通过。

- **涉及文件**：
  - `references/数学/线代/同济线代/261216/同济线代261216考研真题与同步测试.pdf` 仅保存在本地。
  - `memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`ab375bc8c0a0d3478eeadd325f5fbe245ad54e71 docs: record combined Tongji linear algebra exams for 261216`。

---

## [2026-12-17 11:59] 同济线代 261216 合卷适配 iPad 横屏

- **需求/问题描述**：
  > 使用适合 iPad 阅读的 4:3 横屏版式。

- **实际实现的功能与改动**：
  - 原路径更新单份 PDF，将正文增至 16.5 pt，按选项宽度分栏，第 106 页题图与选项左右并排。
  - 189 页均为 800 × 600 bp，最小演算留白 188.1 bp。204 个书签、1,164 个数学表达式与 23 项仓库测试通过检查，编译日志无缺字和溢出。

- **涉及文件**：
  - `references/数学/线代/同济线代/261216/同济线代261216考研真题与同步测试.pdf` 仅保存在本地。
  - `memory/gotchas.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`19acfe2de161e22efc58b5ef3da500264acb7b19 docs: record iPad layout for 261216 linear algebra exams`。

---

## [2026-12-17 14:56] 数学分析 1115 与线性代数 1122 期中卷

- **需求/问题描述**：
  > 输出两份期中卷的 4:3 横屏 PDF。

- **实际实现的功能与改动**：
  - 数分卷补充出处、难度并将选项分两栏。线代卷按原题序排版 16 题，配引导式解析。两卷各保留横屏与 A4 两种纸型。
  - 数分 61 页、线代 33 页。横屏版逐页为 800 × 600 bp。核对 46 道题、52 个选项、题解页序、书签和留白，复算线代计算题。四份编译日志均无缺字或溢出，23 项仓库测试通过。

- **涉及文件**：
  - `output/数学分析试卷/数学分析期中1115（iPad横屏版）.tex` 及 A4、iPad 成品。
  - `output/线性代数试卷/线性代数期中1122.tex`、`output/线性代数试卷/线性代数期中1122（A4）.tex` 及 A4、iPad 成品。
  - `README.md`、`memory/agents.md`、`memory/plan.md`、`memory/progress.md`、`memory/verify.md`、`docs/CHANGELOG.md`。

- **Git 提交**：`8b455f0f20fdb6243bb2c6bb4cc2044d4784cf88 feat: typeset 1115 and 1122 midterms for iPad`。

---
