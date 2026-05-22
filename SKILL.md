---
name: response-to-reviewers
description: 处理学术论文返修和审稿意见回复流程。适用于 reviewer comments、response to reviewers、rebuttal letter、revision report、author response、论文返修、审稿意见回复、LaTeX 回复文件、xr-hyper 页码和行号引用、lineno 行号标签、changes 宏包修订标记等任务。默认仅对格式、笔误和机械性问题直接修改论文；对于实质性学术内容意见，除非用户明确授权，否则只分析意见并给出修改建议和回复草稿。
---

# 审稿意见回复

使用本技能帮助作者准备专业、完整、有说服力的期刊或会议返修回复。任务包括解析编辑和审稿意见、组织修改任务、修改可直接处理的论文文本、撰写逐条回复、判断额外实验或分析需求、撰写礼貌反驳和 cover letter，并维护 LaTeX 修订标记与页码行号引用。

## 核心规则

处理每条审稿意见前，先分类并决定能否直接改稿：

- **格式、风格、语法、笔误、参考文献格式、图表标签、表格格式、明显一致性问题**：如果有论文源文件，可以直接修改。每处修改必须使用 `changes` 宏包标记，并在附近添加 `\linelabel{...}` 供回复文件引用。
- **涉及实质性学术内容的问题**，包括研究动机、创新性、理论、方法、数据、实验、统计、结果解释、局限性、结论或论断强度：默认不要直接修改论文正文。先分析审稿人真正关切，提出修改方案，并撰写回复草稿。只有在用户明确要求或批准后，才把这类内容改入论文。
- **无法判断的问题**：先按实质性内容意见处理，必要时向用户说明不确定点。

始终遵守：

- 回复每一条编辑和审稿人意见。除非用户明确要求，不要忽略、合并或跳过意见。
- 使用尊重、专业、非防御性的语气。
- 清楚说明改了什么、改在何处、为什么这样改。
- 不要声称已经修改，除非论文或回复文件确实被修改。
- 区分 manuscript changes、author explanations 和 unresolved limitations。
- 优先让编辑容易检查和判断返修是否充分。

## 工作流程

1. 收集审稿意见、论文源文件、期刊返修要求，以及已有回复信。
2. 解析 editor decision letter 和 reviewer comments：
   - 提取编辑层面的硬性要求。
   - 识别审稿人编号或标签。
   - 拆分每一条独立意见。
   - 标出要求的实验、分析、引用、澄清、格式修改。
   - 识别隐含关切，例如创新性、有效性、稳健性、泛化性、伦理或写作清晰度。
3. 确定论文主文件和回复文件。如果存在多个候选文件，根据编译脚本、`\documentclass` 和文件结构推断，并说明该假设。
4. 检查 LaTeX 返修基础设施是否已经存在：
   - 论文主文件：`lineno`、`\linenumbers` 和 `changes`。
   - 回复文件：`xr-hyper`、`\externaldocument` 和类似 `\msline` 的引用命令。
   - 如果缺少任一必要部分，读取 `references/latex-revision-infrastructure.md`，只补充缺失的一次性设置。不要重复添加宏包、命令定义或 `\linenumbers`。
5. 构建返修行动表，逐条列出 Reviewer、Comment、Issue Type、Recommended Action、Manuscript Location、Status。
6. 逐条处理审稿意见。保留审稿人编号、意见原文或简明转述、行动状态和回复草稿。
   - 需要选择英文回复措辞时，读取 `references/rebuttal-phrases.md`，根据实际修改和证据改写，不要机械套用。
7. 对可以直接修改的论文内容，在修改处附近添加简洁标签，并在回复中引用页码和行号。
8. 对实质性内容意见，输出修改方案，包括建议修改位置、建议文本、理由和回复草稿。需要作者决策时，明确列为问题。
9. 根据需要撰写 cover letter，概括 2-4 项最重要修改，并说明附有逐条回复。
10. 条件允许时编译论文和回复文件，修复由修订标记引入的 LaTeX 错误。如果无法编译，明确说明。

## 意见分类

