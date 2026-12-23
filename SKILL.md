---
name: read-paper
description: "Read and deeply analyze an academic paper or technical document in PDF or DOCX format. Invoke it with the path of the file; it works with any harness that supports Agent Skills (in Pi: /skill:read-paper <path>). Produces a structured Chinese Markdown report plus an engineering summary covering bottlenecks, architecture or training methods, and implications for chip architecture and RTL; renames the source by title and saves the report beside it."
---

# Read Paper

学术论文与技术文档 PDF/DOCX 阅读分析工具。所有输出使用中文，采用结构化 Markdown。

## 附加总结：工程化三问

在深度分析、实验、局限性和个人点评之后，为论文追加一个“工程化三问”总结。三问内容固定为：

1. **它解决了什么瓶颈？** 说明应用场景、核心瓶颈、现有方法为什么不足，以及论文用什么证据证明问题得到缓解。
2. **用了什么结构或训练方法？** 说明模型/系统结构、关键模块、数据流，以及训练目标、损失函数、数据策略或优化方法。
3. **对芯片架构和 RTL 有什么启发？** 分别讨论可落到芯片架构和 RTL 实现的启发；无法从论文确定的内容标记为 `TBD` 或“推测”。

三问总结是对原有分析的补充，不替代原有章节。实验数字、消融结果和局限性仍按原模板输出，也可以在三问总结中作为证据或限定条件再次引用。

## 调用

把 PDF 或 DOCX 的路径交给这个 skill。触发方式随 harness 而异，Pi 里的写法是 `/skill:read-paper <pdf或docx路径>`。

读取 [references/deep-analysis.md](references/deep-analysis.md) 获取输出模板、阅读流程和文件命名规则。

## 文档读取策略

### 格式处理

- **PDF**：使用可用的 PDF 阅读工具提取文本并查看图表；扫描件先做 OCR。记录页码以便核对引用。
- **DOCX**：优先使用结构化 DOCX 读取工具；否则按 OOXML 结构提取正文、标题、表格、脚注与媒体。长文按标题或章节分块，图片和图表单独检查，不能只读取纯文本。
- 若文件损坏、加密或关键内容无法提取，明确说明缺失范围，不猜测内容。

### 分批读取

PDF 每批最多读取 20 页；DOCX 按标题或章节分批读取。

- **短文档（PDF ≤15页或篇幅相当的 DOCX）**：一次读完全部内容
- **长文档**：先扫描目录与章节结构，再分批覆盖全文
  - 第一批：第 1-10 页（标题、摘要、引言、方法前半）
  - 第二批：第 11-20 页（方法后半、实验）
  - 后续批次继续覆盖剩余章节、局限性与结论
  - DOCX 使用语义章节代替固定页码分批

### 信息提取要点

- **数学公式**：报告里出现的每个公式都写成 LaTeX，行内 `$...$`，独立成行 `$$...$$`（写法见下文“公式”）。PDF 提取出的公式可能不完整：能从上下文确定的符号和结构照实写成 LaTeX；不能确定的用文字解释含义，并注明“原文公式未能完整提取”。不要用 `S^(j)`、`x_S` 这样的纯文本写法代替公式，也不要补造原文没有的符号。
- **图表**：使用可查看页面或媒体的工具检查图表，关注标题、坐标、图例和内容
- **表格数据**：重点提取实验结果表格中的数字，保留关键对比数据
- **双栏排版**：注意文本提取顺序，如果内容跳跃，结合上下文重新整理
- **非实验型文档**：没有数据集、基线或消融实验时标记为“不适用”，改为提取论据、案例、量化估算和反方观点，不虚构实验结果

## 输出规范

- 全部使用中文输出
- 使用结构化 Markdown 格式
- 必须在完整分析、局限性和个人点评之后追加三个问题，顺序固定为“瓶颈 → 结构或训练方法 → 芯片架构/RTL 启发”
- 三问总结应引用原分析中的实验数字、消融结果和作者局限，并说明它们是论文证据还是分析推断
- 第三个问题必须明确区分芯片架构和 RTL 两个层次；论文没有直接覆盖的层次应标注推断边界
- 按模板将完整报告写入原文所在目录，并在对话中返回重命名后的原文路径和报告路径
- 保持客观，避免把未经论文支持的硬件结论写成事实

## 写作规范

### 术语

专有名词、技术术语、模型与方法名、机构与产品名**默认保留英文原文，不要自行翻译**。
仅当该术语在中文技术文献中已有**明确、直观、通用**的对应说法时才使用中文；
拿不准时保留英文，不要临时造译名。

- 保留英文：`Transformer`、`Harness`、`KV Cache`、`ReAct`、`Rubric`、
  `Roofline`、`Sidecar`、`Skill`、`MoE`、`SFT`、`RL`、`DPO`、`GRPO`、
  `Pass@k`、`PIM`、`PNM`、`HBF`、`NVIDIA`、`Claude Code`
