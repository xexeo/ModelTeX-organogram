![organogram-magic logo](logo.png)

# organogram-magic - Organization charts (organogramas) with TikZ

Hierarchies drawn from a short description. Part of the *-magic* family of diagram packages (bpmnx, uml-magic, base-magic, ...); it uses [base-magic](https://github.com/xexeo/base-magic) for what every package does the same way: nodes, links, routing (straight, curved, orthogonal) and the label keys `label pos`, `label at`, `label align`, `label rotate`.

Status: v0.1.0. Organization charts and work breakdown structures (WBS) are trees of boxes; the same engine draws both. Circular charts are not drawn here and the oval (ARIS) charts belong to aris-magic.

Web site: https://xexeo.github.io/organogram-magic/

Every diagram has two languages: an **easy language** (short commands) and a **TikZ language** (styles and macros on which the easy one is built).

## Examples

Organization chart with an advisory staff box and a functional (dotted) link (`ex-org.tex`):

```latex
\begin{organogram}[width=2.5cm,sibling gap=.3cm,level distance=3cm,bus at=.8]
  \Root[staff={Assessoria Jurídica}]{Presidente}{
    \Unit{Diretor Comercial}{\Unit{Gerente de Vendas}{}\Unit[functional]{Gerente de Marketing}{}}
    \Unit{Diretor de Produção}{\Unit{Gerente de Fábrica}{}\Unit{Gerente de Logística}{}}}
\end{organogram}
```

![organization chart](docs/ex-org.png)

Numbered WBS with colours per level and vertical lists (`ex-wbs.tex`):

```latex
\begin{organogram}[numbered=inline,width=2.4cm,list trunk=left,list indent=.8cm,
  edge style={gray},level fills={orange!35,blue!15,green!15}]
  \Root{Aplicativo}{
    \Unit[list]{Projeto}{\Unit{Requisitos}{}\Unit{Arquitetura}{}}
    \Unit[list]{Construção}{\Unit{Cadastros}{}\Unit{Consultas}{}\Unit{Testes}{}}
    \Unit[list]{Entrega}{\Unit{Treinamento}{}\Unit{Implantação}{}}}
\end{organogram}
```

![WBS](docs/ex-wbs.png)

## Languages

* **Easy language:** `organogram`, `\Root`, `\Unit` with the keys `name`, `staff`, `staff right`, `list`, `functional`, `color`; environment keys `width`, `height`, `level distance`, `sibling gap`, `numbered[=above|inline]`, `number root`, `level fills`, `level texts`, `box style`, `edge style`, `edges=fork|straight`, `bus at`, `list step`, `list indent`, `list trunk=left|center`.
* **TikZ language:** the node styles `org box`, `org staff` and `org edge` (extensions of `bmagic node`); every unit has a TikZ node named by `name=` (or `org-<n>`), so other TikZ code can use it, with anchors such as `id.west`.

## Source

Everything comes from `organogram-magic.dtx` (literate program). `organogram-magic.ins` is written by hand; `latex organogram-magic.ins` generates `organogram-magic.sty`, and `lualatex organogram-magic.dtx` typesets the manual.

## Declaration of AI use

This package was written by Claude Sonnet 5.5 (claude-sonnet-5-5) through Claude Code, 2026-12-19; human review pending.

License: LPPL 1.3c.
