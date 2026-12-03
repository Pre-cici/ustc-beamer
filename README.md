# USTC Beamer

中国科学技术大学 LaTeX Beamer 模板。16:9 画布，封面、目录和 Q&A 使用科大蓝色背景、校徽与双语校名；正文白底、右上角校徽、无页码。支持中英文，`pre.tex` 是一份 41 页的完整示例，涵盖模板的全部页面与写法。


## 页面预览

![模板封面](assets/ustc-beamer-template-preview.png)

![三线表、自动目录、分隔页和 Q&A](assets/ustc-beamer-pages-preview.png)

[下载模板 PDF（41 页）](assets/ustc-beamer-template.pdf)

## 特性

- **完整示例**：`pre.tex` 演示所有页面，按 PDF 页标题搜索源码即可复制。
- **三种封面**：默认科大封面、右侧插图、整页背景图。
- **自动导航**：`\section` 生成目录页并高亮当前节，`\subsection` 生成编号分隔页。
- **常用版式**：列表、公式、三线表、插图、分栏、代码、色块、声明页、分隔页、Q&A、校训页。
- **中英文**：`zh` 模式自动选择 Songti SC、SimSun 或 Noto Serif CJK SC。
- **紧凑排版**：`compact` 选项适合信息量较大的课程汇报和组会。

## 快速开始

Overleaf：新建项目，上传 `pre.tex`、`ustc.sty`、`src/USTC/` 和 `gallery/img.jpg`，把编译器设为 **XeLaTeX** 后编译。

本地：需要安装 TeX Live（含 Beamer、Libertinus、xeCJK）。

```sh
git clone https://github.com/Pre-cici/ustc-beamer.git
cd ustc-beamer
latexmk -norc -xelatex -outdir=build pre.tex
```

输出 `build/pre.pdf`。请在仓库根目录编译，主题按相对路径读取 `src/USTC/` 中的素材。

## 使用

### 主题选项

```latex
\usepackage[zh,compact]{ustc}
```

| 选项 | 说明 |
|---|---|
| `en` | 英文标题与提示文字 |
| `zh` | 中文，需使用 XeLaTeX |
| `compact` | 正文和一级列表 `\small`，嵌套列表 `\footnotesize`，目录标题为 *Outline* |

不加 `compact` 时使用常规字号，目录标题为「目录」或 “Table of Contents”。

### 页面命令

| 命令 | 作用 |
|---|---|
| `\maketitle` | 生成封面 |
| `\section{...}` | 开始一节，并自动生成目录页 |
| `\subsection{...}` | 自动生成编号分隔页 |
| `\titleimage{...}` / `\titleimage*{...}` | 封面右侧插图 / 整页背景 |
| `\divider[图片]{左色}{右色}{标题}` | 自定义渐变分隔页 |
| `\themecolor` | 切换正文配色，可选 `white`、`blue`、`colorbg` |
| `\centerstate{...}` | 居中声明页 |
| `\QApage` | Q&A 页 |
| `\setmotto{...}` + `\backmatter` | 校训页 |
| `\ustclabel{...}`、`\ustccaption{...}` | 标签与说明文字 |
| `\hrefcol{url}{文字}`、`\bhref{url}{文字}` | 彩色链接 |

### 添加一页

```latex
\section{方法}

\begin{frame}[t]{标题}
  \begin{itemize}
    \item 第一条要点
    \item 第二条要点
  \end{itemize}
\end{frame}
```

含 `\verb` 或 `lstlisting` 的页面需写成 `\begin{frame}[fragile]`。

## 文件结构

```
pre.tex          # 41 页完整示例，从这里开始编辑
ustc.sty         # 主题：封面、目录、正文、Q&A
src/USTC/        # 背景、校徽、双语校名
gallery/img.jpg  # 封面右侧插图示例，可替换为自己的图片
assets/          # 模板 PDF 与预览图
```

## 自定义

- 颜色：`ustcblue`、`ustcdeep`、`ustclight` 等在 `ustc.sty` 中定义。
- 校徽与校名：替换 `src/USTC/` 中的同名文件，保持文件名和路径不变。
- 字号与间距：调整 `ustc.sty` 中的 `compact` 设置。
- 新增页面：复制 `pre.tex` 中的 `frame`，按需修改。

## 参考

模板版式和实现参考了以下两个仓库：

- [SINTEF Presentation](https://www.overleaf.com/latex/templates/sintef-presentation/jhbhdffczpnx)：正文版式与配色。
- [College Beamer](https://github.com/liu-qilong/college-beamer)：学校主题的结构。

## 许可

[CC BY 4.0](LICENSE.md)
