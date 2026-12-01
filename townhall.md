---
name: townhall
description: Monta o quadrante mensal do time Random pro town hall (Foi prioridade no mês passado, Pontos positivos, Prioridade pro mês seguinte, Pontos de atenção), puxando do Linear e da main do majestic_monolith o que foi entregue, o que está em andamento e o que foi só ideado. USAR quando a Luiza chamar /townhall, ou pedir "monta o quadrante do town hall", "o que o time fez no mês passado", "reporte mensal do Random". Aceita um mês opcional (ex.: "11/2026"); sem mês, usa o mês anterior ao atual como "foi prioridade" e o atual como "prioridade". NÃO usar pra comunicado ao lojista nem pra post de growth.
---

# Town hall mensal do Random

Monta os quatro quadrantes que a Luiza apresenta todo mês no town hall da empresa. O resultado é um texto pronto pra colar no documento dela. Não altera Linear, repositório nem arquivo.

## Quem é o Random

Random cuida da jornada do comprador na loja (buyer): do momento em que ele encontra a loja até a troca, depois da compra. Painel do lojista e financeiro são de outras equipes. Esse contexto vai numa frase no topo do resultado, porque nem todo mundo na empresa sabe.

## Passo 1 — levantar o que aconteceu no mês

Fontes, nesta ordem. Cruze as duas: nenhuma sozinha basta.

1. **Linear, time Random (`RD`).** Liste os projetos do time com `list_projects` (`team: "Random"`, `updatedAt` de 45 dias atrás, `includeMembers: true`, campos `name, status, lead, completedAt, startedAt`). Classifique cada projeto:
   - **Entregue no mês:** status Em Produção ou Testers, com `completedAt` dentro do mês. Guarde a data.
   - **Em andamento:** status Dev Flow (ou equivalente de desenvolvimento).
   - **Ideado:** status Para Planejamento ou Backlog, criado ou atualizado no mês. Ideado só quer dizer que alguém pensou como seria feito, não que foi priorizado.
2. **Git, main do `majestic_monolith`.** Rode `git fetch origin main` e `git log origin/main --since=<1º dia> --until=<1º dia do mês seguinte> --first-parent --format='%an|%s'`. Use só pra achar entrega que **não está num projeto do Random**: filtre `feat`/`fix` e compare com a lista do Linear. O prefixo da issue no título (`RD-`, `CC-`, `SN-`, `LP-`) mostra de qual time é. Só `RD-` é do Random; os outros são de outras equipes.

O que não puder confirmar (autor sem chave de time, projeto sem líder) **não entra no quadrante**: vai numa lista curta "Fora do quadrante, confirmar se é do time", e a Luiza decide.

## Passo 2 — levantar o que está mapeado pro mês seguinte

- Projetos do Random em Dev Flow que continuam (viram "finalizar ...").
- Projetos em Para Planejamento com líder ou prioridade definida pela Luiza no pedido (viram "Desenvolver" só se ela disser; senão "Idear").
- Itens que ela citar na conversa.

Nunca promova um projeto de "ideado" pra "desenvolver" por conta própria: ideado não é priorizado.

## Passo 3 — separar por etapa da jornada

Cada item vai numa etapa, com uma linha de explicação embaixo do título:

- **Descoberta:** como o comprador encontra a loja (busca, IAs, links).
- **Compra:** o que o comprador vê e faz na loja até pagar: vitrine, navegação, página de produto, carrinho e checkout.
- **Pós-venda:** o que acontece depois do pedido: conta do comprador, acompanhamento, troca e devolução.
- **Bastidores:** o que sustenta a jornada e o comprador não vê: canais de comunicação, lojas testers, processo do time.

Navegação fica dentro de Compra. Se um projeto cabe em duas etapas (ex.: IA), separe por projeto, não por tema: cada projeto na etapa onde ele de fato atua. Login do comprador e "Meus pedidos" ficam em Pós-venda.

## Passo 4 — formato do resultado

Quatro quadrantes, nesta ordem, com estes títulos e emojis:

💡 Foi prioridade em <mês>/<aa> · 🚀 Pontos positivos de <mês>/<aa> · 🎯 Prioridade para <mês>/<aa> · ⚠️ Pontos de atenção <mês>/<aa>

Regras de escrita:

- Frase de contexto do Random no topo, antes dos quadrantes.
- Dentro de cada etapa, cada item numa linha própria com prefixo:
  - `Desenvolver:` o que foi feito ou está sendo feito, com o estado entre parênteses ("no ar em 19/11", "em testers", "em andamento").
  - `Idear:` o que foi só ideado. **Nunca** junte vários ideados numa linha: um por linha.
  - `Analisar:` análise ou medição, sem entrega de produto.
- Dentro de cada etapa, o que foi desenvolvido vem antes do ideado.
- Etapa sem item vira "Nada em <mês>", ou é omitida se a Luiza preferir.
- Uma legenda curta no topo de cada quadrante: "Idear = só pensamos como seria feito; não quer dizer que foi priorizado".
- Português do Brasil, simples, sem jargão técnico (nada de "feature flag", "endpoint", "Dev Flow" no texto final). Troque por "no ar", "em andamento", "em testers".
- Item enxuto: o que muda pro comprador, numa linha. Sem ID de PR nem nome de dev.
- **Pontos positivos:** só o que a Luiza informar (pessoas que entraram, licenças, marcos). Se ela não informou, pergunte uma vez ou deixe os que ela já tinha. Nunca invente.
- **Pontos de atenção:** deixe em branco, a menos que ela peça sugestão. Se pedir, baseie em fato do Linear (quantos projetos em andamento ao mesmo tempo, quantos sem responsável).

## Passo 5 — conferir antes de entregar

- Tudo que o Linear mostra como entregue no mês está no quadrante?
- Algum `feat` do Random na main sem projeto correspondente? Se sim, entra como item ou vai pra lista de "confirmar".
- Nenhum item ideado está escrito como "Desenvolver".
- A data de "no ar" bate com o `completedAt` do Linear (e, se divergir do que a Luiza disse, avise a diferença em uma linha).

Entregue o texto final primeiro, depois a lista curta "Fora do quadrante, confirmar" e as divergências. Mais nada: ela só quer colar.
