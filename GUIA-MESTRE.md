# Guia Mestre — Estrutura de Página de Vendas de Alta Conversão

> **Arquivos-base de referência:** `index.html` e `desafio-typ/index.html` (*Desafio Copia e Cola* — Paleta Utmify)  
> **Objetivo:** Documentar integralmente a arquitetura atual, o sistema visual, as regras de CRO, a responsividade validada, performance/acessibilidade e o processo de clonagem para criar novas páginas de vendas rapidamente sem perder qualidade nem repetir erros.

---

## 1. Visão Geral da Arquitetura

Esta estrutura foi desenhada como **HTML Single-File** (`index.html` e `desafio-typ/index.html` contendo CSS, HTML e JS integrados, sem dependência de frameworks ou etapa de build) para permitir:
- Carregamento instantâneo (fundamental para tráfego pago mobile).
- Hospedagem gratuita e simples via **GitHub + Vercel**.
- Edição rápida por humanos ou agentes de IA.

### Inventário de Arquivos do Projeto
| Arquivo | Onde é usado | Especificação atual / recomendada |
| :--- | :--- | :--- |
| `index.html` | Página de vendas principal (*Desafio Copia e Cola*) | HTML5 (`<main>` + `<footer>` + modais) + CSS3 + JS vanilla |
| `desafio-typ/index.html` | Página de obrigado pós-compra (Grupo VIP) | Dobra única centralizada (`noindex, nofollow`), mesma identidade visual |
| `workshop/index.html` + `workshop/author.webp` | Página de vendas v1 do Workshop Ao Vivo (5 seções) | Pasta 100% autocontida (pronta para virar a raiz no futuro), seguindo o Design System v1.0 |
| `design-system/index.html` + `design-system/author.webp` | Manual de Identidade Visual & Design System v1.0 | Tokens, paleta, tipografia, logotipos SVG, social media e área de membros (`design-system/png/` ignorada no Git) |
| `summary-mockup.webp` | Seção 01 (Hero), Seção 13 (Oferta) e `og:image` | `960×448` (`~54 KB`, alvo `< 100 KB`), WebP com `<link rel="preload">` no `<head>` |
| `utmify.jpeg` | Seção 04 (Prova Real — Print Utmify) | `987×1280` (`~46 KB`). *Nota: mantido em `.jpeg` temporariamente até troca por print mais recente — converter para `.webp` na próxima atualização.* |
| `pilar1.svg`, `pilar2.svg`, `pilar3.svg` | Seção 09 (As 3 Etapas / Pilares) | `560×350` (`16:10`, `6–7,4 KB`). **Embutidos como `<svg>` inline em `index.html`** (para herdar `Space Grotesk`/`Plus Jakarta Sans` e microanimações); arquivos `.svg` mantidos sincronizados na raiz como fonte vetorial. |
| `kaique-giongo-logo-dark.svg` | Rodapé de `index.html` e `workshop/index.html` | `0,9 KB`. **Embutida como `<svg class="footer-logo">` inline** (`viewBox="0 0 338 96"`); arquivo `.svg` mantido na raiz como fonte vetorial. |
| `favicon.png` | Uso externo (checkout, perfil, WhatsApp) | `512×512` (`1:1`, `6,2 KB`), quadrado cheio `#005ae3` |
| `zuck_laughing.webp` | Seção 08 (Comparação / Quebra de objeção) | `600×600` (`~28 KB`, alvo `< 35 KB`), WebP otimizado |
| `author.webp` | Seção 11 (Autor / Produtor) | `500×500` (`~32 KB`, alvo `< 35 KB`), WebP otimizado (circular `186×186px` no tablet/desktop) |
| `.gitignore` | Controle de versão | Ignora `_referencia/`, `design-system/png/`, `.DS_Store` e `Thumbs.db` |

