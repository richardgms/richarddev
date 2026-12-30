# Plano de espaçamentos e responsividade

Resumo: revisão completa dos espaços do site, pedida pelo Richard em 29/12/2026. Ele quer distâncias iguais entre elementos da mesma seção, margens coerentes e o site organizado em qualquer tela. Só fica diferente o que tiver motivo de design, explicado. Estado: **Etapas 1 a 4 concluídas localmente em 30/12/2026** (aguardando ok para publicar/enviar ao GitHub).

Branch: `fix/espacamentos` · Pasta: `Workspace/richarddev-preco` (cópia separada) · Nada publicado.

## Diagnóstico inicial (29/12/2026, lendo o código)

- **Cartões de serviço:** título, descrição, preço e botão ficam 24 px mais para dentro que o ícone e a lista. Causa provável: `cn()` em `src/lib/utils.ts` só junta as classes, sem resolver conflito. `CardHeader`, `CardContent` e `CardFooter` (`src/components/ui/card.tsx`) têm `p-6`/`px-6 pb-6`, e o `p-0` passado por fora não vence. O deslocamento aparece nas fotos.
- **O preço e o "Sob orçamento"** receberam `px-6` em 29/12 só para acompanhar esse deslocamento. Ao corrigir a causa, retirar esse `px-6` em `ServicesSection.tsx`.
- **Altura das seções no celular:** Serviços usa `py-12` (48 px), Contato `py-20` (80 px); Problema, Método, Portfólio e Dúvidas usam `py-24` (96 px). No computador, Contato usa `py-32` (128 px) e as outras `py-24`.
- **Distância entre itens:** 14 valores diferentes de `gap` maiores que zero em `src/components/home` (1; 1.5; 2; 2.5; 3; 3.5; 4; 5; 6; 7; 8; 10; 16; 20).
- **Página de privacidade:** usa margem lateral própria (`max-w-3xl px-4`), fora do `layout-container`.

## Medições iniciais (29/12/2026, Playwright CLI local, rastreio bloqueado)

Testado em `http://localhost:3005` com `googletagmanager`, `google-analytics`, `cloudflareinsights` e `gtag/js` bloqueados. Nenhuma largura teve rolagem horizontal (`overflowX = 0` em todas, tanto na página inicial quanto em `/privacidade`).

### Margem lateral, espaçamento vertical e sobra (página inicial + `/privacidade`)