- 使用中文：attention → 注意力，fine-tuning → 微调，embedding → 嵌入，
  quantization → 量化，inference → 推理，latency → 延迟，bandwidth → 带宽，
  throughput → 吞吐量，pipeline → 流水线，sparsity → 稀疏性

缩写首次出现时给出英文全称，其后使用缩写，例如
`High Bandwidth Flash（HBF）`、`Processing-Near-Memory（PNM）`。
全称本身是专有名词时同样保留英文，不做中文转写。

文档标题、会议与期刊名、出版社、产品名一律保留原文，不译。

### 文风

**简明易懂的学术风格。** 目标是让读者快速抓住结论与依据，而不是展示文采。

- **结论先行**：先给判断，再给依据与限定条件。
- **句子短、主语明确**：一句能说清的不写三句，避免多层嵌套。
- **用具体证据代替形容**：写"在 X 基准上从 62% 升到 78%（论文 Table 3）"，
  不写"效果显著提升"。
- **控制术语密度**：连续堆叠专有名词时拆成短句。
- 不使用"值得注意的是""不难看出""众所周知""综上所述"等填充语。
- 不使用口语与夸张表达（"说白了""搞一下""颠覆性""革命性"）；
  引用原文中出现这类表述时可以保留，但需标明是引用。

反例：

> 值得注意的是，该方法展现出了显著的性能提升，这为后续研究提供了重要启示。

正例：

> 该方法在长上下文场景下提升明显：在 X 基准上从 62% 升到 78%（论文 Table 3）。

### 公式

公式一律用 LaTeX 写，不用纯文本近似。行内公式写 `$...$`，独立成行的公式写 `$$...$$`，多行的定义或推导写在一个 `$$ ... $$` 里，用 `\begin{aligned} ... \end{aligned}` 对齐。

- **上下标**写成 `^` 和 `_`：单字符可以不加花括号（`$x_S$`、`$x^2$`），多于一个字符要加（`$x_{start}$`、`$x^{(j)}$`）。不写成 `x_S^(j)` 这样的纯文本。
- **数学符号**写成 LaTeX 命令，不直接贴 Unicode 字符：

| 原文符号 | LaTeX 写法 |
|---|---|
| ⊑、⊆、∈、∉ | `\sqsubseteq`、`\subseteq`、`\in`、`\notin` |
| ⇒、⇔、→、↔ | `\Rightarrow`、`\Leftrightarrow`、`\to`、`\leftrightarrow` |
| ∧、∨、¬ | `\wedge`、`\vee`、`\neg` |
| ∃、∀ | `\exists`、`\forall` |
| ≠、≤、≥ | `\neq`、`\le`、`\ge` |
| ρ、Σ、∏、∅、∞ | `\rho`、`\sum`、`\prod`、`\emptyset`、`\infty` |
| r′ | `r'` |
| Exec、Init 这类函数名 | `\operatorname{Exec}`、`\operatorname{Init}` |
| acc 这类多字母变量 | `\mathrm{acc}` |

- **正文里单独提到的变量**也写成公式：`$N$`、`$S$`、第 `$k$` 轮。类型名和关键字（Nat、BitVec、Lean）在正文里按普通文字写，放进公式时写 `\text{Nat}`。
- **标题和粗体标签里表示流程的箭头**（如“Verilog → LeanRTL”）保留原样；公式里的箭头才写 `\to`。
- **表格单元格里的公式**同样写 `$...$`，但公式里不要出现竖线 `|`，它会和表格的分隔符混淆；绝对值写 `\lvert x \rvert`。
- **列表项里的独立公式**：`$$` 这几行要和列表项的内容对齐（条目内容从第几列开始，`$$` 就从第几列开始），公式前后各空一行。公式后面还属于这个条目的文字保持同样的缩进，否则列表会在那里断开。
- **只转写论文里确实出现的公式**。论文没有给出的式子不要自己推导出来放进报告。

反例：

> LeanSpec（specification 模型）：S^(j) = (I, O, x_S^(j), T_S^(j))。

正例：

> LeanSpec（specification 模型）：$S^{(j)} = (I, O, x_S^{(j)}, T_S^{(j)})$。

多行的定义：

````markdown
$$
\begin{aligned}
\text{INIT：} &\ \operatorname{Init}(s, r) \Rightarrow \rho(s, r) \\
\text{STEP：} &\ \rho(s, r) \wedge T_R^{+}(r, r') \Rightarrow \exists s':\ T_S(s, s') \wedge \rho(s', r')
\end{aligned}
$$
````

**写完报告后自查公式**：在报告里搜索 `^(`、`^{`、`_{`，以及“单个字母加下划线”（如 `x_S`、`N_k`）。每一处都必须在 `$...$` 或代码里；不在的就改成公式。报告要用 md2html 转成 HTML 时，构建后运行 md2html 的 `scripts/check.py`：如果还有写成纯文本的公式，它会把它们列出来。
