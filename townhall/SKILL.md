---
name: townhall
description: Monta o quadrante mensal do time Random pro town hall (Foi prioridade no mês passado, Pontos positivos, Prioridade pro mês seguinte, Pontos de atenção), puxando do Linear e da main do majestic_monolith o que foi entregue, o que está em andamento e o que foi só ideado, um bullet por projeto com o nome de quem fez. USAR quando a Luiza chamar /townhall, ou pedir "monta o quadrante do town hall", "o que o time fez no mês passado", "reporte mensal do Random". Aceita um mês opcional (ex.: "11/2026"); sem mês, usa o mês anterior ao atual como "foi prioridade" e o atual como "prioridade". NÃO usar pra comunicado ao lojista nem pra post de growth.
---

# Town hall mensal do Random

Monta os quatro quadrantes que a Luiza apresenta todo mês no town hall da empresa. O resultado é um texto pronto pra colar no documento dela. Não altera Linear, repositório nem arquivo.

## Quem é o Random

Random cuida da jornada do comprador na loja (buyer): do momento em que ele encontra a loja até a troca, depois da compra. Painel do lojista e financeiro são de outras equipes. Esse contexto vai numa frase no topo do resultado, porque nem todo mundo na empresa sabe.

## Passo 1 — levantar o que aconteceu no mês

Fontes, nesta ordem. Cruze as duas: nenhuma sozinha basta.

1. **Linear, time Random (`RD`).** Liste os projetos do time com `list_projects` (`team: "Random"`, `updatedAt` de 45 dias atrás, `includeMembers: true`, campos `name, status, lead, completedAt, startedAt`). Classifique cada projeto:
   - **Entregue no mês:** status Em Produção ou Testers, com `completedAt` dentro do mês. Guarde a data.
   - **Em andamento:** status Dev Flow (ou equivalente de desenvolvimento). Guarde o `startedAt`.
   - **Ideado:** status Para Planejamento ou Backlog, criado ou atualizado no mês. Ideado só quer dizer que alguém pensou como seria feito, não que foi priorizado.
2. **Git, main do `majestic_monolith`.** Rode `git fetch origin main` e `git log origin/main --since=<1º dia> --until=<1º dia do mês seguinte> --first-parent --format='%an|%s'`. Serve pra dois usos:
   - achar entrega que **não está num projeto do Random**: filtre `feat`/`fix` e compare com a lista do Linear. O prefixo da issue no título (`RD-`, `CC-`, `SN-`, `LP-`) mostra de qual time é. Só `RD-` é do Random; os outros são de outras equipes;
   - descrever o que cada projeto entregou: os títulos dos PRs dizem o que mudou pro comprador.

O que não puder confirmar (autor sem chave de time, projeto sem líder) **não entra no quadrante**: vai numa lista curta "Fora do quadrante, confirmar se é do time", e a Luiza decide.

## Passo 2 — levantar o que está mapeado pro mês seguinte

- Projetos do Random em Dev Flow que continuam (viram "fechar ...").
- Projetos em Para Planejamento com prioridade definida pela Luiza no pedido (entram como entrega só se ela disser; senão ficam em "Ideado").
- Itens que ela citar na conversa.

Nunca promova um projeto de "ideado" pra desenvolvimento por conta própria: ideado não é priorizado.

## Passo 3 — um bullet por projeto

Sem separar por etapa da jornada. Cada projeto é um bullet, com o nome de quem fez entre parênteses e o que muda pro comprador logo depois. Se um projeto tem mais de uma pessoa, liste as duas ("Lue e Emanuel").

Nomes: use o primeiro nome do autor ou do líder do projeto no Linear. Se não souber como o time chama a pessoa (ex.: apelido), use o do Linear e avise no fim.

## Passo 4 — formato do resultado

Cabeçalho: nome do time e as pessoas, como na página do Cucuricos.

```
## Random (Jornada do comprador na loja)
<nomes das pessoas do time>
```

Depois, os quatro quadrantes, nesta ordem, com estes títulos e emojis:

💡 Foi prioridade em <mês>/<aa> · 🚀 Pontos positivos de <mês>/<aa> · 🎯 Prioridade para <mês>/<aa> · ⚠️ Pontos de atenção <mês>/<aa>

Regras de escrita:

- Frase de contexto do Random logo depois do cabeçalho.
- **Foi prioridade:** um bullet por projeto, `**Nome do projeto (quem fez):** o que mudou pro comprador, numa frase. <Estado>.` O estado fecha o bullet: "No ar em 19/11", "Em testers", "Em andamento".
- **Ordem em Foi prioridade:** primeiro os já lançados, por data de lançamento (o mais antigo primeiro); depois os em andamento, pela data em que o projeto começou; por último o ideado.
- **Ideado:** um único bullet no fim, "Ideado, sem compromisso de desenvolvimento:", com os nomes separados por vírgula. Ideado só quer dizer que foi pensado como seria feito, não que foi priorizado. Nunca vira bullet próprio com nome de dev.
- **Prioridade para o mês seguinte:** um bullet por projeto, mesmo formato curto, sem data. O que já está em andamento começa com "fechar". Análises ficam como bullet próprio, sem nome de dev se ainda não tiver dono. O ideado vai no último bullet, no mesmo formato de cima.
- **Pontos positivos:** só o que a Luiza informar (pessoas que entraram, licenças, marcos, números). Se ela não informou, pergunte uma vez ou deixe os que ela já tinha. Nunca invente. Se ela tiver números (taxa de uso, quantidade de lojas), encaixe como no Cucuricos.
- **Pontos de atenção:** deixe em branco, a menos que ela peça sugestão. Se pedir, baseie em fato do Linear (quantos projetos em andamento ao mesmo tempo, quantos sem responsável).
- Escreva **monolito**, sem acento, nunca "monólito".
- Português do Brasil, simples, sem jargão técnico (nada de "feature flag", "endpoint", "Dev Flow" no texto final). Troque por "no ar", "em andamento", "em testers".
- Sem ID de PR.

## Passo 5 — conferir antes de entregar

- Tudo que o Linear mostra como entregue no mês está no quadrante?
- Algum `feat` do Random na main sem projeto correspondente? Se sim, entra como bullet ou vai pra lista de "confirmar".
- Nenhum item ideado aparece como entrega.
- A data de "no ar" bate com o `completedAt` do Linear (e, se divergir do que a Luiza disse, avise a diferença em uma linha).
- A ordem dos bullets de novembro segue a regra de lançados por data, depois em andamento.

Entregue o texto final primeiro, depois a lista curta "Fora do quadrante, confirmar" e as divergências. Mais nada: ela só quer colar.