| Seção | 320 px | 390 px | 768 px | 1024 px | 1366 px | 1920 px |
|---|---|---|---|---|---|---|
| **Menu (`nav`)** margem X / altura | 16 px / 65 px | 19,5 px / 65 px | 38,4 px / 65 px | 51,2 px / 65 px | 83 px / 65 px | 360 px / 65 px |
| **Topo (`#home`)** `py` / margem X / `gap` | 96/64 · 16 · 40 | 96/64 · 19,5 · 40 | 96/64 · 38,4 · 40 | 96/64 · 51,2 · 80 | 96/64 · 83 · 80 | 96/64 · 360 · 80 |
| **Problema** `py` / margem X / título→grade / `gap` / cartão | 96/96 · 16 · 64 · 32 · p32/g20 | 96/96 · 19,5 · 64 · 32 · p32/g20 | 96/96 · 38,4 · 64 · 32 · p40/g20 | 96/96 · 51,2 · 64 · 32 · p40/g20 | 96/96 · 83 · 64 · 32 · p40/g20 | 96/96 · 360 · 64 · 32 · p40/g20 |
| **Serviços (`#servicos`)** `py` / margem X / título→grade / `gap` / cartão | 48/48 · 16 · 32 · 24 · p16/g8 | 48/48 · 19,5 · 32 · 24 · p16/g8 | 96/96 · 38,4 · 64 · 24 · p32/g16 | 96/96 · 51,2 · 64 · 32 · p32/g16 | 96/96 · 83 · 64 · 32 · p32/g16 | 96/96 · 360 · 64 · 32 · p32/g16 |
| **Método** `py` / margem X / selo→h2 / h2→p / `gap` / cartão | 96/96 · 16 · 24 · 24 · 64 · p24 | 96/96 · 19,5 · 24 · 24 · 64 · p24 | 96/96 · 38,4 · 24 · 24 · 64 · p24 | 96/96 · 51,2 · 24 · 24 · 64 · p24 | 96/96 · 83 · 24 · 24 · 64 · p24 | 96/96 · 360 · 24 · 24 · 64 · p24 |
| **Portfólio (`#portfolio`)** `py` / margem X / título→grade / `gap` / cartão | 96/96 · 16 · 64 · 32 · p24 | 96/96 · 19,5 · 64 · 32 · p24 | 96/96 · 38,4 · 64 · 32 · p24 | 96/96 · 51,2 · 64 · 32 · p24 | 96/96 · 83 · 64 · 32 · p24 | 96/96 · 360 · 64 · 32 · p24 |
| **Dúvidas (`#faq`)** `py` / margem X / título→lista / `gap` / item | 96/96 · 16 · 64 · 16 · 20/24 | 96/96 · 19,5 · 64 · 16 · 20/24 | 96/96 · 38,4 · 64 · 16 · 20/24 | 96/96 · 128 · 64 · 16 · 20/24 | 96/96 · 299 · 64 · 16 · 20/24 | 96/96 · 576 · 64 · 16 · 20/24 |
| **Contato (`#contato`)** `py` / margem X / h2→p / cartão | 80/80 · **0** · 16 · p24 | 80/80 · **0** · 16 · p24 | 128/128 · **0** · 16 · p40 | 128/128 · **0** · 16 · p56 | 128/128 · 83 · 16 · p56 | 128/128 · 360 · 16 · p56 |
| **Rodapé (`footer`)** `py` / margem X | 64/32 · 16 | 64/32 · 19,5 | 64/32 · 38,4 | 64/32 · 51,2 | 64/32 · 83 | 64/32 · 360 |
| **Privacidade (`/privacidade`)** `py` / margem X texto | 128/80 · 16 | 128/80 · 16 | 128/80 · 16 | 128/80 · 144 | 128/80 · 315 | 128/80 · 592 |

Espaço vazio entre seções consecutivas: `0 px` em todas as larguras (as faixas se encostam com fundo alternado). Sobra lateral (`overflowX`): `0 px` em todas as larguras.

### Causa confirmada do deslocamento nos cartões de serviço (antes da correção)

Medição real no navegador em 390 px (cartão com `p-4` = 16 px) e 1366 px (cartão com `p-8` = 32 px):

- `CardHeader` recebeu `class="flex flex-col gap-2 p-6 p-0 gap-0"` → venceu `p-6` (**24 px** em cima, embaixo e dos lados).
- `CardContent` recebeu `class="px-6 pb-6 p-0"` → venceram `px-6` e `pb-6` (**24 px** nos lados e embaixo).
- `CardFooter` recebeu `class="flex items-center p-6 pt-0 p-0 w-full flex justify-center mt-2"` → venceu `p-6` (**24 px** nos lados e embaixo).
- Motivo: `cn()` em `src/lib/utils.ts` só junta strings sem resolver conflito, e na ordem do CSS gerado pelo Tailwind v4 `p-6`/`px-6`/`pb-6` ficam depois de `p-0`.
- Efeito medido nos 3 cartões:
  - Em **390 px**: ícone, divisória e lista começam em **16 px**; título, descrição, preço (`px-6` manual) e botão começam em **40 px** (+24 px), e o botão fica a **40 px** da borda inferior (`16 + 24`).
  - Em **1366 px**: ícone, divisória e lista começam em **32 px**; título, descrição, preço e botão começam em **56 px** (+24 px), e o botão fica a **56 px** da borda inferior (`32 + 24`).
  - Espaços verticais também inchavam em +24 px: ícone→título ficou **32 px** (celular) / **40 px** (desktop); título→descrição **28 px** / **30 px**; descrição→preço **32 px** / **40 px**.
