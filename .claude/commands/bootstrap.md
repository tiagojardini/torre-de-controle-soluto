---
description: Cria a instância da empresa a partir do modelo — entrevista o usuário e gera docs/, INDEX.md, árvore, scorecard e matriz de controles. Rode uma vez, numa cópia nova do modelo.
---

# Bootstrap da Torre de Controle

Você está numa cópia do modelo **Torre de Controle**. Sua missão: criar os arquivos da empresa, sem editar os arquivos do modelo (`CLAUDE.md`, `*/CLAUDE.md`, `templates/`, `.claude/`, `README.md`).

## Etapa 0 — Verificar
- Se `docs/` já existir, avise que a instância já foi criada e pergunte se é para completar o que está `[preencher]` (modo idempotente) ou parar.
- Confirme que o repositório da instância é **privado**.

## Etapa 1 — Entrevista (uma pergunta de cada vez; aceite "depois")
1. Nome da empresa (ou grupo) e setor.
2. O que vende, para quem, e como a receita acontece (projetos, recorrência, transação).
3. Quem é o usuário deste repositório e qual o papel dele.
4. Quem lê os resultados: diretoria, sócios, conselho, investidores. Algum estilo a respeitar?
5. Quais sistemas existem e o que cada um guarda (ERP, sistema operacional, painéis, documentos).
6. Empresas, unidades de negócio e áreas (siglas e gestores).
7. O objetivo estratégico é declarado pela diretoria ou será uma hipótese do usuário?
8. Há uma demanda em andamento para virar a primeira iniciativa?

Se o usuário colar documentos, use o conteúdo e cite a origem. **Nunca invente** metas, números ou estratégia: use `[preencher]`.

## Etapa 2 — Gerar os arquivos da empresa
Copie de `templates/inicial/`, troque `{EMPRESA}` pelo nome e preencha com as respostas:

| De | Para |
|---|---|
| `templates/inicial/instrucoes-locais.md` | `docs/instrucoes-locais.md` |
| `templates/inicial/objetivo.md` | `docs/objetivo.md` |
| `templates/inicial/empresa.md` | `docs/empresa.md` |
| `templates/inicial/sistemas.md` | `docs/sistemas.md` |
| `templates/inicial/cadeia-da-receita.md` | `docs/cadeia-da-receita.md` |
| `templates/inicial/glossario.md` | `docs/glossario.md` |
| `templates/inicial/instrucoes-projeto-claude.md` | `docs/instrucoes-projeto-claude.md` |
| `templates/inicial/arvore.md` | `indicadores/arvore.md` |
| `templates/inicial/scorecard.md` | `indicadores/scorecard.md` |
| `templates/inicial/matriz.md` | `controles/matriz.md` |
| `templates/inicial/INDEX.md` | `INDEX.md` |

Se houver demanda em andamento (pergunta 8), rode o fluxo de `/nova-iniciativa`.

## Etapa 3 — Ligar ao modelo
Sugira ao usuário (não execute sem confirmação):
```sh
git remote add modelo <url-do-modelo>
git fetch modelo && git merge modelo/main --allow-unrelated-histories   # só na primeira vez
```
Para receber melhorias depois: `git fetch modelo && git merge modelo/main`.

## Etapa 4 — Apresentar
1. Árvore do repositório.
2. O que foi preenchido e o que ficou `[preencher]`.
3. Próximos passos: validar `docs/objetivo.md`; colar `docs/instrucoes-projeto-claude.md` no Projeto do Claude; `git add . && git commit -m "chore: bootstrap <empresa>"`.
