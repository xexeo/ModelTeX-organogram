![modeltex-organogram logo](logo.png)

# modeltex-organogram - Organization charts (organogramas) with TikZ

Hierarchies drawn from a short description. Part of the ModelTeX family of diagram packages (modeltex-bpmn, modeltex-uml, modeltex-base, ...); it uses [modeltex-base](https://github.com/xexeo/ModelTeX-base) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: v0.2.0. Organization charts and work breakdown structures (WBS) are trees of boxes; the same engine draws both. Circular charts are not drawn here and the oval (ARIS) charts belong to modeltex-aris.

Web site: https://xexeo.github.io/ModelTeX-organogram/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Examples

Corporate organization chart with left/right staff advisory boxes, vertical list, dotted functional link, and level fills (`examples/ex-org.tex`):

```latex
\begin{organogram}[width=2.7cm,height=1.15cm,sibling gap=.5cm,level distance=3.1cm,bus at=.8,
  staff gap=.9cm,list step=1.65cm,list trunk=left,list indent=.65cm,
  edge style={draw=black!75,line width=0.6pt},
  level fills={blue!18,cyan!10,gray!8}]
  \Root[staff={Legal Counsel},staff right={Internal Audit}]{Chief Executive\\Officer}{
    \Unit{Commercial\\Director}{
      \Unit{Sales Manager}{}
      \Unit[functional]{Marketing\\Manager}{}
    }
    \Unit[list]{Operations\\Director}{
      \Unit{Plant Operations}{}
      \Unit{Supply Chain}{}
      \Unit{Quality Control}{}
    }
  }
\end{organogram}
```

![organization chart](docs/ex-org.png)

Numbered 3-level WBS with `numbered=above`, colors per level, and vertical lists (`examples/ex-wbs.tex`):

```latex
\begin{organogram}[numbered=above,width=2.8cm,height=1.25cm,sibling gap=.45cm,level distance=2.2cm,
  list step=1.75cm,list trunk=left,list indent=.65cm,
  edge style={draw=black!65,line width=0.6pt},
  level fills={orange!28,blue!14,teal!12}]
  \Root{Software Release}{
    \Unit[list]{Planning}{
      \Unit{Requirements}{}
      \Unit{Architecture}{}
    }
    \Unit[list]{Development}{
      \Unit{Core Engine}{}
      \Unit{User Interface}{}
      \Unit{Integration}{}
    }
    \Unit[list]{Delivery}{
      \Unit{System Testing}{}
      \Unit{Deployment}{}
    }
  }
\end{organogram}
```

![WBS](docs/ex-wbs.png)

Academic department / laboratory hierarchy with custom rounded box style and straight/orthogonal edges (`examples/ex-academic.tex`):

```latex
\begin{organogram}[edges=straight,width=2.9cm,height=1.2cm,sibling gap=.55cm,level distance=2.5cm,
  list step=1.65cm,list trunk=left,list indent=.65cm,
  box style={rounded corners=4pt,draw=blue!55!black,line width=0.7pt},
  edge style={draw=blue!50!black,line width=0.6pt},
  level fills={blue!16,cyan!10,gray!8}]
  \Root{Computer Science\\Department}{
    \Unit{Teaching\\Division}{
      \Unit{Undergraduate\\Program}{}
      \Unit{Graduate\\Program}{}
    }
    \Unit[list]{Research\\Laboratories}{
      \Unit{AI \& Data Lab}{}
      \Unit{Systems Lab}{}
      \Unit{Security Group}{}
    }
  }
\end{organogram}
```

![Academic hierarchy](docs/ex-academic.png)

## Languages

* **Easy language:** `organogram`, `\Root`, `\Unit` with the keys `name`, `staff`, `staff right`, `list`, `functional`, `number`, `color`; environment keys `width`, `height`, `level distance`, `sibling gap`, `numbered[=above|inline]`, `number root`, `level fills`, `level texts`, `box style`, `edge style`, `edges=fork|straight`, `bus at`, `list step`, `list indent`, `list trunk=left|center`, `list trunk offset`, `staff gap`.
* **TikZ language:** the node styles `org box`, `org staff` and `org edge` (extensions of `modeltex node`); every unit has a TikZ node named by `name=` (or `org-<n>`), so other TikZ code can use it, with anchors such as `id.west`.

## Source

Everything comes from `modeltex-organogram.dtx` (literate program). `modeltex-organogram.ins` is written by hand; `latex modeltex-organogram.ins` generates `modeltex-organogram.sty`, and `lualatex modeltex-organogram.dtx` typesets the manual (copied to `docs/manual.pdf`).

## Roadmap to 1.0

Version plan for this package (each step is a tagged release; the version number grows by 0.0.1 for fixes between steps):

- **0.2**: manual, standalone examples, and documentation release
- **0.3**: horizontal trees (`dir=right`), per-box widths, dotted-line and matrix relations
- **0.4**: vacancy styles, icons and photos in boxes
- **0.5**: page-breaking of very large charts
- **0.7**: test matrix: pdfLaTeX, LuaLaTeX, MiKTeX
- **0.9**: API freeze
- **1.0**: stable release

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; v0.2.0 examples and bilingual web page updated with AI assistance; human review pending.

License: LPPL 1.3c.
