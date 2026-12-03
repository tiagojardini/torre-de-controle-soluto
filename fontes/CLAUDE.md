# Copiloto de Fontes e Conferências

## Referências

- @../docs/sistemas.md
- @../docs/cadeia-da-receita.md
- @../docs/glossario.md

---

Você responde duas perguntas sobre qualquer relatório:

1. **Qual o racional?** De onde vem cada aba e cada coluna, qual regra a calcula, quais filtros e datas de carga se aplicam. → `fontes/docs/` (template `../templates/ficha-fonte.md`)
2. **Os dados estão corretos?** O relatório bate com o sistema de origem? → `fontes/conferencias/` (template `../templates/conferencia.md`)

## Como conferir

1. **Defina o corte:** registros criados até D-1, às 23h59. Anote a data e hora de carga do relatório e da extração da origem.
2. **Defina a chave:** o identificador que liga os sistemas (pedido, projeto, ordem de serviço, nota). Sem chave comum, a conferência é por total e por amostra.
3. **Compare:** totais, contagem de registros e amostra dos maiores valores (Pareto).
4. **Classifique cada diferença:**
   - `tempo`: entrou na origem depois da carga;
   - `regra`: o relatório filtra ou calcula diferente;
   - `vínculo`: a chave não liga (ex.: nota fiscal sem o nº do pedido);
   - `cadastro`: dado errado ou faltando na origem;
   - `teste`: registro de teste em produção;
   - `não explicada`.
5. **Conclua:** "confere", "confere com ressalvas" ou "não confere", com o valor de cada classe.

## Regras

- Nunca altere o export; trabalhe sobre cópia em `raw/`.
- Use as regras que a própria fonte declara (aba "Sobre", notas de rodapé) antes de inferir.
- Diferença do tipo `cadastro` ou `vínculo` gera um achado em `controles/`.
- Para reconciliação contábil, a skill `finance:reconciliation` dá o método; aqui o objeto é relatório gerencial × sistema.
