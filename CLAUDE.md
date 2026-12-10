# CLAUDE.md — IdentificacaoSistemas

## Contexto
Repositório público (`raphateixeira/IdentificacaoSistemas`, site <https://raphateixeira.github.io/IdentificacaoSistemas/>) com as notas de estudo (fundamentos teóricos,
não pesquisa aplicada) de **Identificação de Sistemas**. Criado em 2026-12-09 a partir de `Notas/fundamentos/identificacao-sistemas/`
com o histórico de commits (git filter-repo).
Repositórios irmãos de Fundamentos: `IdentificacaoSistemas`, `ControleDigital`, `ControleMPC`, `RespostaFrequencia`, `ConversoresEnergia`. As notas de leitura dos livros
(fontes destes temas) continuam no repositório `Notas` (`leituras/<autor>-<assunto>/`); links para elas são absolutos
(`https://raphateixeira.github.io/Notas/leituras/...`).

## Organização
- `index.qmd` (raiz): página do tema (bloco `.rtx-hero`, sem `title` no YAML, só `pagetitle`).
- `Notas/`: os decks (revealjs). Caminhos relativos à raiz: `../TemaRTx.scss`, `../imgs/`,
  `../_encerramento.qmd`, `../_mathjax.html`.
- `_extensions/quarto-tikz`: filtro TikZ usado por alguns decks.
- `_freeze/` versionado (o CI usa os resultados congelados); `_environment.local` (não versionado) fixa o
  Python do reticulate.
- `TemaRTx.scss` não é versionado: o canônico fica em `raphateixeira/.github` (`atualizar-tema.sh`).
- PDFs de livros/artigos de terceiros **nunca** entram (`.gitignore`).

## Convenções dos decks
Cabeçalho revealjs com `theme: [simple, ../TemaRTx.scss]`, `include-in-header: ../_mathjax.html`, logo da capa
`../imgs/ufpa-colorido.png`, `lang: pt-BR`; terminar com `{{< include ../_encerramento.qmd >}}`.
Ao criar uma nota: arquivo em `Notas/`, item na lista do `index.qmd`. Notas de leitura de livros novos vão para o
`Notas`, não para cá.
