# USTC Beamer

适用于课程汇报、组会和学术报告。模板采用 16:9 比例，保留科大封面图案、校徽与双语校名；正文白底、右上角有校徽，无页码。

## 文件导航

| 类别 | 文件 | 用途 |
|---|---|---|
| 模板源码 | `pre.tex` | 日常编辑和编译的主文档 |
| 模板源码 | `ustc.sty` | USTC 主题，控制封面、目录、正文和 Q&A 的排版 |
| 模板素材 | `src/USTC/` | 背景 PNG，以及作为矢量图片使用的校徽和双语校名 PDF |
| 编译输出 | `build/en/pre.pdf` | 下方命令生成的演示文稿 |
| 对照示例 | [`examples/ustc-demo.tex`](examples/ustc-demo.tex) | 用 USTC 主题重现 SINTEF 示例，方便逐页比较 |
| 上游对照 | [`examples/`](examples/) 下的 `beamersintef.tex`、`beamerthemesintef.sty`、`sintefcolor.sty`、`images/` | SINTEF 示例及配套主题、配色和图片 |
| 旧版参考 | `collegebeamer.sty` | 上游多校主题；当前主文档不加载它 |

## 开始使用

`pre.tex` 本身就是完整教学演示。先编译看效果，再按页标题搜索源码，复制需要的页面。示例展示三种封面、自动目录与小节过渡、逐项显示、公式、三线表、插图、分栏、代码、主题配色与文字命令、色块、分隔页、声明页、Q&A 和校训页。插图示例使用 `gallery/img.jpg`。

编辑 [`pre.tex`](pre.tex)，替换标题、作者和正文。英文使用 `[en,compact]`，中文改为 `[zh,compact]`。复制 `frame` 环境添加正文页，`\begin{frame}[t]` 让内容顶部对齐。每个 `\section` 自动生成一页 **Outline**，标题下方不会附加当前节名。删除 `\QApage` 可以省略结束页。

在仓库根目录编译，确保 `src/USTC/` 下的图片可被找到：

```sh
latexmk -norc -xelatex -outdir=build/en pre.tex
```

需要包含 Beamer 和 Libertinus 字体的 TeX 发行版。中文模式还需要 `xeCJK`，主题会依次尝试 Songti SC、SimSun 和 Noto Serif CJK SC。使用 Overleaf 时，请将编译器设为 **XeLaTeX**，并将所选 `.tex` 文件设为主文档。

## 主题设置

[`ustc.sty`](ustc.sty) 是独立主题，不需要加载 `collegebeamer.sty`。入口默认启用 `compact`，沿用 RL 演示稿的紧凑字号；去掉该选项可恢复常规字号，目录标题也会恢复为中文「目录」或英文「Table of Contents」。

```latex
\usepackage[zh,compact]{ustc} % 英文改用 en
```

## 来源与许可

版式基于 Federico Zenith 的 [SINTEF Presentation](https://www.overleaf.com/latex/templates/sintef-presentation/jhbhdffczpnx)，学校主题源自 [College Beamer](https://github.com/liu-qilong/college-beamer)。

从仓库根目录编译对照示例：

```sh
latexmk -norc -xelatex -outdir=build/sampler examples/ustc-demo.tex
latexmk -norc -cd -pdf -outdir=../build/sintef examples/beamersintef.tex
```

项目许可见 [CC BY 4.0](LICENSE.md)。
