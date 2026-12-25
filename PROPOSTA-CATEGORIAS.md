# Proposta de categorias por agrupamento de fotos (set/2026 e out/2026)

**Data:** 25/12/2026 · **Método:** agrupamento por proximidade de timestamp do nome dos arquivos
(WhatsApp exporta fotos com data/hora no nome; fotos enviadas em rajada — segundos de intervalo
— são quase certamente o mesmo produto fotografado sob vários ângulos).

**Importante:** não é possível ver o conteúdo das imagens. A categoria de cada grupo é uma
**hipótese** que precisa de confirmação visual pelo usuário antes de publicar no site.

---

## 1. Grupos identificados (135 fotos + 1 avulsa)

### Grupo SET-1 a SET-8 — 08/09/2026, 43 fotos (8 rajadas)

| # | Horário (rajada) | Fotos | Lacuna até a próxima |
|---|------------------|-------|----------------------|
| SET-1 | 19:18–19:19 | 6 | 6 min |
| SET-2 | 19:26 | 5 | 5 min |
| SET-3 | 19:31–19:32 | 9 | 5,5 min |
| SET-4 | 19:38–19:39 | 9 | 2,7 min |
| SET-5 | 19:42 | 3 | 4,4 min |
| SET-6 | 19:46 | 4 | 9 min |
| SET-7 | 19:55–19:56 | 4 | 11 min |
| SET-8 | 20:07 | 3 | — |

Dentro de cada rajada o intervalo entre fotos é de 0–2 s (típico de "capturar vários ângulos do
mesmo objeto"). Entre rajadas há saltos de 2 a 11 minutos (troca de produto na mesa).
**Leitura: 8 produtos distintos fotografados em uma única sessão de 50 minutos.**

### Grupo OUT-A — 16/10/2026, 49 fotos (12:16:58–12:17:26)

Rajada contínua de ~28 s, sem pausas. **Leitura: um único produto fotografado em muitos ângulos**
(ou um lote com arte idêntica). Não há lacuna interna acima de 3 s, então separar em mais de um
produto não teria base temporal.

### Grupo OUT-B — 16/10/2026, 43 fotos (12:17:52–12:18:25)

Rajada contínua de ~33 s, separada da OUT-A por 26 s. Mesma leitura: **um único produto/lote**.

### Avulsa — `114e6ecd-664b-47d4-8ac7-0645a50ac690.jpg` (sem timestamp)

Já usada hoje no site como foto do produto "Canecas & Xícaras #1". Manter onde está.

---

## 2. Situação atual do site (para não repetir trabalho)

O `inicio.html` já tem 136 produtos com preço placeholder R$ 15 distribuídos assim:

- **Canecas & Xícaras:** 17 produtos usando as 43 fotos de SET (+ a avulsa UUID na #1)
- **Topos de Bolo:** 17 produtos usando 7 fotos de SET + 90 fotos de OUT
- **Garrafas, Embalagens, Moda Evangélica, Calçados, Caixinhas, Agendas:** produtos placeholder
  sem fotos reais (usam repetições das fotos OUT/SET)

**Problema central:** as fotos de OUT (92 fotos = 2 produtos reais) estão espalhadas por 6
categorias diferentes (festa, aniversario, embalagens, evangelica, papelaria, calcados). Isso
contradiz o princípio "mesmo timestamp = mesmo produto": 92 fotos de uma única sessão de 1 minuto
são de um produto só, não de 6.

---

## 3. Proposta de categorias

Categorias do site (manter as 8 existentes): **Canecas & Xícaras, Garrafas, Topos de Bolo,
Caixinhas de Aniversário, Agendas & Calendários, Embalagens, Moda Evangélica, Calçados.**

Sobre o pedido do usuário de separar por "xícaras, cadernos, etc.": a categoria existente
"Canecas & Xícaras" já cobre xícaras. Para "cadernos", a categoria mais próxima hoje é
"Agendas & Calendários" (papelaria). Sugere-se renomeá-la para **"Agendas, Cadernos & Calendários"**
e, se o volume crescer, criar "Cadernos" como categoria própria.

### Distribuição proposta dos grupos reais

| Grupo | Fotos | Categoria proposta | Justificativa |
|-------|-------|--------------------|---------------|
| SET-1 a SET-8 | 43 | **Canecas & Xícaras** | Sessão única de 08/09 com 8 produtos em 50 min: padrão típico de um lote de canecas/xícaras variadas (mesma base de sublimação, formatos diferentes). Estado atual do site já faz essa leitura; manter. |
| OUT-A | 49 | **A definir com o usuário** | Produto único, 49 ângulos. Sem evidência de conteúdo. Hipóteses: um produto grande fotografado de perto, ou o mesmo modelo em série. |
| OUT-B | 43 | **A definir com o usuário** | Produto único, 43 ângulos, sessão separada por 26 s da OUT-A: provavelmente um segundo produto diferente. |

> **Decisão pendente (bloqueante para publicar):** o que são OUT-A e OUT-B?
> Perguntar ao usuário qual categoria cada rajada representa. Alternativa: pedir que ele envie
> uma foto de referência ou descreva os itens das duas sessões de 16/10.

---

## 4. Estrutura de produto sugerida (cada grupo real = 1 produto com galeria)

Em vez de 1 produto por foto (estado atual, 136 produtos), cada rajada vira **um produto com
várias fotos na galeria**, o que é mais fiel à origem dos dados e mais fácil de manter:

```js
{
  id: 'set-lote-08-09',
  name: 'Canecas & Xícaras — Lote 08/09 (8 modelos)',
  cat: 'canecas',
  catLabel: 'Canecas & Xícaras',
  price: 15,               // placeholder, aguardando preço real
  priceTo: null,
  moq: null,
  desc: 'Modelos do lote de 08/09. Preço a confirmar.',
  images: [ ...6 fotos do SET-1... ],
  icon: 'canecas'
}
```

Com 8 produtos de SET, 1 de OUT-A e 1 de OUT-B o catálogo ficaria com **10 produtos reais**
(3 categorias cobertas por fotos reais; as outras 6 categorias seguem placeholder até chegarem
fotos próprias).

---

## 5. Preço placeholder

Conforme definido: **R$ 15,00 por produto** em todos os itens novos, enquanto os preços reais
não são informados. Nada de preço inventado além disso (regra do AGENTS.md).

---

## 6. Próximos passos (executar após confirmação do usuário)

1. Confirmar as categorias de OUT-A e OUT-B com o usuário.
2. Decidir: produtos por rajada (10 produtos, galerias grandes) ou por foto (estado atual).
3. Implementar em `inicio.html` (arrays `canecaModels`/`products` + `canecaPhotoPool`).
4. Testar no navegador (`xdg-open inicio.html`) conforme checklist do AGENTS.md.