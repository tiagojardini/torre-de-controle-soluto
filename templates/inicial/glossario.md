# Glossário — {EMPRESA}

> Linguagem de negócio, não de banco de dados. O dicionário de campos de cada relatório fica em `fontes/`.
> **Status:** Rascunho · Em validação · Aprovado (registrado em `decisoes/`).
> Um termo só é usado como premissa em análise quando está **Aprovado**.
> Os verbetes abaixo são pontos de partida comuns; ajuste ou apague.

---

## Previsto
**Status:** Rascunho · **Dono:** [preencher]
**Definição:** Receita esperada que já está lançada em sistema (contrato, previsão, parcela programada).
**Não confundir com:** Promessa.

## Realizado
**Status:** Rascunho · **Dono:** [preencher]
**Definição:** Receita faturada (nota emitida) no período, pela data de emissão.

## Promessa
**Status:** Rascunho · **Dono:** responsável pelo cliente
**Definição:** Receita que pode acontecer segundo quem conhece o cliente, sem lançamento em sistema. Sempre marcada `[promessa]`, com nome e data de quem estimou. Nunca soma com Previsto na mesma coluna.

## Represado
**Status:** Rascunho · **Dono:** [preencher]
**Definição proposta:** Valor vendido e executado (ou liberado) que ainda não virou nota.
**A validar:** recorte de tempo e quais status entram.

## Renovação provável
**Status:** Rascunho · **Dono:** [preencher]
**Definição proposta:** Meses vazios de um contrato recorrente que termina no período, preenchidos com o último valor + reajuste padrão, marcados até a confirmação do responsável.