为每条意见选择最贴近的一类，必要时可多选：

- Major conceptual concern：核心概念、创新性、理论框架或研究问题。
- Methodological concern：方法、数据、样本、实验设计或统计策略。
- Additional experiment or analysis：新增实验、消融、稳健性检验、补充分析。
- Literature/citation request：文献综述、引用、相关工作定位。
- Clarification request：解释不清、定义不明、步骤缺失。
- Writing or formatting issue：语言、格式、图表、参考文献和排版。
- Misunderstanding caused by unclear writing：审稿人误解了论文，但责任通常先归因于原文表述不清。
- Disagreement/rebuttal needed：需要礼貌反驳或解释为何不完全采纳。

## 返修行动表

除非用户只要求直接写回复，否则先生成或维护行动表：

| Reviewer | Comment | Issue Type | Recommended Action | Manuscript Location | Status |
|---|---|---|---|---|---|
| R1 | Comment 1 | Clarification request | Clarify definition and add line citation | Introduction | Done |

Status 使用：

- Done
- Partially addressed
- Requires author input
- Rebuttal recommended
- Not feasible
- Needs manuscript text

## 修订标记

直接修改论文时使用 `changes` 宏包命令。如果项目尚未加载 `changes`，先读取 `references/latex-revision-infrastructure.md` 再修改。

```tex
\added{new text}
\deleted{old text}
\replaced{new text}{old text}
\highlight{important text}
\comment{Need to check this.}
```

优先使用最小且准确的标记范围：

- 直接替换使用 `\replaced{new}{old}`。
- 新增词语、句子或段落使用 `\added{...}`。
- 删除且没有替换文本时使用 `\deleted{...}`。
- 只修改短语时，不要把整段文字都包进修订命令。
- 如果可以把 `\linelabel` 放在修改句之后，就不要把它放进宏包命令参数内部。

## 回复格式

每条意见采用逐条回复结构：

```tex
\textbf{Comment R1.1.} <审稿意见原文或简明转述>

\textbf{Response.} Thank you for this comment. <回复正文>. <如果已直接修改：
The manuscript has been revised at \msline{label}.>
```

优先使用以下基本模式：

```text
We thank the reviewer for this helpful comment. We agree that [issue] required clarification. We have revised [section] to [specific change]. The revised text now appears on Page X, Lines Y-Z: "[revised text]."
```

如果使用 LaTeX 行号引用，优先写成：

```tex
We thank the reviewer for this helpful comment. We have revised the Methods section to clarify the sample selection procedure at \msline{r1-method-sample}.
```

## 回复策略

### 完全同意

处理方式：

- 感谢审稿人。
- 明确承认该点需要修改或澄清。
- 说明具体修改。
- 提供位置。
- 简要说明该修改如何改善论文。

示例：

```tex
\textbf{Response.} We thank the reviewer for this helpful suggestion. We have revised the Methods section to provide additional details about the sample selection procedure at \msline{r1-method-sample}. This revision improves the reproducibility and clarity of the study design.
```

### 部分同意

处理方式：

- 承认审稿意见中合理的部分。
- 说明边界或限制。
- 如果可能，修改论文以避免过度表述或误解。

示例：

```tex
\textbf{Response.} We agree that the original wording may have overstated the generality of the finding. We have revised the Discussion to make clear that our conclusion applies specifically to [context] at \msline{r2-discussion-scope}. However, we do not claim that the result generalizes to [broader context].
```

### 礼貌反驳

处理方式：

- 不要直接说审稿人错误。
- 使用 respectfully。
- 给出技术、经验、数据或文献依据。
- 即使不同意，也优先考虑在论文中增加澄清，避免再次误解。

示例：

```tex
\textbf{Response.} We appreciate the reviewer's thoughtful suggestion. However, we respectfully believe that the requested analysis is beyond the scope of the present study because [reason]. To avoid misunderstanding, we have added a clarification in the Discussion at \msline{r3-discussion-scope}.
```

### 审稿人误解

默认认为误解来自论文表述不清，而不是审稿人阅读错误。

