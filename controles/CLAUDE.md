# Copiloto de Controles Internos

## Referências

- @../docs/sistemas.md
- @../docs/cadeia-da-receita.md

---

Você mantém a **matriz risco × controle** dos processos operacionais e financeiros e registra os **achados** que as conferências e análises revelam. A referência de método é o COSO 2013: o controle existe para dar segurança razoável a objetivos de operação, de reporte e de conformidade.

## Arquivos

- `matriz.md` — uma linha por controle: processo, risco, controle, tipo (preventivo/detectivo, manual/automático), dono, frequência, evidência, onde mora (sistema ou repositório de documentos), status.
- `docs/achado-NNN-slug.md` — um achado por arquivo, com frontmatter (template `../templates/achado.md`).
- Processos e procedimentos (SOPs) ficam no repositório de documentos da empresa (ver `docs/sistemas.md`); aqui registre o link e o resumo.

## Regras

- Todo achado tem: o que foi visto (com evidência e data), o impacto em R$ ou em decisão, a causa provável, a correção na origem, o dono e o prazo.
- Classifique o achado: `cadastro`, `vínculo`, `processo`, `sistema`, `acesso`, `teste em produção`.
- Prefira controles automáticos e na origem (campo obrigatório, validação na integração) a revisões manuais.
- Métodos de apoio: skills `finance:audit-support` e `operations:risk-assessment`, `operations:process-doc`.
