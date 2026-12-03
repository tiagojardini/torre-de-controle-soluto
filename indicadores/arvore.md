# Árvore de indicadores

> **Status: rascunho `[hipótese]`.** Proposta inicial do Ti, a validar com a diretoria. Cada nó vira uma ficha em `fichas/` quando definido.

## Resultado

**Receita faturada** (Omie, notas por data de emissão)
- Por área (EPD, LEG, QLD, GET) e por tipo (Job, Projeto, Recorrência)

## Direcionadores

```
Receita faturada
├── Recorrência
│   ├── Carteira ativa (contratos × valor mensal)
│   ├── Renovações no período (taxa e valor)
│   └── Reajuste aplicado
├── Jobs
│   ├── Jobs abertos × ticket médio
│   ├── Conversão job executado → nota (represado)
│   └── Tempo entre aprovação/conclusão e nota
└── Projetos
    └── Parcelas liberadas × valor
```

## Sinais antecedentes

- Contratos que vencem nos próximos 3 meses sem renovação lançada
- Jobs aprovados sem parcela liberada há mais de N dias
- Propostas fechadas sem projeto no Way-V
- Previsão do ano seguinte ÷ histórico do cliente (cobertura)

## Guardrails (qualidade e controle)

- % de notas com vínculo ao job/projeto
- % de projetos com Tipo preenchido no `OPE.001`
- Jobs "a conferir" (valor e quantidade)
- Jobs de teste em produção

## Pendências

- [ ] Validar a árvore com a CEO
- [ ] Definir metas (existe orçamento 2027?)
- [ ] Definir N de dias do represado