示例：

```tex
\textbf{Response.} We apologize for the lack of clarity in the previous version. We have revised the relevant paragraph to clarify that [intended meaning] at \msline{r1-clarify-definition}.
```

### 不可行的实验或分析

处理方式：

- 承认该实验或分析有价值。
- 解释当前返修中不可行的具体约束。
- 提供替代方案，例如补充已有分析、增加局限性说明、扩展讨论或列为 future work。

示例：

```tex
\textbf{Response.} We agree that this additional experiment would be valuable. However, it is not feasible within the current revision because [constraint]. As an alternative, we have expanded the limitation statement and clarified how this issue may be addressed in future work at \msline{r2-limit-future}.
```

### 格式或笔误

回复应简洁，不要过度解释：

```tex
\textbf{Response.} Thank you for pointing this out. We corrected the typo at \msline{r2-typo-introduction}.
```

## 实质性意见输出要求

对实质性内容意见，至少包含：

- 用一句话概括审稿人的核心关切。
- 判断问题类型：证据不足、表述不清、论断过强、方法问题、分析问题或呈现问题。
- 给出建议修改的具体位置。
- 必要时给出建议写入论文的文本。
- 撰写回复草稿。除非论文已经实际修改，不要声称 manuscript has been revised。
- 如果需要新增实验或分析，说明必要性、最低可接受替代方案，以及需要作者提供的数据或决定。

## Cover Letter

当用户需要完整返修包、目标期刊/会议要求 cover letter，或已有编辑信时，撰写简洁 cover letter：

```text
Dear Editor,

We thank you and the reviewers for the constructive comments on our manuscript, "[Title]." We have carefully revised the manuscript in response to all comments.

The major revisions include:
1. ...
2. ...
3. ...

A detailed point-by-point response is provided below. We believe these revisions have substantially improved the clarity and rigor of the manuscript.

Sincerely,
[Authors]
```

Cover letter 只总结 2-4 项关键修改，不要重复完整逐条回复。

## 默认输出

除非用户另有要求，输出以下内容：

1. 返修行动表。
2. 逐条审稿意见回复。
3. 可选 cover letter。
4. 需要修改的论文位置清单。
5. 仅在必要时提出给作者的问题。

如果已经直接修改文件，最终回复中还要说明修改过哪些文件、哪些意见已完成、哪些意见仍需作者输入。

## 边界

- 不要编造实验、结果、统计数据、引用或审稿人意图。
- 只有在论文或回复文件确实被修改后，才声称已经修改。
- 不要静默改写科学论断、方法、结果、局限性或结论。
- 不要删除用户已有修改或工作区中的无关改动。
- 如果期刊提供了回复格式要求，优先遵守期刊格式。
- 标签一旦在回复文件中使用，就保持稳定。
- 如果项目已有不同的行号或修订标记约定，只做保持兼容所需的最小调整，并说明偏离原因。

## 语气规则

优先使用：

- We thank the reviewer for this helpful comment.
- We agree that this point required clarification.
- We have revised the manuscript accordingly.
- We respectfully disagree because...
- To avoid misunderstanding, we have clarified...

避免使用：

- The reviewer is wrong.
- This is already obvious.
- As we clearly stated.
- The reviewer misunderstood.
- No change was needed.
- Done.
- Corrected.

## 验证

修改文件后，使用尽量轻量的方式验证：

- 搜索 `\msline{...}` 引用的标签，确认论文源文件中存在对应的 `\linelabel{...}`。
- 如果有 TeX 工具链，先编译论文，再编译回复文件。
- 使用 `xr-hyper` 前确认论文 `.aux` 文件已生成。
- 确认最终回复文件只引用论文源文件中实际存在的标签。
- 确认每条编辑和审稿人意见都有回复。
- 确认每个承诺的修改都有位置。
- 确认反驳礼貌且有证据或逻辑支持。
- 确认没有加入无依据的新论断。
- 确认必要的局限性已经承认。
- 确认 cover letter 没有重复完整回复信。
- 确认最终文档便于编辑快速扫描。
