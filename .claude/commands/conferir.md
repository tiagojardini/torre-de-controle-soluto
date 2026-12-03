---
description: Confere um relatório ou export contra o sistema de origem com corte D-1 e classifica as diferenças.
argument-hint: "<arquivo em raw/> [chave de comparação]"
---

# Conferir relatório

1. Identifique o relatório e a data/hora da carga. Se não houver ficha em `fontes/docs/`, crie antes (template `templates/ficha-fonte.md`).
2. Defina o corte: registros criados até ontem, 23h59. Confirme com o usuário.
3. Obtenha os dados de origem (sistemas em `docs/sistemas.md`) pela ferramenta disponível na sessão; se não houver acesso, peça o export ao usuário e registre a data da extração.
4. Calcule em código (nunca de cabeça): totais, contagem, diferenças por chave e os 20 maiores valores.
5. Classifique cada diferença: `tempo`, `regra`, `vínculo`, `cadastro`, `teste`, `não explicada`.
6. Escreva `fontes/conferencias/AAAA-MM-DD-slug.md` (template `templates/conferencia.md`) com a conclusão na primeira linha.
7. Para cada diferença de `cadastro` ou `vínculo` relevante, abra um achado em `controles/docs/`.
8. Atualize `INDEX.md`.
