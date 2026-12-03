# Torre de Controle

Modelo de workspace de **gestão estratégica do negócio**, para usar com Claude Code (ou como contexto de um Projeto no Claude). Liga cada indicador financeiro, operacional e comercial ao sistema de origem, à regra de cálculo, ao dono e ao controle que garante que ele está certo, para decidir, prestar contas a executivos e investidores, e auditar processos.

Este repositório é o **modelo**: não contém dados de nenhuma empresa. Cada empresa ganha a sua **instância**, um repositório privado criado a partir daqui.

## Modelo × instância

```
torre-de-controle  (modelo, sem dados)
   CLAUDE.md, */CLAUDE.md, templates/, .claude/commands/, README.md
        │
        │  git merge modelo/main   ← melhorias do modelo chegam sem conflito
        ▼
torre-de-controle-<empresa>  (instância, privada)
   + docs/, INDEX.md, indicadores/arvore.md, scorecard.md, controles/matriz.md
   + <pasta>/docs/*, iniciativas/*   ← criados pelo /bootstrap e pelo uso
```

Regra: **a instância não edita arquivos do modelo**. Regras próprias da empresa vão em `docs/instrucoes-locais.md`, que prevalece sobre o `CLAUDE.md`.

## Criar uma instância

```sh
# 1. Crie no GitHub um repositório PRIVADO vazio: torre-de-controle-<empresa>
git clone <url-do-modelo> torre-de-controle-<empresa>
cd torre-de-controle-<empresa>
git remote rename origin modelo
git remote add origin <url-da-instancia>

# 2. Abra com Claude Code e rode o bootstrap
claude
> /bootstrap

# 3. Versione e publique
git add . && git commit -m "chore: bootstrap <empresa>"
git push -u origin main
```

Para receber melhorias do modelo: `git fetch modelo && git merge modelo/main`.

## Comandos

| Comando | O que faz |
|---|---|
| `/bootstrap` | Entrevista o usuário e cria os arquivos da empresa |
| `/nova-iniciativa` | Abre o dossiê de uma demanda da diretoria |
| `/conferir` | Confere um relatório contra o sistema de origem, com corte D-1 |

## Estrutura

```
/
├── CLAUDE.md             ← roteador: princípios, públicos, ciclo de trabalho
├── templates/            ← esqueletos de artefatos + templates/inicial/ (usados pelo /bootstrap)
├── .claude/commands/     ← /bootstrap, /nova-iniciativa, /conferir
│
├── estrategia/           ← plano de uma página, mapa estratégico, cenários
├── indicadores/          ← árvore, scorecard da diretoria, fichas
├── fontes/               ← racional dos relatórios + conferências com a origem
├── analises/             ← previsto × realizado, represado, forecast, carteira
├── controles/            ← matriz risco × controle, achados
├── iniciativas/          ← dossiê de cada demanda da diretoria
├── decisoes/             ← decisões e issues
├── relatorios/           ← executivo mensal, pacote para investidores, devolutivas
└── raw/                  ← exports brutos (não versionado)
```

## Ciclo de trabalho

Conferir → entender o racional → alinhar termos → analisar → bater com a operação → reportar e decidir → corrigir na origem.

## Convenções

- Artefatos em `<pasta>/docs/AAAA-MM-DD-descritivo.md`.
- Frontmatter YAML só em arquivos com estado (iniciativa, decisão, issue, achado, indicador).
- Toda informação rotulada: `[fato]`, `[regra]`, `[hipótese]`, `[promessa]`.
- `raw/` e planilhas fora do git.

## Plugins recomendados

No Claude: **Finance** (conferência, previsto × realizado, auditoria), **Operations** (processos, risco) e **Data** (exploração e validação de dados), da Anthropic.

## Referências e créditos

- **CEOS** (bradfeld/ceos, MIT): gestão da empresa como markdown, frontmatter só onde há estado, separação entre o repositório-modelo e os dados da empresa.
- **product-mgmt** (MIT): `CLAUDE.md` por pasta como copiloto especializado, templates como esqueletos, `/bootstrap`.
- **knowledge-work-plugins** da Anthropic (Apache-2.0): métodos de reconciliação, análise de variação, auditoria, processos e risco.
- **consulting-skills** (fzfclee, Apache-2.0): árvore de indicadores, balanced scorecard, cenários.
- **company-os-starter-kit** (Workflowsio, MIT): `INDEX.md` como catálogo e pasta para insumos brutos.
- **COSO 2013**: referência para a matriz risco × controle.
