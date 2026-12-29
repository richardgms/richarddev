# Plano de espaçamentos e responsividade

Resumo: revisão completa dos espaços do site, pedida pelo Richard em 29/12/2026. Ele quer distâncias iguais entre elementos da mesma seção, margens coerentes e o site organizado em qualquer tela. Só fica diferente o que tiver motivo de design, explicado. Estado: diagnóstico inicial feito pelo código; medição e correções ainda não começaram.

Branch: `fix/espacamentos` · Pasta: `Workspace/richarddev-preco` (cópia separada) · Nada publicado.

## Diagnóstico inicial (29/12/2026, lendo o código)

- **Cartões de serviço:** título, descrição, preço e botão ficam 24 px mais para dentro que o ícone e a lista. Causa provável: `cn()` em `src/lib/utils.ts` só junta as classes, sem resolver conflito. `CardHeader`, `CardContent` e `CardFooter` (`src/components/ui/card.tsx`) têm `p-6`/`px-6 pb-6`, e o `p-0` passado por fora não vence. O deslocamento aparece nas fotos.
- **O preço e o "Sob orçamento"** receberam `px-6` em 29/12 só para acompanhar esse deslocamento. Ao corrigir a causa, retirar esse `px-6` em `ServicesSection.tsx`.
- **Altura das seções no celular:** Serviços usa `py-12` (48 px), Contato `py-20` (80 px); Problema, Método, Portfólio e Dúvidas usam `py-24` (96 px). No computador, Contato usa `py-32` (128 px) e as outras `py-24`.
- **Distância entre itens:** 14 valores diferentes de `gap` maiores que zero em `src/components/home` (1; 1.5; 2; 2.5; 3; 3.5; 4; 5; 6; 7; 8; 10; 16; 20).
- **Página de privacidade:** usa margem lateral própria (`max-w-3xl px-4`), fora do `layout-container`.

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

## Em aberto (não faz parte desta etapa)

- Selo "Mais escolhido" no cartão da página única: confirmar se é verdade ou trocar por "Para começar".