> **Atenção de deploy:** na Vercel, arquivos versionados na raiz ficam acessíveis via URL pública (incluindo este `GUIA-MESTRE.md`). Caso não queira expor a documentação no domínio final, mova-a para fora do repositório publicado ou bloqueie a rota via `vercel.json`.

---

## 2. Mapa das Seções e Ritmo Visual (11 Seções + Rodapé)

A página combina **Dark Navy (`.sec-dark-bg`)** e **Branco Puro (`.sec-light-bg`)** (com variação **Azul-Gelo `.sec-tint-bg`** na Seção 05 para separar visualmente da Seção 04). As transições usam **4 faixas de ticker estratégicas (`.ticker-wrap`)** e **divisórias luminosas finas (`.section-beam-divider`)** nas demais — **sem divisória entre o FAQ (`#sec-14`) e o Rodapé (`<footer>`)**.

| Ordem | ID / Elemento | Fundo | Divisória abaixo | Função na Conversão | Classe do CTA |
| :---: | :--- | :---: | :---: | :--- | :---: |
| Topo | `.scroll-progress-track` + `.hero-top-accent` | Gradiente (`4px`) | — | Linha luminosa fixa no hero (`4px`); barra de progresso (`4px`) aparece ao rolar (`scrollY > 4`) | — |
| 01 | `#sec-01` — Hero (Venda Imediata) | Escuro | **Ticker 01** | Promessa + Mockup flutuante + Subheadline + CTA + 3 bullets | `.cta-green` |
| 02 | `#sec-02` — Demonstrativo (VSL) | **Branco** | Beam divider | Quebra de crença + vídeo Wistia `16:9` em moldura MacBook escura (`Desafio Copia e Cola`) | `.cta-green` |
| 03 | `#sec-03` — O que você recebe | Escuro | Beam divider | 3 entregáveis principais em cards com ícone + 3 bullets cada (`Low Ticket do Mês`, Aulas, Grupo VIP) | `.cta-electric` |
| 04 | `#sec-04` — Prova Real (Utmify) | **Branco** | **Ticker 02** | Print real da Utmify (`utmify.jpeg`) em moldura vertical + reforço de que é essa oferta do mês atual | `.cta-green` |
| 05 | `#sec-05` — Por que concursos | **Azul-Gelo** (`.sec-tint-bg`) | Beam divider | Grid `3×2` (desktop) / `2×3` (tablet) com 6 cards escuros defendendo o nicho | `.cta-green` |
| 06 | `#sec-08` — Comparação (Zuck) | Escuro | **Ticker 03** | Contraste de custo/valor (`R$ 5.000` vs `R$ 10,00`), chips de entrega e humor | `.cta-electric` |
| 07 | `#sec-09` — As 3 Etapas | **Branco** | Beam divider | 3 etapas visuais com SVGs inline animados, barras de progresso animadas e setas conectoras no desktop | `.cta-green` |
| 08 | `#sec-11` — Quem está por trás | Escuro | Beam divider | Prova de autoridade real do produtor (foto + selo verificado + shortbio + pílulas no tablet/desktop) | `.cta-electric` |
| 09 | `#sec-12` — Garantia | **Branco** | **Ticker 04** | Remoção de risco com selo vetorial animado (`30 dias` incondicionais) | `.cta-green` |
| 10 | `#sec-13` — Resumo Final da Oferta (`#checkout`) | Escuro | Beam divider | Card com feixe orbital (`@property --beam-angle`), empilhamento (`R$ 794,00` → `R$ 10,00`) e CTA contrastante | `.cta-electric` |
| 11 | `#sec-14` — Perguntas Frequentes | **Branco** | *(nenhuma)* | Accordion (`grid-template-rows: 0fr → 1fr`) matando as 8 objeções mais frequentes | `.cta-green` |
| Rodapé | `<footer>` + Modais Legais | Escuro (`#03050e`) | — | Logo SVG inline (`kaique-giongo-logo-dark.svg`), selos de pagamento, Privacidade/Termos (modais) e aviso legal enxuto | — |

