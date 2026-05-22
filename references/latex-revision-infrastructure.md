# LaTeX 返修基础设施

仅当论文或回复文件缺少页码行号引用、修订标记所需的一次性 LaTeX 设置时，才读取并使用本文件。只添加缺失部分；不要重复添加宏包、命令定义或 `\linenumbers`。

## 论文主文件

下面示例假设论文主文件是 `a.tex`。配置回复文件时，把 `a` 替换为实际论文主文件的 basename。

如果论文导言区尚未配置行号和修订标记，添加：

```tex
\usepackage[pagewise]{lineno}
\usepackage[draft,markup=underlined]{changes}
% 生成最终干净版本时，切换为：
% \usepackage[final]{changes}
```

如果项目已经加载 `lineno` 但没有使用 `pagewise`，优先保留项目既有约定；只有当回复格式需要按页行号引用时，才考虑调整。

如果尚未启用行号，在 `\begin{document}` 之后只添加一次：

```tex
\begin{document}
\linenumbers
```

在修订位置添加稳定、可读的标签：

```tex
This sentence is revised.\linelabel{r1-grammar-abstract}
```

标签优先体现审稿人、意见和主题，例如 `r1-method-clarification` 或 `r2-typo-table1`。

## 回复文件

如果回复文件导言区尚未配置跨文件引用，添加：

```tex
\usepackage{hyperref}
\usepackage{xr-hyper}
\usepackage{lineno}
\externaldocument[MS-]{a}
\newcommand{\msline}[1]{Page~\pageref{MS-#1}, Line~\ref{MS-#1}}
```

在 `\externaldocument[MS-]{...}` 中使用实际论文主文件 basename。必须先编译论文主文件，生成 `.aux` 文件后，回复文件才能正确引用页码和行号。

如果 `hyperref` 已经加载，不要重复添加。`xr-hyper` 应放在 `hyperref` 之后。

回复中按如下方式引用：

```tex
The typo has been corrected at \msline{r1-grammar-abstract}.
```

## 直接修改标记

加载 `changes` 后，使用这些命令标记论文修改：

```tex
\added{new text}
\deleted{old text}
\replaced{new text}{old text}
\highlight{important text}
\comment{Need to check this.}
```

使用最小且准确的修订标记范围。除非项目有不同约定，否则把 `\linelabel{...}` 放在修改句之后。
