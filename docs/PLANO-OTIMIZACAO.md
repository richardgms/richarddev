# Plano de otimização — richardgomes.com.br

Início: 20/10/2026 · Branch: `richardgms/otimizacao` · Hospedagem: Netlify (deploy de produção ao mesclar no `main`)
Método: skill `otimizar-site` (investigar tudo → etapas por risco → um item por vez, medindo antes e depois).

## 1. Linha de base (Lighthouse celular, mediana de 3 rodadas)

| Ambiente | Desempenho | Acessib. | Boas práticas | SEO | FCP | LCP | TBT | CLS | Peso |
|---|---|---|---|---|---|---|---|---|---|
| Publicado (Netlify) | 93 | 90 | 100 | 100 | 1,3 s | 3,1 s | 62 ms | 0 | 370 KB |
| Local (`next start`) | 89 | 90 | 100 | 100 | 0,9 s | 3,7 s | 33 ms | 0 | 408 KB |

| Prévia Netlify (PR #3, 20/10) | 93 | 96 | 100 | 69¹ | 1,2 s | 2,9 s | 80 ms | 0 | 377 KB |
| Produção no mesmo horário | 93 | 90 | 100 | 100 | 1,4 s | 2,9 s | 106 ms | 0 | 370 KB |
| **Produção depois (20/10, 5 rodadas)** | **94** | **100** | **100** | **100** | 1,3 s | 2,9 s | 96 ms | 0 | 376 KB |

Compare sempre local com local e publicado com publicado (o local não tem CDN nem compressão igual).
Prévia medida com 5 rodadas e a barra de comentários do Netlify bloqueada (`--blocked-url-patterns="*/.netlify/scripts/*"`): ela só existe na prévia, causa erro de CSP e pesa 0,5 s de CPU.
¹ A prévia recebe `X-Robots-Tag: noindex` do Netlify; em produção o SEO continua 100.

**Por que a nota de desempenho quase não mudou:** o Lighthouse *simula* um celular lento e, neste site, amarra o LCP ao carregamento do JavaScript do Next (bloqueando o JS a nota local vai a 97). O que o visitante vê melhorou: no navegador real o LCP agora acontece junto com o primeiro desenho (FCP), antes vinha ~650 ms depois por causa da animação. Para subir a nota simulada, o caminho é menos JavaScript (D2).

## 2. Diagnóstico

Severidade: 🔴 alta · 🟠 média · 🟡 baixa

### Desempenho (P)
- **P1 🔴 LCP lento por animação de entrada.** O maior elemento da primeira tela é o parágrafo do topo. A coluna de texto começa com `fadeInUp` (opacidade 0 por 0,8 s): 73% do LCP é "atraso de renderização" (2,2 s), não download.
- **P2 🟠 Pesos de fonte imitados.** As 4 fontes são variáveis (1 arquivo por família, todos os pesos dentro), mas o código só declara alguns. O navegador **imita** Inter 700 (24 elementos), Outfit 900, JetBrains Mono 700 e Lexend 500. Declarar a faixa completa dá os pesos reais sem baixar nenhum byte a mais.
- **P3 🟡 Foto do topo maior que a exibição.** `sizes="90vw"` entrega 750 px para 463 px exibidos (−14 KB possíveis).
- **P4 🟡 JS.** 25 KB de JS não usado e 12 KB de polyfills antigos no pacote do React/Next; todas as seções são componentes de cliente só para a animação de surgir na rolagem. TBT já é baixo (33–62 ms).

### Acessibilidade (A) — nota 90
- **A1 🟠 Contraste:** botão "Solicitar orçamento" (texto azul-marinho sobre azul: 3,2:1, mínimo 4,5:1) e textos do rodapé (`#a3aed0` a 60%, `text-muted` 11 px).
- **A2 🟠 Menu do celular fechado** fica com `aria-hidden` mas seus links ainda recebem foco do teclado.
- **A3 🟡 Ordem de títulos:** cards do portfólio usam `h4` logo após `h2`.
- **A4 🟡 Nome acessível ≠ texto visível:** logo do topo e do rodapé ("Ir para a página inicial" × "Richard Gomes.").

### SEO e compartilhamento (S)
- **S1 🔴 Imagem de compartilhamento em SVG.** WhatsApp, Facebook, LinkedIn e X não exibem SVG: o link do site aparece sem imagem quando compartilhado.
- **S2 🟡 Sitemap** lista âncoras (`/#portfolio`), que o Google ignora, e data de fev/2026.
- **S3 🟡 Sem ícone para iPhone/Android** (`apple-touch-icon`); favicon .ico de 26 KB.
- **S4 🟠 Sem dados estruturados** (JSON-LD de serviço profissional + perguntas frequentes): faltava descrição explícita das entidades. Marcação não garante destaque no Google nem citações em IA (ressalva revisada em 2026-11-14).

### Infra e segurança (I)
- **I1 🔴 Next 16.1.6 com falhas conhecidas** (1 crítica, 4 altas em `npm audit`). Correção: 16.4.2 (mesma versão principal).
- **I2 🟠 Node 20 no Netlify** (`netlify.toml`): fim de suporte em abr/2026. Usar Node 22 ou 24.
- **I3 🟡 Cabeçalhos:** CSP libera `unsafe-eval` (desnecessário em produção) e o Microsoft Clarity, que não está instalado; `X-Powered-By: Next.js` exposto; `X-XSS-Protection` obsoleto.

### Organização (O)
- **O1 🟡 Arquivos sem uso:** 18 SVGs em `public/` (ícones antigos e os padrões do Next/Vite) e 3 componentes (`HeroProfileImage`, `HeroBackground`, `badge`). `rg-monogram.png` tem 171 KB para exibir 36 px.
- **O2 🟡 README** é o texto padrão do `create-next-app`; `src/docs/design-system.md` fora de `docs/`.

Sem banco de dados e sem APIs: não há risco de dados nesta otimização.

## 3. Decisões (todas resolvidas em 20/10)

- **D1 — Cores com contraste (A1).** ✅ Aprovada a versão B. Três ajustes: (a) texto do botão principal em **branco** no azul atual (3,2 → 5,7:1); (b) cinza "muted" um pouco mais claro, `#6b7a99` → `#7a89a8` (4,5 → 5,1:1), e o © do rodapé sem a transparência; (c) azul em texto pequeno (rótulos como "FULLSTACK & IA", ".BR") usando o azul claro `#3380f2` (3,3 → 4,9:1). Recomendo **os três** (acessibilidade 96 → 100). Contra: muda levemente o visual da marca. Comparação A/B na página de acompanhamento; versão B pronta na branch `ab/cores-acessiveis`.
- **D2 — Animações de surgir só com CSS (P4).** ⏸ Fica para a 2ª rodada. Tira o JS de 6 seções. Mexe em todas as seções, mas é o único caminho para subir a nota simulada (ver nota acima). Recomendo **fazer numa segunda rodada**, depois de publicar esta.
- **D3 — Microsoft Clarity** ✅ Liberação removida. (mapas de calor e gravação de visitas, grátis; ~25 KB de JS e pede aviso de privacidade pela LGPD). A CSP já libera, mas não está instalado. Recomendo **remover da CSP agora** e instalar só se quiser mapas de calor.
- **D4 — Imagem de compartilhamento (S1).** ✅ Decidido: PNG da arte atual. Fonte SVG em `Documentos/Richard Gomes - Design/`.
- **D5 — Publicação.** ✅ PR #3 mesclado em 20/10 21:21. Recomendo **um PR por etapa** mesclado no `main` (o Netlify publica ao mesclar), com prévia do Netlify para medir antes.

## 4. Etapas

| Etapa | Itens | Risco |
|---|---|---|
| 0 Preparação ✅ | build local ok, linha de base | — |
| 1 Limpeza ✅ | O1, O2 | baixo |
| 2 Ganhos rápidos ✅ | P1, P2, P3, A2, A3, A4, A1 (após D1) | baixo (visual) |
| 3 SEO/compartilhamento ✅ | S1, S2, S3, S4 | baixo |
| 4 Infra/segurança ✅ | I1, I2, I3 | médio (dependências e cabeçalhos) |
| 5 JS (opcional) | P4 (após D2) | médio |
| 6 Vigilância ✅ | medir no ar, atualizar docs e playbook | — |

## 5. Registro

| Data | Item | Antes | Depois | Commit |
|---|---|---|---|---|
| 20/10 | Etapa 0 — investigação e linha de base | — | — | 60b197d |
| 20/10 | O1 arquivos sem uso, monograma | 171 KB | 8 KB | 84cea55 |
| 20/10 | O2 README, design system em docs/ | — | — | 5be05bb |
| 20/10 | P1 entrada do topo sem opacidade | LCP real 1,0 s; simulado 3,7 s; nota 89 | LCP real 0,3 s; simulado 3,5 s; nota 91 (local) | 8b7bf15 |
| 20/10 | P2 fontes com pesos reais | 4 negritos imitados, 152 KB | 0 imitados, 152 KB | 99ba666 |
| 20/10 | P3 foto do topo | — | não compensa: 14 KB estimados, perderia nitidez em tela densa | — |
| 20/10 | A2 A3 A4 menu, títulos, logo | acessib. 90 | 96 | c84c619 |
| 20/10 | S2 sitemap/robots pelo Next | âncoras, data de fev | 1 URL, data do build | d99b802 |
| 20/10 | S3 ícone de tela inicial | — | apple-icon 180 px | 08669bf |
| 20/10 | S4 dados estruturados | — | Person, ProfessionalService, WebSite, FAQPage² | c6c82fa |
| 20/10 | I1 Next 16.4.2 + audit fix | 6 vulnerab. (1 crítica) | 0 em produção (5 só no lint) | a321de2 |
| 20/10 | I2 Node no Netlify | 20 | 24 (build da prévia ok) | f5db25f |
| 20/10 | I3 cabeçalhos | unsafe-eval, X-Powered-By | só em dev; removido; Permissions-Policy | d37a8e2 |
| 20/10 | extra: fillRule/clipRule em SVG (aviso do React) | 2 avisos | 0 | 4a25eb9 |
| 20/10 | Push da branch + PR #3 (rascunho) com prévia | — | prévia ok | — |
| 20/10 | S1 imagem de compartilhamento | SVG (não aparece no WhatsApp) | PNG 1200×630, 150 KB; pílula do endereço corrigida | 6928733 |
| 20/10 | A1 cores com contraste (versão B aprovada) | acessib. 96 | 100 (celular e computador) | 1401041 |
| 20/10 | I3 Clarity removido da CSP | liberado sem uso | removido | 7c98a87 |
| 20/10 | Publicação (PR #3) + teste no ar | nota 93/90/100/100 | 94/100/100/100; LCP real = FCP; páginas, imagem, sitemap e ícone ok; menu ok; 0 erros no console | 36981a1 |

² FAQPage, ProfessionalService e Person descrevem informações da página. Não foi demonstrado ganho de citações em IA ou rich results neste projeto. O suporte a recursos específicos deve ser conferido na documentação atual do Google; a marcação, por si só, não garante exibição (ressalva revisada em 2026-11-14).

## 6. Depois da publicação

| Data | Item | Antes | Depois | Commit |
|---|---|---|---|---|
| 20/10 | Search Console: `richardgomes.com.br` como propriedade de domínio na conta profissional (TXT no DNS do Netlify) | sem cadastro | verificado | — |
| 20/10 | Favicon com o monograma RG (o Search Console mostrava o triângulo padrão do Next/Vercel) | favicon.ico padrão, 26 KB | ico 16/32/48 (5 KB) + icon.png 192 | PR #4 |
| 20/10 | Cloudflare Web Analytics (só no site publicado: `CONTEXT=production`; CSP + static.cloudflareinsights.com e cloudflareinsights.com) | sem medição de visitas | visitas chegando (POST 204); A/B intercalado 5×5 sem × com o contador: perf 89 × 91, sem efeito mensurável; +10 KB | PR #5 |

## 7. SEO, AEO e GEO — 2026-11-14

Skill: `seo-aeo-geo`. Fonte conceitual única: `C:/Users/joalh/Documentos/Fluxo de trabalho - conhecimento/seo-aeo-geo.md` (não duplicada aqui). Branch: `seo/aeo-geo`; entrega por PR para `main`, conforme o README. Escopo desta rodada: configuração técnica das páginas públicas existentes. Sem alteração de WAF, treinamento, autenticação, conteúdo comercial ou animações.

### Linha de base publicada

Auditoria de leitura em `https://richardgomes.com.br`, com 15 requisições: home, privacidade, robots, sitemap, página inexistente, variantes HTTP/www, três assets e cinco User-Agents simulados. Respostas HTTP não comprovam indexação, identidade de crawler ou recomendação por IA.

| Verificação | Resultado antes das correções |
|---|---|
| Home e `/privacidade` | HTTP 200, canonical da própria página e `index, follow`; sem X-Robots-Tag na resposta testada |
| HTTP e www | Um redirecionamento 301 para `https://richardgomes.com.br/` |
| URL inexistente | HTTP 404 real; não é soft 404 |
| Conteúdo no HTML | Serviços, seis projetos e três respostas do FAQ já presentes, sem precisar executar JavaScript para obter o texto |
| JSON-LD | Person, ProfessionalService, WebSite e FAQPage; JSON parseável e três respostas correspondentes ao HTML, normalizando espaços |
| Imagens de compartilhamento, perfil e favicon | HTTP 200 nos três recursos |
| Robots | `User-agent: * / Allow: /` e sitemap correto; permite busca e treinamento pela política atual, que foi preservada |
| User-Agents simulados | Googlebot, bingbot, OAI-SearchBot, Claude-SearchBot e PerplexityBot receberam HTTP 200 com conteúdo; não é verificação de acesso a partir de IPs oficiais |
| Sitemap | Somente home; `/privacidade` está pública/indexável e ligada no rodapé, mas ausente. `lastmod` usa a data do build, não uma revisão real |
| Menu em privacidade | Links `#home`, `#servicos`, `#portfolio`, `#faq` e `#contato` apontam para âncoras inexistentes nessa rota |
| Compartilhamento de privacidade | Canonical correto, mas Open Graph e Twitter herdados da home, incluindo URL e título comerciais |
| Renderização progressiva | 25 elementos com classes de entrada `opacity-0` no HTML inicial; o texto existe, mas a apresentação depende de JS/rolagem. Avaliação visual sem JS pendente, sem inferir perda de ranking |

Evidências brutas temporárias: `%TEMP%/codex-richarddev-seo-20261114/baseline.json`, `home.html`, `privacidade.html` e `missing.html`. Os achados relevantes estão consolidados nesta seção para não depender dos temporários.

### Ações desta rodada

| ID | Prioridade | Ação | Estado |
|---|---|---|---|
| GEO1 | Baixa | Sitemap com home e privacidade; omitir lastmod até existir data real de revisão, sem fragmentos | Implementado; XML validado no build servido por HTTP |
| GEO2 | Média | Navegação global aponta para `/#...`, funcionando também em privacidade | Implementado; cliques reais validados no computador e no celular em 2026-12-20 |
| GEO3 | Baixa | Metadados sociais de privacidade descrevem essa rota e preservam a imagem | Implementado; Open Graph e Twitter conferidos no HTML servido |
| GEO4 | Documentação | Retirar do plano e comentário a alegação não comprovada de que FAQPage garante vantagem em IA | Corrigido |

### Validação e limites

- Ambiente encontrado: Node 24.22.1, lockfile com Next 16.4.2, mas `node_modules` com Next 16.1.6. Dependências restauradas pelo lockfile com `npm ci --ignore-scripts --no-audit --no-fund`; nenhuma atualização de manifesto. Guias locais de sitemap, metadados e JSON-LD consultados depois da restauração.
- `npm run build`: passou com Next 16.4.2, incluindo TypeScript e geração estática. A primeira tentativa no sandbox falhou por bloqueio de rede ao Google Fonts; passou ao repetir com acesso autorizado. Nenhuma mudança gerada pelo build entrou no código-fonte.
- `npm run lint -- src`: passou em todo o código publicado. `npm run lint` completo falhou com 2 erros e 8 avisos em `Melhorar UI do site/support.js`, material local preexistente ignorado pelo Git; não foi alterado para encobrir a falha nem incluído no PR.
- Smoke test HTTP do build local: 7 respostas conferidas (home, privacidade, sitemap, robots, 404, imagem OG e favicon). Canonicals, H1 único por página, FAQ no HTML, JSON-LD e metadados da home preservados, navegação de privacidade para IDs da home, Open Graph/Twitter próprios da privacidade e sitemap com duas URLs sem datas artificiais. Robots comparado com produção: política idêntica. Resultado em `%TEMP%/codex-richarddev-seo-20261114/after-local.json`; servidor temporário encerrado ao terminar.
- [PR #7](https://github.com/richardgms/richarddev/pull/7) aberto com quatro commits por item. [Prévia Netlify](https://deploy-preview-7--richardgomes.netlify.app) publicada com sucesso; checks de build, cabeçalhos e redirecionamentos passaram. Repetida a conferência HTTP das 7 URLs na prévia: correções presentes, home/JSON-LD/robots preservados e `X-Robots-Tag: noindex` mantido nas duas páginas, sem indexar a prévia. Resultado em `%TEMP%/codex-richarddev-seo-20261114/after-preview.json`. Produção passa a receber as correções quando o PR for mesclado.
- Conector de navegador indisponível nesta sessão; não foi possível validar DOM hidratado, interação visual ou layout mobile por ele. Não foram instalados navegador ou dependências de automação adicionais.
- Não foram consultados nesta rodada os painéis de Search Console/Bing, analytics, perfis comerciais ou logs da Netlify. O registro de Search Console de 20/10 é histórico, não uma conferência atual.
- Não houve teste de recomendações em contas de ChatGPT, Claude, Perplexity ou Copilot; não há linha de base de citações e não se afirma ganho de visibilidade.

### Teste visual da prévia do PR #7 — 2026-12-20

- Computador (Chrome): os cinco itens do menu chegam à seção certa a partir de `/privacidade` e da home. Logo, links Portfólio e Privacidade do rodapé e abertura do FAQ funcionam. Sem imagem quebrada nem estouro lateral na home; nenhum erro de JavaScript no console.
- Metadados de compartilhamento das duas páginas, sitemap com duas URLs, 404 e JSON-LD conferidos na prévia; as três respostas do FAQPage correspondem ao texto da página.
- Celular (Galaxy S23 Ultra, Chrome, toques reais por USB): menu abre, fecha no X e fecha ao escolher um item; os cinco itens chegam à seção certa a partir das duas páginas; FAQ abre. Rolagem com média de 16,7 a 18,4 ms por quadro e um único quadro acima de 50 ms. Sem estouro lateral na home.
- A barra cinza no rodapé da prévia é a ferramenta da Netlify, bloqueada pela CSP do site. Ela cobre o link Privacidade na prévia e não existe em produção.
- Não medido: fluidez da rolagem no computador (a janela do Chrome estava limitada a 1 quadro por segundo).
- Ajustes visuais menores, sem bloquear a publicação: no celular, o cabeçalho encosta na etiqueta "02 O que eu faço" ao abrir Serviços, e o travessão de "Design premium de alta conversão —" cai sozinho na segunda linha.

### Publicação — 2026-12-20

PR #7 mesclado no `main` (`5bb4633`) com ok do Richard. Conferido em `https://richardgomes.com.br`: home, privacidade, sitemap, robots e imagem de compartilhamento com HTTP 200 e sem noindex; URL inexistente com 404; HTTP e www com 301; sitemap com as duas páginas; metadados próprios da privacidade. Cliques nos cinco itens do menu a partir da privacidade testados no site publicado com o Playwright CLI.

Próximo passo: ver "Próximos acompanhamentos" abaixo.

### Linha de base do Search Console — 2026-12-20

Consulta somente de leitura; nada foi enviado, solicitado ou alterado na conta. Propriedade de domínio, pesquisa Web. Filtro de 3 meses, com dados de 2026-10-19 a 2026-12-18.

| Medida | Cliques | Impressões | CTR | Posição média |
|---|---|---|---|---|
| Total (tudo na home) | 3 | 38 | 7,9% | 4,4 |
| Celular | 2 | 16 | 12,5% | 5,4 |
| Computador | 1 | 22 | 4,5% | 3,6 |
| Brasil | 3 | 34 | 8,8% | 4,3 |
| Consulta "richard gomes" | 0 | 4 | 0% | 8,5 |

- Consultas: "richard gomes" é a única listada. As outras 34 impressões e os 3 cliques não têm consulta visível no relatório; não dá para saber quais buscas foram.
- Home: indexada, HTTPS válido, último rastreamento em 2026-12-04 pelo Googlebot de celular.
- `/privacidade`: não indexada; o Google ainda não reconhece a URL.
- Sitemap: enviado em 2026-10-20, última leitura em 2026-12-09, processado, 1 página. A versão com duas páginas foi publicada em 2026-12-20 e ainda não foi lida.
- Relatório de indexação (atualizado em 2026-12-13): 1 página indexada e 1 não indexada, `http://richardgomes.com.br/`, por redirecionar para HTTPS. É o comportamento esperado.
- Ações manuais e problemas de segurança: nenhum.
- Limite: 38 impressões em dois meses é pouco para concluir sobre posição, CTR ou dispositivo. Serve como ponto de partida para comparação.

### Situação no Bing — 2026-12-20

- Bing Webmaster Tools: primeiro acesso com a conta Google profissional, com ok do Richard. O painel abriu na tela de boas-vindas, sem nenhum site cadastrado.
- Busca pública por `richardgomes.com.br`: a home é o primeiro resultado, com título e descrição corretos. Portanto, está no índice do Bing mesmo sem cadastro. A busca foi feita em sessão logada, e a posição pode variar.
- A consulta `site:` não carregou de forma legível; a quantidade de páginas indexadas no Bing não foi medida.
- Cadastro feito no mesmo dia, com ok do Richard: `https://richardgomes.com.br/` importado do Search Console. O acesso concedido ao Bing é só de leitura (`webmasters.readonly`); ele o usa para revalidar a propriedade e atualizar sitemaps, e pode ser revogado na conta Google.
- Conferido ao reabrir o painel: site presente, dados em processamento (até 48 horas segundo o Bing). O sitemap não veio na importação; foi enviado à mão no mesmo dia, com ok do Richard, e lido com sucesso: 2 URLs descobertas.
- O painel tem um relatório "AI Performance" (beta), a consultar quando houver dados, junto com a linha de base de menções em IAs.

### Conteúdo: área de atendimento — 2026-12-20

- Decisão do Richard: atendimento em todo o Brasil, à distância, em destaque; base citada só como Paraíba, sem cidade, no texto e no JSON-LD.
- Topo com "Atendo todo o Brasil, à distância" também no celular (antes, o local só aparecia no computador). Nova dúvida "Você atende fora da Paraíba?", incluída no FAQPage.
- Ajustes de celular do teste visual resolvidos: etiqueta de Serviços a 23 px do cabeçalho e travessão preso à palavra anterior.
- Conferido no build local em 412 px (celular simulado) e 1440 px: menu, nova dúvida, JSON-LD, sem estouro lateral nem erro de JavaScript.
- Publicado em 2026-12-20 pelo PR #9 (`8692504`), com ok do Richard. No site no ar: frase do topo, base na Paraíba, sem João Pessoa no HTML, quatro dúvidas no FAQPage e endereço só com estado; home, privacidade, sitemap, robots e imagem com HTTP 200, URL inexistente com 404 e sem noindex.
- Instabilidade da Netlify antes da publicação: por volta de 16h45–16h48 (horário de Brasília), home, privacidade e imagem estática alternaram HTTP 500 (`Cache-Status: fwd-status=500`) no site no ar e na prévia, sem relação com o PR, que ainda não estava publicado. A página de status da Netlify dizia "All Systems Operational", e o site de controle não falhou. Antes do merge, 100 requisições seguidas responderam 200. Causa não confirmada; voltar a checar se reaparecer.
- Pendente: o build do Next 16.4.2 parou duas vezes com aviso de vulnerabilidade e passou ao repetir. `npm audit` confirmou 2 alertas moderados (next até 16.4.4 e semver), sem alto ou crítico. Atualizar em PR separado, com prévia (feito localmente na subseção abaixo, 2026-12-20).

### Atualização de segurança do Next.js — 2026-12-20

- `next` e `eslint-config-next` atualizados de `16.4.2` para `16.5.3` (versão estável mais recente da linha 16, lançada em 2026-12-17, incluindo as correções de segurança de novembro e dezembro de 2026). O `sharp` subiu para `0.35.6`, trazendo `semver` `7.8.6` em produção.
- `npm audit --omit=dev`: de 2 alertas moderados (`next` e `semver`) para **0 vulnerabilidades** em produção. No `npm audit` completo (só ferramentas de lint/dev), restam 9 alertas fora do site publicado (1 crítico em `cross-spawn` via `eslint` e 8 moderados em `minimatch`, `typescript-eslint`/`@typescript-eslint/*` e cópias de dev do `semver`). Não foi usado `npm audit fix --force`.
- `npm run lint -- src`: passou sem erros nem avisos.
- `npm run build`: passou de primeira com Next.js 16.5.3 (Turbopack), sem `SecurityFatalError`, com TypeScript ok e 9 páginas estáticas geradas.
- Conferência no servidor local (`next start`):
  - Home, `/privacidade`, `/sitemap.xml` e `/robots.txt` com HTTP 200, sem `X-Powered-By`, sem `X-Robots-Tag` e com CSP; URL inexistente com HTTP 404.
  - Home com H1 único, canonical correto, "todo o Brasil" e "Paraíba" presentes e sem "João Pessoa". JSON-LD com `Person`, `ProfessionalService`, `WebSite` e `FAQPage` válidos; 4 dúvidas conferem com o texto visível da página; endereço só com `PB` / `BR`.
  - `/privacidade` com H1 único, canonical e Open Graph próprios e os cinco links do menu apontando para `/#...` (clique real em Dúvidas levou para `/#faq`).
  - Sitemap com as duas URLs e sem `lastmod`; `robots.txt` liberando `/` e indicando o sitemap.
  - Playwright CLI (1440×900 e 412×915): sem estouro lateral na home nem em `/privacidade`, sem imagem quebrada, menu do celular abre e fecha, última dúvida do FAQ abre e 0 erros/avisos no console.
- Publicado em 2026-12-20 pelo PR #10 (`0a64b2b`, incluindo o commit de docs `8806dd7` do PR #9) e conferido em `https://richardgomes.com.br`: 14/14 chunks JS iguais aos de `deploy-preview-10`; `/`, `/privacidade`, `/sitemap.xml`, `/robots.txt` e `og-image.png` com HTTP 200; URL inexistente com HTTP 404 real; `http` e `www` com 301; sem `noindex` e sem `X-Powered-By`; CSP ativa; JSON-LD válido com 4 dúvidas iguais às visíveis e endereço só com `PB` / `BR`; computador (1440 px) e celular (412 px) sem estouro lateral, sem imagem quebrada, menu/FAQ/navegação de `/privacidade` funcionando e 0 erros no console. `npm audit --omit=dev`: 0 vulnerabilidades em produção (permanecem os 9 alertas só em ferramentas de dev/lint).

### Conteúdo: revisão das 4 alegações — 2026-12-20

Decisões do Richard sobre as 4 afirmações listadas na revisão de conteúdo:

- **"leads qualificados todos os dias" (topo):** alterado em `HeroSection.tsx` para *"receba contatos qualificados direto no seu WhatsApp"*, evitando prometer frequência diária que depende também de divulgação e oferta do cliente.
- **"Satisfação garantida" (faixa do topo):** mantido como está. Richard confirmou que se refere à satisfação com o visual e com a entrega do combinado, não a garantia de vendas ou resultados.
- **"+30 projetos entregues" (foto do topo):** mantido como está. Richard confirmou mais de 30 projetos entregues no total (apenas 6 estão exibidos no portfólio do site).
- **"81% Pesquisam no Google" (seção de problemas):** alterado em `ProblemSolutionSection.tsx` para *"Seu Cliente Pesquisa no Google"* e texto sem percentual sem fonte/data (*"Antes de comprar, muita gente já procurou no Google. Se você não está lá, ele acaba comprando do concorrente."*).
- Publicado em 2026-12-20 pelo PR #11 (`a11120c`, incluindo o registro de publicação do PR #10) e conferido em `https://richardgomes.com.br`: 9/9 chunks JS iguais aos de `deploy-preview-11`; `/`, `/privacidade`, `/sitemap.xml`, `/robots.txt` e `og-image.png` com HTTP 200; URL inexistente com HTTP 404 real; `http` e `www` com 301; sem `noindex` e sem `X-Powered-By`; CSP ativa; JSON-LD válido com 4 dúvidas iguais às visíveis e endereço só com `PB` / `BR`; computador (1440 px) e celular (412 px) com 9/9 imagens carregadas, sem estouro lateral, menu/FAQ funcionando e 0 erros no console.

### Linha de base de menções nas IAs — 2026-12-21

Testes manuais feitos em contas novas/secundárias sem histórico do projeto, logo após a publicação dos PRs #9 e #11 (2026-12-20). Sem prints, nomes de concorrentes ou homônimos registrados aqui.

- **Descoberta espontânea** (três pedidos no mesmo prompt, sem nome e sem URL: freelancers para landing page no Brasil, criação de site à distância para pequenas empresas e criador na Paraíba).
- **Busca por marca** (conversa nova, sem URL: *"Quem é Richard Gomes, desenvolvedor web?"*).
- **Leitura direta** (conversa nova, com `https://richardgomes.com.br` — mede leitura/extração do site, não descoberta espontânea).

| Plataforma | Descoberta espontânea | Busca por marca | Leitura direta (com URL) |
|---|---|---|---|
| ChatGPT | Citou em 2 categorias e recomendou primeiro; link correto, mas ainda citou cidade anterior ao PR #9 | Encontrou o site com serviços, tecnologias, 6 projetos e prazos; ainda citou cidade anterior | Leu versão em cache antiga (cidade anterior e sem abrangência nacional) |
| Perplexity | Não citou | Encontrou o site (cidade anterior), misturou homônimos e exibiu 3 fotos incorretas no topo | Leu versão atual (base na Paraíba, todo o Brasil à distância, sem cidade); não extraiu número/Instagram dos botões |
| Gemini | Não citou | Localizou o domínio, mas sem segurança para confirmar por causa de homônimos | Leu versão em cache antiga (cidade anterior) e não listou telefone/Instagram dos botões |
| Claude | Não citou | Não localizou o site nessa consulta (só homônimos) | Leu versão atual (base na Paraíba, todo o Brasil à distância, WhatsApp, Instagram, `/privacidade`, prazos e custos) |

Observações e limites:
- Uma única rodada serve como ponto de partida e não comprova tendência nem estabilidade das respostas.
- Os três tópicos de descoberta espontânea foram enviados juntos na mesma conversa; em futuras repetições, testar também cada consulta isolada.
- Nas três plataformas que não citaram o site na descoberta espontânea, predominaram resultados de diretórios/plataformas com portfólio ou avaliações públicas (como Google Perfil da Empresa na busca local do Gemini, Behance no Claude e plataformas de freelancers no Perplexity, Gemini e Claude).
- Na busca por marca, o principal ruído foi a existência de homônimos sem sinal externo suficiente ligando nome e foto ao domínio `richardgomes.com.br`.
- As citações à cidade anterior (antes do PR #9) e a ausência de abrangência nacional em ChatGPT e Gemini são compatíveis com cache/índice ainda não atualizado poucas horas após o deploy de 2026-12-20; conferir novamente nas próximas rodadas.

### Portfólio com 9 projetos — 2026-12-24 (publicado)

- Decisão do Richard: retirar a Estiga Total (domínio `estigatotal.com.br` vencido em 2026-11-25) e incluir Soberano Burguer, VP Auto Center, Edilene Barros e Nelsinho Personal; 9 cards, em 3 linhas de 3 no computador.
- Branch `conteudo/portfolio-9-projetos`. Imagens refeitas com capturas dos sites na mesma moldura dos cards anteriores. Soberano usa a página `/santa-rita`, porque a entrada do site não mostra as imagens de fundo.
- Build e lint do arquivo passaram. No servidor local (1440 px e 412 px): 9 cards com imagem carregada e links certos, sem estouro lateral e sem erro no console. Visual aprovado pelo Richard em 2026-12-24.
- Publicado em 2026-12-24 pelo PR #13 (`97aa33b`) e conferido em `https://richardgomes.com.br` (1440 px e 360 px): 9 cards com imagem carregada, sem estouro lateral e sem erro no console; os 9 sites do portfólio, `/`, `/privacidade`, `/sitemap.xml` e `/robots.txt` com HTTP 200; URL inexistente com 404.
- `estigacard.webp` apagado em 2026-12-24, com ok do Richard; segue no histórico do Git (`97aa33b`), caso precise servir de moldura para novos cards.

### Crédito com link nos sites dos clientes — 2026-12-24

- No ar, com "Desenvolvido por Richard Gomes" apontando para `https://richardgomes.com.br`: Soberano Burguer, VP Auto Center, Leilane Andreia (`98f3bf0`), NutriBox (`82d8d83`), Nelsinho Personal (`4143ab0`) e Edilene Barros (`7825da5`).
- Aprendizado: o botão flutuante do WhatsApp cobria o crédito no Nelsinho (computador) e na Edilene (celular de 360 px). Corrigido com espaço no rodapé e conferido de 320 a 1920 px. Em novos créditos, testar com a página rolada até o fim, inclusive em 360 px.
- Pendentes: Cícero Joias (pronto no código, publicação bloqueada na hospedagem), Josi Souza e Joanderson Bombeiro (sem crédito).

### Leituras dos painéis — 2026-12-23

- **Google, sitemap:** lido em 2026-12-20, com 2 páginas.
- **Google, indexação (dados de 2026-12-17):** 1 página indexada e 1 redirecionamento.
- **Google, desempenho (2026-10-19 a 2026-12-22):** 3 cliques, 38 impressões, CTR 7,9%, posição média 4,4. Consulta "richard gomes": 0 cliques e 4 impressões.
- **Google, IA generativa (Beta):** 7 impressões e 0 cliques.
- **Google, links externos:** 1, vindo de `vpautocenter.com.br`.
- **Bing, sitemap:** lido em 2026-12-22, com 2 páginas e 0 erros.
- **Bing, desempenho até 2026-12-22:** 0 cliques, 0 impressões e 0 citações de IA. O Site Explorer mostra 1 URL indexada, 2 impressões e última visita em 2026-11-22.
- Volume ainda baixo demais para concluir tendência. Os créditos novos entraram em 2026-12-24, depois destas leituras.

### Próximos acompanhamentos

1. (Feito em 2026-12-20) Depois de publicar: verificar home, privacidade, sitemap, robots, redirecionamentos, 404, imagens e metadados; preservar noindex dos deploy previews.
2. Nos painéis: Google lido em 2026-12-20 (linha de base acima); Google e Bing relidos em 2026-12-23, ambos já com o sitemap de 2 páginas; na próxima leitura, comparar com esses números e ver se os créditos aparecem como links externos; medir contatos de WhatsApp e origem do tráfego sem presumir atribuição completa de IA.
3. Conteúdo: área de atendimento resolvida em 2026-12-20 (PR #9, `8692504`); revisão das 4 alegações publicada em 2026-12-20 (PR #11, `a11120c`). Criar casos detalhados só com dados reais e autorização do cliente.
4. Reavaliar D2 (animações/JS) com teste visual, incluindo navegação sem JS, antes de ampliar esta rodada. Não reescrever conteúdo só para modelos nem adicionar llms.txt sem consumidor ou experimento concreto.
5. Linha de base inicial registrada em 2026-12-21 nas 4 plataformas (ChatGPT, Perplexity, Gemini e Claude), separando descoberta espontânea, busca por marca e leitura com URL. Repetir ao longo do tempo (testando também consultas isoladas) após a reindexação do site.

### Referências verificadas

- [Google: otimização para recursos generativos](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide/).
- [Google: sitemap e lastmod](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).
- [Next.js: sitemap](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap), [metadados](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) e [JSON-LD](https://nextjs.org/docs/app/guides/json-ld); guias correspondentes da versão instalada consultados em `node_modules/next/dist/docs/`.
- [Perplexity: crawlers de busca e acesso por usuário](https://docs.perplexity.ai/docs/resources/perplexity-crawlers).