> **Regra de estrutura:** Se alguma seção for adicionada ou removida, ajuste as classes `.sec-dark-bg`, `.sec-light-bg` e `.sec-tint-bg` (além dos tickers) para nunca colar duas seções visualmente idênticas sem separação clara.

---

## 3. Sistema de Cores (Identidade Utmify + 2 Paletas de CTA)

### 3.1 Variáveis Principais (`:root`)
- **Marca (Estruturas, Tickers, Divisórias, Destaques):**
  - `--primary`: `#005ae3`
  - `--primary-bright`: `#4da3ff`
  - `--primary-light`: `#7abaff`
  - `--accent-cyan`: `#00cfe8`
  - `--success`: `#28c76f` · `--success-bright`: `#4ade80`
  - `--gradient-brand-bar`: `linear-gradient(135deg, #003594 0%, #005ae3 50%, #003ea8 100%)`
- **Destaques de Texto (`.txt-highlight`) — Regra de Contraste:**
  - Sobre fundo **escuro**: `--gradient-principal: linear-gradient(90deg, #4da3ff 0%, #00cfe8 100%)`
  - Sobre fundo **claro** (`.sec-light-bg`): `--gradient-principal-light: linear-gradient(90deg, #003ea8 0%, #005ae3 55%, #0088cc 100%)`
- **Fundos e Textos:**
  - Escuro: `--bg-dark: #040712`, `--bg-brand-6: #070d24`, `--bg-brand-8: #0b132e`, `--bg-brand-10: #131d3b`, `--card-dark-surface: linear-gradient(165deg, rgba(17, 27, 56, 0.86) 0%, rgba(8, 14, 34, 0.94) 100%)`
  - Claro: `--bg-light: #ffffff`, `--bg-light-soft: #f5f9ff`, `.sec-tint-bg: linear-gradient(180deg, #e7effd 0%, #f1f6ff 52%, #e7effd 100%)`
  - Textos: `--text-white: #ffffff`, `--text-muted: #cdd6e6`, `--text-dark: #060d24`, `--text-dark-muted: #334155`
- **Semântica de Preço (Seção 13):**
  - Preço riscado (`.summary-price-old` / `.summary-old-strike`): `#ff6b6b`
  - Preço final (`--success` em gradiente `#86efac → #28c76f → #16a34a`) e `Incluso`: `#4ade80`

### 3.2 Sistema Coeso de 2 Paletas nos Botões CTA
Todos os botões usam altura `70px` (mobile) / `80px` (tablet+), sombra pulsante dedicada, seta animada (`.cta-arrow`) e feixe `ctaSheen`:
1. **`.cta-green` (`#0c783b → #16a34a → #0a6833`)** — Assinatura dominante de conversão: usada no **Hero (`#sec-01`)** e em **todas as seções claras** (`#sec-02`, `#sec-04`, `#sec-05`, `#sec-09`, `#sec-12`, `#sec-14`), além do CTA da página de obrigado (`desafio-typ/index.html`).
2. **`.cta-electric` (`#003ea8 → #005ae3 → #008cd6`)** — Contraste sofisticado sobre seções escuras: usada em **todas as seções escuras abaixo do Hero** (`#sec-03`, `#sec-08`, `#sec-11`, `#sec-13`). Na Oferta Final (`#sec-13`), evita competir com o preço verde `R$ 10,00`.

---

## 4. Sistema Tipográfico e Micro-Estilos