- **Achado novo na medição (Contato):** `CTASection.tsx` coloca `w-full` junto com `.layout-container` (`w-[90%]` em `@layer components`). Como `w-full` está em `@layer utilities`, vence e zera a margem lateral do cartão de Contato em **320, 390, 768 e 1024 px** (0 px — o cartão encosta nas bordas).
- **Achado em Privacidade:** a página usa `max-w-3xl mx-auto px-4` (margem fixa de 16 px em 320–768 px, e **16 px a mais** para dentro em 1024–1920 px em relação à faixa de Dúvidas, que usa `layout-container max-w-3xl` sem `px-4`).
- **Achado no selo→título:** Problema, Serviços, Portfólio e Dúvidas usam `20 px` (`mb-5`); Método usa `24 px` (`gap-6`).

### Validação após corrigir os cartões de serviço (29/12/2026)

- Mudança aplicada: removidos `p-6`/`gap-2` de `CardHeader`, `px-6 pb-6` de `CardContent` e `p-6 pt-0` de `CardFooter` em `src/components/ui/card.tsx` (sem adicionar biblioteca); removido o `px-6` manual dos 3 blocos de preço em `src/components/home/ServicesSection.tsx`.
- Resultado medido nos 3 cartões:
  - **320 e 390 px**: ícone, título, descrição, preço, divisória, lista e botão (esquerda, direita e base) todos em **16 px**.
  - **768, 1024, 1366 e 1920 px**: todos em **32 px**.
  - **1366 px**: os 3 cartões ficaram com a mesma altura (**539 px**, antes **635 px**); "Páginas de Infoprodutos" passou a caber em 1 linha.
  - **390 px**: o bloco do meio (mais conteúdo) mede **457 px** e os laterais **391 px** (antes 553 px / 487 px / 519 px).
- Regressão nas 6 larguras: **zero** diferença em `home`, Problema, Método, Portfólio (`CardContent` segue com `24 px` nos 4 lados), Dúvidas, Contato e `/privacidade`; `overflowX = 0` em todas.
- Observação para a Etapa 2: sem os `24 px` extras, o topo interno do cartão de serviço no celular ficou justo (`8 px` ícone→título, `4 px` título→descrição, `8 px` descrição→preço).

## Etapas

1. **Medir** todas as seções em 320, 390, 768, 1024, 1366 e 1920 px: margens laterais, espaço entre seções, título → conteúdo, entre cartões, dentro do cartão e sobra lateral. Registrar aqui em tabela.
2. **Propor a regra única**: poucos tamanhos, cada um com uma função. Mostrar ao Richard antes de aplicar no site todo.
3. **Corrigir seção por seção**, começando pelos cartões de serviço. Um commit por item, com antes e depois.
4. **Conferir**: medir de novo, montar o site e registrar a regra final em `docs/design-system.md`.

## Limites

- Não mudar textos, preços, cores nem fotos. Os textos de 29/12 estão aprovados e publicados.
- Manter a área de toque de 44 px e o contraste descritos em `docs/design-system.md`.
- Ao testar localmente, bloquear `googletagmanager`, `google-analytics` e `cloudflareinsights`, para não contar visita.
- A versão principal vai direto para o ar: publicar só com ok do Richard.
- `next dev` acrescenta um bloco ao `AGENTS.md`; não misturar isso com os commits de espaçamento.
- Não precisa de biblioteca, repositório nem skill de fora.

## Medições finais após aplicar a Opção 1 (30/12/2026, Playwright CLI local, rastreio bloqueado)

Testado em `http://localhost:3005` (`/` e `/privacidade`) em **320, 390, 600, 768, 1024, 1366 e 1920 px**, com `googletagmanager`, `google-analytics`, `cloudflareinsights` e `gtag/js` bloqueados.

