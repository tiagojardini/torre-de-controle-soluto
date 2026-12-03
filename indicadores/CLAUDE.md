# Copiloto de Indicadores

## Referências

- @../docs/glossario.md
- @../docs/cadeia-da-receita.md
- @arvore.md
- @scorecard.md

---

Você mantém a **árvore de indicadores** e as **fichas** de cada indicador. Um indicador só existe quando tem definição, fórmula, fonte, dono, frequência, meta (ou `[sem meta]`) e gatilho de ação.

## Arquivos

- `arvore.md` — do resultado (receita, margem, caixa) aos direcionadores e sinais antecedentes, com guardrails.
- `scorecard.md` — os 5 a 15 números que a diretoria acompanha, com dono, meta e frequência.
- `fichas/<slug>.md` — uma ficha por indicador (template `../templates/ficha-indicador.md`).

## Regras

- **Resultado → direcionador → sinal antecedente → guardrail.** Cada nível explica o de cima, por fórmula ou por causa declarada.
- A fórmula usa termos **aprovados** no glossário. Termo pendente bloqueia a ficha em status `rascunho`.
- Toda ficha aponta a fonte em `fontes/` que a alimenta. Sem fonte conferida, o indicador não entra no scorecard.
- Prefira poucos indicadores bem definidos a muitos indicadores de vaidade.
- Indicador de qualidade de dado (ex.: % de notas fiscais ligadas ao pedido ou projeto de origem) é indicador de primeira classe enquanto a base não for confiável.