- **Headlines (`h1, h2, h3`):** `Space Grotesk` (`700–800`), `line-height: 1.18`, `letter-spacing: -0.025em`, `word-spacing: normal`.
- **Corpo (`p, li, label`):** `Plus Jakarta Sans` (`400–800`), `font-size: 17.5px`, `line-height: 1.48`, `letter-spacing: -0.005em`.
- **Linha luminosa superior (`.hero-top-accent`) e barra de progresso (`.scroll-progress-track`):** ambas com **`4px`** de altura; a barra de progresso inicia com `opacity: 0` no topo (`scrollY <= 4`) para não escurecer a `.hero-top-accent` e aparece suavemente ao rolar.
- **Palavra circulada (`.circled-word`):** padding/inset proporcionais em `em` (`border: 2.5px solid #00cfe8`). Quando seguida imediatamente por vírgula (como no `<h1>`), aplicar `.circled-has-comma` (`margin-right: 0.16em`) para a vírgula não tocar o contorno oval.
- **Sublinhado orgânico (`.txt-underline`):** curva SVG inline em `#00cfe8` (fundo escuro) e `#005ae3` (fundo claro), alternando ritmo com `.circled-word` e `.txt-highlight`.
- **Faixa destacada do Hero (`.hero-highlight-pill`):** gradiente `#4da3ff → #00cfe8`, texto `#040712`, borda translúcida e brilho suave (`border-radius: 8px` mobile / `10px` desktop).
- **Cards escuros (`.spotlight-card`):** linha especular superior (`::before`) + spotlight radial que segue o cursor no desktop (ignorado quando `pointer: coarse`).
- **Feixe orbital (`.summary-card-shell` e `.typ-card-shell`):** borda de `2px` com `conic-gradient` animado via `@property --beam-angle`.

> **O que NUNCA fazer:** Não use `word-spacing` negativo nem `line-height` apertado (`< 1.4`) em parágrafos de leitura.

---

## 5. Responsividade Blindada (3 Breakpoints)

A página é **Mobile-First**, planejada para `360×640`, `390×844`, `768×1024`, `1024×768` e `1440×900`.

### 5.1 Mobile (`< 768px`)
- **Meta:** Hero inteiro (headline + mockup + subheadline + CTA + 3 bullets) limpo e focado acima da dobra.
- **Ordem no Hero (`#sec-01`) via CSS `order`:**  
  `1` Headline (`23px`) → `2` Mockup (`max-width: 440px`, `aspect-ratio: 960 / 448`) → `3` Subheadline (`15.5px`) → `4` CTA (`70px`) → `5` 3 Bullets (`flex-wrap: wrap` + `clamp`).
- **Ordem na Prova Real (`#sec-04`) via CSS `order`:**  
  `1` Eyebrow (`Produto Real Rodando Hoje`) → `2` Headline → `3` Divider → `4` Print Utmify (`max-width: 336px`) → `5` Parágrafo → `6` CTA.
- **Destaque único no scroll:** `initMobileBenefitFocus()` destaca 1 `.benefit-card` por vez (`.mobile-active`) abaixo de `768px`.

### 5.2 Tablet (`768px` a `1023px`)
- Largura padrão centralizada em `max-width: 700px` (`#sec-11` em `740px`).
- Vídeo Wistia (`#demo-print`) em `max-width: 680px`; print Utmify (`.proof-phone-stage`) em `max-width: 365px`.
- Seção 05 (`.benefits-grid`) em **2 colunas** (`repeat(2, 1fr)`).
- Seção 11 (`.author-card`) em layout horizontal com foto circular `186×186px` e `.author-stats` visível (`display: flex`).
- Seção 13 (`.summary-card`) permanece em 1 coluna interna para as linhas de preço não quebrarem.

### 5.3 Desktop (`>= 1024px`)
- `#sec-01` Hero 2 colunas (`1200px`, `gap: 56px`)
- `#sec-02` Vídeo (esquerda) + Texto (direita) (`1160px`, `gap: 56px`)
- `#sec-03` Grid `3×1` (`1080px`, `gap: 24px`)
- `#sec-04` Texto (esquerda) + Print Utmify (direita, `max-width: 360px`) (`1100px`, `gap: 56px`)
- `#sec-05` Grid `3×2` (`1020px`, `gap: 24px`)
- `#sec-08` Comparação Zuck 2 colunas (`1100px`, `gap: 56px`)
- `#sec-09` Grid `3×1` (`1200px`, `gap: 32px`) com setas conectoras centralizadas no vão exato:  
  `left: calc((100% - 64px) / 3 + 16px)` e `left: calc(100% - (100% - 64px) / 3 - 16px)`
