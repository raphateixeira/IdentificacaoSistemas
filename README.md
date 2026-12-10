# Identificação de Sistemas

Modelagem a partir de dados: mínimos quadrados, sinais PRBS, modelos ARX, OE e LIT; extensão para métodos regularizados.

🔗 Site: <https://raphateixeira.github.io/IdentificacaoSistemas/>

| Pasta | Conteúdo |
|---|---|
| `Notas/` | Notas e apresentações (Quarto/revealjs) |
| `_freeze/` | Resultados congelados dos códigos (usados pelo CI) |
| `imgs/` | Brasão da UFPA |

Faz parte dos **Fundamentos** de estudo: [Identificação de Sistemas](https://raphateixeira.github.io/IdentificacaoSistemas/) · [Controle Digital](https://raphateixeira.github.io/ControleDigital/) · [Controle Preditivo (MPC)](https://raphateixeira.github.io/ControleMPC/) · [Resposta em Frequência](https://raphateixeira.github.io/RespostaFrequencia/) · [Conversores de Energia](https://raphateixeira.github.io/ConversoresEnergia/);
as notas de leitura dos livros ficam em [Notas](https://raphateixeira.github.io/Notas/).
Até 2026-12-09 este material ficava em `Notas/fundamentos/identificacao-sistemas/`.

## Renderização

```bash
sh ~/GitRTx/.github/scripts/atualizar-tema.sh   # baixa o tema TemaRTx.scss
quarto preview
```

Requer Quarto, Python 3 (`numpy`, `scipy`, `matplotlib`), TinyTeX e `pdf2svg` (figuras TikZ via extensão `quarto-tikz`).