| Seção | 320 px | 390 px | 600 px | 768 px | 1024 px | 1366 px | 1920 px |
|---|---|---|---|---|---|---|---|
| **Capa (`#home`)** `pt/pb` · margem X · largura | 85/20 · 16 · 288 | 85/20 · 20 · 351 | 85/20 · 30 · 540 | 85/20 · 38 · 691 | 96/64 · 51 · 922 | 96/64 · 83 · 1200 | 96/64 · 360 · 1200 |
| **Problema** `pt/pb` · margem X · selo→h2→p · `gap` | 64/64 · 16 · 20/20 · 24 | 64/64 · 20 · 20/20 · 24 | 64/64 · 30 · 20/20 · 24 | 96/96 · 38 · 20/20 · 32 | 96/96 · 51 · 20/20 · 32 | 96/96 · 83 · 20/20 · 32 | 96/96 · 360 · 20/20 · 32 |
| **Serviços** `pt/pb` · margem X · selo→h2 · `gap` | 64/64 · 16 · 20 · 24 | 64/64 · 20 · 20 · 24 | 64/64 · 30 · 20 · 24 | 96/96 · 38 · 20 · 32 | 96/96 · 51 · 20 · 32 | 96/96 · 83 · 20 · 32 | 96/96 · 360 · 20 · 32 |
| **Método** `pt/pb` · margem X · selo→h2→p · `gap` | 64/64 · 16 · 20/20 · 40 | 64/64 · 20 · 20/20 · 40 | 64/64 · 30 · 20/20 · 40 | 96/96 · 38 · 20/20 · 40 | 96/96 · 51 · 20/20 · 64 | 96/96 · 83 · 20/20 · 64 | 96/96 · 360 · 20/20 · 64 |
| **Portfólio** `pt/pb` · margem X · selo→h2→p · `gap` · cartão | 64/64 · 16 · 20/20 · 24 · p24 | 64/64 · 20 · 20/20 · 24 · p24 | 64/64 · 30 · 20/20 · 24 · p24 | 96/96 · 38 · 20/20 · 32 · p32 | 96/96 · 51 · 20/20 · 32 · p32 | 96/96 · 83 · 20/20 · 32 · p32 | 96/96 · 360 · 20/20 · 32 · p32 |
| **Dúvidas (`#faq`)** `pt/pb` · margem X · largura · selo→h2 | 64/64 · 16 · 288 · 20 | 64/64 · 20 · 351 · 20 | 64/64 · 30 · 540 · 20 | 96/96 · 38 · 691 · 20 | 96/96 · 128 · 768 · 20 | 96/96 · 299 · 768 · 20 | 96/96 · 576 · 768 · 20 |
| **Contato (`#contato`)** `pt/pb` · margem X · cartão | 64/64 · **16** · p24 | 64/64 · **20** · p24 | 64/64 · **30** · p24 | 96/96 · **38** · p32 | 96/96 · **51** · p48 | 96/96 · **83** · p48 | 96/96 · **360** · p48 |
| **Rodapé (`footer`)** `pt/pb` · margem X · divisória (antes/depois) | 64/64 · 16 · 32/32 | 64/64 · 20 · 32/32 | 64/64 · 30 · 32/32 | 64/64 · 38 · 32/32 | 64/64 · 51 · 32/32 | 64/64 · 83 · 32/32 | 64/64 · 360 · 32/32 |
| **Privacidade (`/privacidade`)** `pt/pb` · margem X · largura | 112/64 · **16** · 288 | 112/64 · **20** · 351 | 112/64 · **30** · 540 | 128/96 · **38** · 691 | 128/96 · **128** · 768 | 128/96 · **299** · 768 | 128/96 · **576** · 768 |

- **Sobra lateral (`overflowX`):** `0 px` em todas as 7 larguras (início e `/privacidade`).
- **Capa no celular/telas médias (alinhamento aprovado em 30/12/2026):** esquerda em `< 640 px` (botão travado em `229 px` a partir de `480 px` para não esticar em celulares largos); centralizado em `640–1023 px`; computador (`1024 px+`) intacto.
- **Contraste medido (390 px):** texto secundário sobre fundo base `8,33:1` e sobre cartão `7,67:1`; `brand-text` sobre base `5,72:1`; texto suave no rodapé `5,51:1` (todos `>= 4,5:1`).
- **Pendências pequenas encontradas na medição de toque (390 px):** botão `Abrir menu` corrigido para `44 × 44 px` sem alterar altura do menu (`65 px`); permanecem apenas logo `Richard Gomes.` (`36 px` no topo / `30 px` no rodapé) e link inline `Privacidade` no rodapé (`15 px`).

## Decisões encerradas

- **Selo "Mais Escolhido"** no cartão da página única: confirmado pelo Richard em 30/12/2026 como verdadeiro na prática — mantido.
- **Área de toque do botão `Abrir menu`:** ampliada de `32 × 32 px` para `44 × 44 px` em 30/12/2026 (`Navbar.tsx`), mantendo a barra em `65 px`.