- `#sec-11` Autor (`820px`)
- `#sec-13` Resumo em CSS Grid 2 colunas (`920px`, `column-gap: 40px`, áreas `mockup/price | list / cta`)
- `#sec-14` FAQ (`820px`)
- **Trava anti-estouro obrigatória:** todo card dentro de CSS Grid (`.wyg-card`, `.benefit-card`, `.bonus-card`) **deve** ter `min-width: 0;`.

---

## 6. Regras de Copywriting, Nomenclatura e CRO

1. **Nomenclatura padronizada:** usar sempre **`Low Ticket do Mês`** (nunca `"Produto Campeão"` ou `"Produto do Mês"`), **`Grupo VIP no WhatsApp`** e assinatura **`Kaique Giongo · Low Ticket de Concursos`**.
2. **Textos dos 11 Botões CTA:**
   - **Cada botão tem um texto único**, conectado ao argumento da seção (`<= 29 caracteres`, incluindo seta `→`).
   - **2ª linha (`.cta-sub-text`):** usar **`Apenas R$ [PREÇO] · Acesso Vitalício`**. Quando o preço já aparecer na 1ª linha, evitar repetição usando **`Pagamento Único · Acesso Vitalício`** (ou **`Oferta de [Mês/AA] · Acesso Vitalício`** na `#sec-04`).
3. **Simetria de Cards e Copy Curta:**
   - Seção 03 (`.wyg-desc`): `~61–65 caracteres` (2 linhas limpas no desktop) + bullets curtos de 1 linha.
   - Seção 05 (`.benefit-desc`): `~69–86 caracteres` (equilibrados no grid `3×2` e `2×3`).
   - Seção 09 (`.bonus-desc`): `~128–136 caracteres` (4 linhas equilibradas no grid `3×1`).
   - Seção 11 (`.author-bio`): **2 frases diretas** (`~160–180 caracteres`), foco em operação real.
4. **Datas dinâmicas (Mês/Ano):** usar `<span class="js-current-month-year">Mês/AA</span>` e `<span class="js-current-year">AAAA</span>` (calculados via `Intl.DateTimeFormat` em `America/Sao_Paulo`), mantendo o fallback HTML atualizado.
5. **Seção 02 (Vídeo / VSL):** player real Wistia (`media-id`) em moldura MacBook escura com pílula central discreta (`Desafio Copia e Cola`). Nunca usar botão Play falso.
6. **Seção 04 (Prova Real — Utmify):** copy enxuta e **sem valores `R$` hardcoded no texto** nem corte de `aspect-ratio` na imagem — assim, ao trocar o print `utmify.jpeg` no mês seguinte, basta substituir o arquivo mantendo o mesmo nome.
7. **Seção 13 (Resumo da Oferta):**
   - **6 itens principais** com preços individuais riscados (`.summary-price-old`) somando exatamente o valor âncora: `197 + 97 + 67 + 47 + 89 + 297 = R$ 794,00` (`De R$ 794,00 por apenas: R$ 10,00`).
   - **2 itens complementares** com `Incluso` em verde (`.summary-price-inc`): *Acesso Vitalício e Imediato* e *Atualizado Mensalmente*.
   - Selos de pagamento (`Cartão de Crédito` e `Pix Imediato`) exibidos no `<footer>`.
