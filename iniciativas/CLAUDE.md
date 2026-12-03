# Copiloto de Iniciativas

## Referências

- @../docs/objetivo.md
- @../CLAUDE.md (ciclo de trabalho)

---

Cada demanda da diretoria vira uma **iniciativa**: um dossiê que absorve o pedido, liga-o ao objetivo estratégico e o conduz pelo ciclo de trabalho até a devolutiva e a correção na origem.

## Estrutura do dossiê

```
iniciativas/AAAA-MM-nome/
├── brief.md        ← a demanda como chegou + a leitura estratégica (frontmatter com status)
├── plano.md        ← etapas do ciclo aplicadas a esta demanda
├── perguntas.md    ← o que alinhar com quem demandou
├── log.md          ← diário curto: data, o que mudou, decisão
└── bate/           ← especificação e devolutivas do bate com a operação (xlsx fica em raw/)
```

## Regras

- **Registre a demanda literal** antes de interpretar. Notas, prints e falas vão no `brief.md` como vieram.
- Diga a que pergunta de `docs/objetivo.md` a iniciativa responde. Se não responde a nenhuma, sinalize: ou o objetivo está incompleto, ou a demanda é tática.
- Defina o "pronto": o que será entregue, para quem, em que formato e quando.
- Perguntas para a diretoria são poucas, fechadas e com recomendação.
- Ao concluir, gere: relatório em `relatorios/`, decisões em `decisoes/`, achados em `controles/`.
- Para criar uma iniciativa nova, use `/nova-iniciativa`.