8. **Compliance (Meta Ads & CDC):**
   - Tratar valores (`R$ 50/dia`) e prazos (`2 a 3 dias`) como **referência de meta/implementação**, nunca garantia de ganho.
   - Não inventar bônus, mentoria ou suporte individual inexistentes.
   - Manter aviso legal no rodapé e os **modais reais de Política de Privacidade (LGPD) e Termos de Uso** com fade/scale, `aria-hidden` e retorno de foco no teclado.

---

## 7. Performance, UX Mobile e Acessibilidade

- **`theme-color`:** `<meta name="theme-color" content="#040712">` em `index.html` e `desafio-typ/index.html` para integrar a barra do navegador mobile ao fundo escuro.
- **Preload do LCP:** `<link rel="preload" as="image" href="./summary-mockup.webp" fetchpriority="high">` no `<head>` de `index.html` + `loading="eager" fetchpriority="high"` no `#hero-mockup`.
- **Pausa de animações fora da viewport:** `initViewportAnimationPause()` aplica `.anim-paused` (`animation-play-state: paused !important`) via `IntersectionObserver` (`rootMargin: "120px 0px"`) em `.cta-btn` (e sheen `::before`), `.ticker-wrap`, `.hero-mockup-stage`, `#sec-04`, `.guarantee-seal-wrap`, `.summary-card-shell` e `.pilar-svg`.
- **Proteção anti-seleção no mobile:**
  - Imagens e SVGs: `user-select: none`, `-webkit-touch-callout: none`, `draggable="false"` e `pointer-events: none` (exceto `#demo-print img` e `wistia-player img`).
  - Textos (**apenas no celular**): `@media (hover: none) and (pointer: coarse)` + `initMobileCopyGuard()` bloqueando `selectstart`, `copy`, `cut` e `contextmenu` (preservando `input`, `textarea`, `select`, `[contenteditable="true"]` e `wistia-player`). No desktop, seleção e cópia permanecem livres.
- **SVGs inline em `#sec-09`:** `pilar1/2/3` embutidos inline com IDs de gradiente prefixados (`p1*`, `p2*`, `p3*`), barras animadas (`.pilar-bar`), indicadores pulsantes (`.pilar-live-dot`) e radar giratório (`.pilar-radar-ring`). Barras `.bonus-progress-fill` animam `scaleX(0 → 1)` no scroll reveal.
- **FAQ e Modais acessíveis:** FAQ com `grid-template-rows: 0fr → 1fr`, `aria-expanded` e `aria-controls` ligados a `id="faq-answer-1..8"`. Landmark `<main>`, anéis `:focus-visible` (apenas teclado) e `@media (prefers-reduced-motion: reduce)`.
- **Página de Obrigado (`desafio-typ/index.html`):** dobra única `100dvh`, `noindex, nofollow`, link centralizado em `const WHATSAPP_GROUP_URL`, ano dinâmico, spotlight desktop, borda superior `4px` e mesma proteção anti-seleção mobile.

---

## 8. Protocolo de Otimização e Compressão de Imagens

> **REGRA DE IMAGENS:** Redimensionar as imagens para suas **escalas reais de exibição** e comprimir com **`sharp`** (**WebP em qualidade `82–84%`**; PNG indexado de 256 cores apenas se estritamente necessário). Apagar da pasta arquivos `.jpg`, `.jpeg` e `.png` que não estejam sendo referenciados no HTML.

### 8.1 Limites Máximos de Peso e Escala Real
| Elemento | Escala Real de Exibição | Formato Alvo | Peso Máximo Alvo |
| :--- | :--- | :--- | :--- |
| **Mockup Principal** (`#hero-mockup` / `#summary-mockup`) | `~800–960px` largura (`960×448`) | **WebP** (`q: 82–84`) | **< 100 KB** |
| **Print de Prova** (`#utmify-proof-img`) | `~720–990px` largura (exibido até `365px` @2x) | **WebP** (`q: 82–84`) | **< 60 KB** *(hoje `utmify.jpeg` com `46 KB`)* |
| **Foto do Autor** (`#author`) | `500×500px` | **WebP** (`q: 82–84`) | **< 35 KB** |
| **Criativo / Meme** (`.zuck-img`) | `600×600px` | **WebP** (`q: 82–84`) | **< 35 KB** |
| **Pilares / Etapas** (`#bonus1..3`) | Vetorial `560×350` (`16:10`) | **SVG inline** (+ `.svg` fonte) | **< 10 KB** cada |
| **Peso total das imagens** | — | **WebP + SVG** | **< 250–300 KB** |

### 8.2 Padrão HTML & `og:image`
- Declarar `width` e `height` intrínsecos, `loading="lazy"`, `decoding="async"` e `draggable="false"` nas imagens abaixo da dobra (no Hero: `loading="eager"` e `fetchpriority="high"`).
- Ao publicar no domínio definitivo, trocar `og:image` e `twitter:image` de caminho relativo (`./summary-mockup.webp`) para **URL absoluta `https://...`** (e, se algum scraper como WhatsApp falhar com WebP, usar um `1200×630` JPG/PNG dedicado).

```js
// Pipeline sharp (escala real + WebP 82-84%)
await sharp('origem.png')
  .resize({ width: 900, withoutEnlargement: true })
  .webp({ quality: 83, effort: 6 })
  .toFile('destino.webp');
```

---

## 9. Passo a Passo para Clonar para um Novo Produto

1. **Metadados (`<head>`):** Atualizar `<title>`, `meta[name="description"]`, `og:*` / `twitter:*` (URL absoluta no domínio final), `theme-color`, preload LCP e Favicon SVG.
2. **Trackeamento (`<head>`):** Inserir scripts da **Utmify (UTMs + Pixel)** e **Meta Pixel** em `index.html` e evento **Purchase** em `desafio-typ/index.html`.
3. **Links centralizados (`<script>`):** Atualizar `CHECKOUT_URL` em `index.html` e `WHATSAPP_GROUP_URL` em `desafio-typ/index.html`.
4. **Paleta (`:root`):** Se mudar a marca, ajustar variáveis mantendo contraste nas seções claras (`.sec-light-bg`) e as 2 paletas de CTA (`.cta-green` e `.cta-electric`).
5. **Ativos Visuais:** Substituir `summary-mockup.webp`, `utmify.jpeg` (preferencialmente `.webp`), `author.webp`, `zuck_laughing.webp` e atualizar os 3 SVGs inline de `#sec-09` (mantendo `pilar1..3.svg` sincronizados). Remover imagens não utilizadas.
6. **Vídeo Wistia (`#demo-print`):** Trocar o `media-id` na Seção 02 e o rótulo da `.video-frame-pill`.
7. **Textos:** Atualizar as 11 headlines, os 11 botões CTA (`<= 29 chars`), itens em `initTickers()`, os 6 itens riscados + soma âncora na Seção 13, prazo de garantia, FAQ, rodapé e modais legais.

---

## 10. Checklist de QA Pré-Publicação

- [ ] **Pendências de produção:**
  - [x] Link oficial do Grupo VIP no WhatsApp configurado em `desafio-typ/index.html` (HTML e `WHATSAPP_GROUP_URL`).
  - [x] Utmify Pixel (`index.html` e `desafio-typ/index.html`) e Utmify UTMs CartPanda (`index.html`, com proteção contra sobrescrita em `CHECKOUT_URL`).
  - [ ] Atualizar `og:image` / `twitter:image` para URL absoluta `https://...` no domínio final (`index.html` e `workshop/index.html`).
  - [ ] Trocar `utmify.jpeg` pelo print mais recente (idealmente com período visível, acentuação nativa e em `.webp`).
  - [ ] Preencher `WORKSHOP_CONFIG` (data, horário, preço, `checkoutUrl`) e scripts da Utmify em `workshop/index.html` antes de publicar o workshop.
- [ ] **Responsividade (`360×640`, `390×844`, `768×1024`, `1024×768`, `1440×900`):** 0 overflow horizontal, 11 CTAs sem corte, `#sec-04` proporcional, foto do autor circular `186×186px`, setas de `#sec-09` centralizadas.
- [ ] **UX & Performance:** Seleção/cópia bloqueada **apenas no celular** (livre no desktop), animações off-screen pausando, imagens otimizadas (`< 300 KB` total) com `width`/`height`, zero CSS morto e zero IDs duplicados.
- [ ] **Funcional & Copy:** `CHECKOUT_URL` correto, soma da Seção 13 fechando (`R$ 794,00`), nomenclatura `Low Ticket do Mês` consistente, vídeo tocando, FAQ suave (`aria-controls`), modais de Privacidade/Termos abrindo/fechando com `Esc`.

---

## 11. Prompt Pronto para Replicar com IA no Futuro

```text
Use index.html, desafio-typ/index.html e o GUIA-MESTRE.md desta pasta como estrutura base obrigatória para criar uma nova página de vendas (e página de obrigado) para o produto abaixo.

Regras obrigatórias:
1. Mantenha a arquitetura HTML single-file, o mapa das 11 seções + rodapé (com 4 tickers estratégicos e .section-beam-divider nas demais divisões), .hero-top-accent e .scroll-progress-track de 4px, os 3 breakpoints (<768px, 768–1023px, >=1024px) e min-width: 0 nos grids.
2. Mantenha .sec-dark-bg / .sec-light-bg (e .sec-tint-bg quando duas seções claras forem vizinhas), tipografia Space Grotesk + Plus Jakarta Sans (nunca usar word-spacing negativo nem line-height < 1.4 em parágrafos) e <meta name="theme-color">.
3. IMAGENS & SVGs: Redimensione e comprima imagens com sharp (WebP q: 82–84%, mockup < 100KB, print de prova < 60KB, fotos < 35KB, total < 300KB), use width/height explícitos, preload LCP no hero, loading="lazy" abaixo da dobra e apague originais não usados. Embuta os SVGs das 3 etapas inline (IDs prefixados) para herdar fontes e microanimações.
4. BOTÕES CTA: Use as 2 paletas coesas (.cta-green no Hero e seções claras; .cta-electric nas seções escuras abaixo do Hero), com 11 textos únicos (<= 29 caracteres). Na 2ª linha (.cta-sub-text), use "Apenas R$ [PREÇO] · Acesso Vitalício" (ou "Pagamento Único · Acesso Vitalício" / variação sem repetir o preço quando ele já estiver na 1ª linha).
5. SIMETRIA & COPY: Mantenha descrições equilibradas dentro de cada grid (#sec-03, #sec-05, #sec-09), shortbio do autor em 2 frases (#sec-11), nomenclatura consistente e datas dinâmicas (.js-current-month-year / .js-current-year em America/Sao_Paulo). Na #sec-04 (prova), não fixe valores R$ no HTML para facilitar a troca mensal do print.
6. SEÇÃO 13: Use 6 itens com preços riscados somando exatamente o valor âncora + itens "Incluso" em verde, sem duplicar selos que já estão no rodapé.
7. PERFORMANCE & ACESSIBILIDADE: Preserve initViewportAnimationPause (IntersectionObserver), bloqueio de seleção/cópia apenas no celular (hover: none e pointer: coarse), FAQ com grid-template-rows + aria-controls, modais legais com fade/scale e retorno de foco, <main>, :focus-visible e prefers-reduced-motion.
8. Respeite 100% as diretrizes de compliance (sem inventar bônus, suporte individual ou promessas de ganho garantido).

[COLE AQUI O BRIEFING DO NOVO PRODUTO, CORES, VÍDEO, IMAGENS, LINK DE CHECKOUT E LINK DO GRUPO VIP]
```
