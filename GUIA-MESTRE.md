# Guia Mestre — Estrutura de Página de Vendas de Alta Conversão

> **Arquivo-base de referência:** `index.html` (Estrutura *Desafio Copia e Cola* — Paleta Utmify)  
> **Objetivo:** Documentar integralmente a arquitetura, o sistema visual, as regras de CRO, a responsividade validada e o processo de clonagem para criar novas páginas de vendas rapidamente sem perder qualidade nem repetir erros.

---

## 1. Visão Geral da Arquitetura

Esta estrutura foi desenhada como **HTML Single-File** (`index.html` contendo CSS, HTML e JS integrados, sem dependência de frameworks ou etapa de build) para permitir:
- Carregamento instantâneo (fundamental para tráfego pago mobile).
- Hospedagem gratuita e simples via **GitHub + Vercel**.
- Edição rápida por humanos ou agentes de IA.

### Inventário de Arquivos do Projeto
| Arquivo | Onde é usado | Especificação recomendada |
| :--- | :--- | :--- |
| `index.html` | Página completa | HTML5 + CSS3 + JS vanilla |
| `summary-mockup.webp` | Seção 01 (Hero), Seção 13 (Oferta) e `og:image` | Proporção `4:3` ou `16:9` (`< 80 KB`), WebP de alta qualidade |
| `pilar1.svg`, `pilar2.svg`, `pilar3.svg` | Seção 09 (As 3 Etapas / Pilares) | Retangular `16:10` (`560×350`), SVG vetorial ultraleve (`< 6 KB`) |
| `zuck_laughing.webp` | Seção 08 (Comparação / Quebra de objeção) | Quadrado `1:1` (`< 30 KB`), WebP otimizado |
| `author.webp` | Seção 11 (Autor / Produtor) | Quadrado `1:1` (`< 35 KB`), WebP otimizado (redondo `180×180px` no tablet/desktop) |

---

## 2. Mapa das Seções e Ritmo Visual (Alternância Dark / White)

A página segue uma alternância rigorosa entre **Dark Navy (`.sec-dark-bg`)** e **Branco Puro (`.sec-light-bg`)**, separada por faixas de ticker (`.ticker-wrap`) entre todas as seções — **exceto entre o FAQ (`#sec-14`) e o Rodapé (`<footer>`)**.

| Ordem | ID / Elemento | Fundo | Função na Conversão | Classe do CTA |
| :---: | :--- | :---: | :--- | :---: |
| Topo | `.urgency-bar` | Azul Marca | Gatilho de urgência real em 1 linha (não repetir os selos!) | — |
| 01 | `#sec-01` — Hero (Venda Imediata) | Escuro | Capturar atenção acima da dobra (Promessa + Mockup + CTA + 3 bullets) | `.cta-green` |
| 02 | `#sec-02` — Demonstrativo (VSL) | **Branco** | Quebra de crença + vídeo real 16:9 + micro-copy fechando a headline | `.cta-amber` |
| 03 | `#sec-03` — O que você recebe | Escuro | 3 entregáveis principais em cards com ícone + 3 bullets cada | `.cta-teal` |
| 04 | `#sec-05` — Tese / Benefícios | **Branco** | Grid `3×2` (desktop) / `2×3` (tablet) defendendo o nicho/mecanismo | `.cta-blue` |
| 05 | `#sec-08` — Comparação (Zuck) | Escuro | Contraste de custo/valor (ex.: R$ 5.000 vs R$ 10) + humor/quebra de padrão | `.cta-amber` |
| 06 | `#sec-09` — As 3 Etapas / Pilares | **Branco** | Como implementar na prática em 3 etapas visuais (sem inventar bônus falsos) | `.cta-green` |
| 07 | `#sec-11` — Quem está por trás | Escuro | Prova de autoridade real do produtor (foto real + bastidores da operação) | `.cta-teal` |
| 08 | `#sec-12` — Garantia | **Branco** | Remoção de risco (ex.: 30 dias incondicionais) | `.cta-blue` |
| 09 | `#sec-13` — Resumo Final da Oferta | Escuro | Empilhamento com preços riscados + preço final verde + CTA contrastante + selos de pagamento | `.cta-amber` |
| 10 | `#sec-14` — Perguntas Frequentes | **Branco** | Accordion matando as 8 objeções mais frequentes | `.cta-green` |
| 11 | `<footer>` + Modais Legais | Escuro | Meios de pagamento, Privacidade/Termos reais (modal) e aviso legal | — |

> **Regra de estrutura:** Se alguma seção for removida em projetos futuros, ajuste sempre as classes `.sec-dark-bg` e `.sec-light-bg` das vizinhas para nunca deixar duas seções seguidas com o mesmo fundo.

---

## 3. Sistema de Cores (Identidade + Efeito Von Restorff)

### 3.1 Variáveis Principais (`:root`)
Baseadas na paleta oficial da **Utmify**:
- **Marca (Estruturas, Tickers, Selos, Divisórias, Círculos):**
  - `--primary`: `#005ae3`
  - `--primary-bright`: `#4da3ff`
  - `--primary-light`: `#7abaff`
  - `--accent-cyan`: `#00cfe8`
  - `--gradient-brand-bar`: `linear-gradient(135deg, #003ea8 0%, #005ae3 50%, #0046b8 100%)`
- **Destaques de Texto (`.txt-highlight`) — Regra de Contraste:**
  - Sobre fundo **escuro**: `--gradient-principal: linear-gradient(90deg, #4da3ff 0%, #00cfe8 100%)` *(luminosidade >= 60% nas duas pontas para contraste > 3:1).*
  - Sobre fundo **branco** (`.sec-light-bg`): `--gradient-principal-light: linear-gradient(90deg, #003ea8 0%, #005ae3 55%, #0088cc 100%)` *(tons mais profundos para contraste >= 4.5:1 no branco).*
- **Fundos e Textos:**
  - Escuro: `--bg-dark: #040712`, `--bg-brand-8: #0c1430`, `--text-white: #ffffff`, `--text-muted: #d0d2d6`
  - Claro: `--bg-light: #ffffff`, `--bg-light-card: #f4f8ff`, `--text-dark: #060d24`, `--text-dark-muted: #334155`
- **Semântica de Preço (Seção 13):**
  - Preço riscado (`.summary-price-old` / `.summary-old-strike`): `#ff5c5c`
  - Preço final e `Incluso` (`--success`): `#28c76f`

### 3.2 Efeito Von Restorff + Dinamismo nos Botões CTA
O **Efeito Von Restorff (Isolamento)** aumenta cliques ao fazer o CTA contrastar radicalmente com o ambiente da seção. Para evitar fadiga visual ao longo de 10 seções, use as **4 variações dinâmicas já estilizadas** (todas com contraste WCAG `>= 4.6:1` com texto branco, sombra pulsante dedicada e feixe `ctaSheen`):
1. `.cta-green` (`#0d7a3c → #16a34a → #0b6833`) — **Decisão / Conversão** (Hero, 3 Etapas, FAQ final).
2. `.cta-amber` (`#c2410c → #ea580c → #b45309`) — **Cor complementar exata do azul / Contraste com preço verde** (Vídeo, Zuckerberg, Oferta Final).
3. `.cta-teal` (`#0e7490 → #0891b2 → #0f766e`) — **Tech / Bastidores** (Entregáveis, Autor).
4. `.cta-blue` (`#003ea8 → #005ae3 → #0284c7`) — **Contraste forte em seções brancas** (Tese/Benefícios, Garantia).

**Regra de ouro:** Nunca coloque dois botões consecutivos da mesma cor, e na Oferta Final (`#sec-13`) evite botão verde diretamente abaixo do preço verde (`#28c76f`) para não competir visualmente — use `.cta-amber` no checkout e feche em `.cta-green` no FAQ.

---

## 4. Sistema Tipográfico e Micro-Estilos

- **Headlines (`h1, h2, h3`):** `Space Grotesk` (`800`), `line-height: 1.18`, `letter-spacing: -0.02em`, `word-spacing: normal`.
- **Corpo (`p, li, label`):** `Plus Jakarta Sans` (`400–700`), `font-size: 17.5px`, `line-height: 1.48`, `letter-spacing: -0.005em`.
- **Barras em caixa alta (`.urgency-bar` e `.ticker-item`):** `letter-spacing: 0.01em` a `0.04em` para leitura imediata.
- **Palavra circulada (`.circled-word`):** use `padding: 2px 12px; margin: 0 2px;` e `::after { top: -3px; bottom: -3px; }` para nunca colar nas palavras vizinhas nem cortar acentos.
- **Faixa destacada do Hero (`.hero-highlight-pill`):** elemento de destaque inspirado nas caixas de alta conversão (como caixas douradas de referência), adaptado para o gradiente Utmify ciano-elétrico (`#4da3ff → #00cfe8`), texto escuro em navy profundo (`#040712`), borda translúcida e brilho ambiente suave, com `border-radius: 8px` (mobile) e `10px` (desktop).

> **O que NUNCA fazer:** Não use `word-spacing` negativo (como `-0.11em`) nem `line-height: 1.18` em parágrafos de leitura. Isso cola as palavras e derruba a escaneabilidade em mobile.

---

## 5. Responsividade Blindada (3 Breakpoints Validados)

A página é **Mobile-First** e foi testada em `360×640`, `390×844`, `768×1024`, `1024×768` e `1440×900`.

### 5.1 Faixa Mobile (`< 768px`)
- **Meta obrigatória:** Hero inteiro (incluindo botão CTA e bullets) **100% acima da dobra** até em telas `360×640` / `375×667`.
- **Empilhamento exato no Hero via CSS `order`:**
  `0` Selos → `1` Headline (`23px`) → `2` Mockup (`max-height: 192px`) → `3` Subheadline (`15.5px`) → `4` Botão CTA (`height: 70px`) → `5` Bullets.
- **Barra de topo (`.urgency-bar`):** máximo de **~48 caracteres** com `font-size: clamp(9.5px, 2.7vw, 13.5px)` para nunca quebrar em 2 linhas nem truncar com `...` em `360px`.
- **Selos e Bullets:** Selos com `flex-wrap: nowrap` + `clamp(...)` em 1 linha limpa; bullets do Hero com `flex-wrap: wrap` + `justify-content: center` para nunca estourar em telas de `360px` mesmo com rótulos mais longos.

### 5.2 Faixa Tablet (`768px` a `1023px`)
- **Regra crítica:** Nunca ativar grids de 3 colunas ou layouts lado a lado pesados em `768px` (isso corta cards e esmaga o player de vídeo para ~250px!).
- Largura padrão centralizada em `max-width: 700px`.
- Player de vídeo (`#demo-print`) grande (`max-width: 680px`).
- Seção 05 (`.benefits-grid`) em **2 colunas** (`repeat(2, 1fr)`).
- Seção 11 (`.author-card`) já entra no layout horizontal (`max-width: 720px`, foto circular `180px`).
- Seção 13 (`.summary-card`) permanece em 1 coluna interna para as linhas de preço riscado não quebrarem.

### 5.3 Faixa Desktop (`>= 1024px`)
- Ativa todos os layouts largos:
  - Hero 2 colunas (`1200px`, `gap: 56px`)
  - Vídeo + Texto 2 colunas (`1160px`, `gap: 56px`)
  - Seção 03 Grid `3×1` (`1050px`), Seção 05 Grid `3×2` (`1000px`), Seção 09 Grid `3×1` (`1200px`)
  - Seção 08 Zuck 2 colunas (`1100px`)
  - Seção 13 Resumo 2 colunas (`900px`, `gap: 40px`)
- **Trava anti-estouro obrigatória:** todo card dentro de CSS Grid (`.wyg-card`, `.benefit-card`, `.bonus-card`) **deve** ter `min-width: 0;`.

---

## 6. Regras de Copywriting e CRO por Elemento

1. **Barra de Topo (`.urgency-bar`):** Use um gatilho de urgência real (ex.: troca mensal, lote atual, condição de entrada). **Nunca repita o mesmo texto dos selos.**
2. **Selos (`.platform-badges`):** Máximo 2 pílulas curtas (`[Nome do Produto/Oferta] + [Principal Diferencial]`). Sempre use ícones SVG semanticamente fiéis a cada texto e replique o mesmo par no Hero (`#sec-01`), Seção 02 (`#sec-02`) e Oferta (`#sec-13`).
3. **Textos dos Botões CTA:**
   - **Cada um dos 10 botões deve ter um texto diferente**, conectado ao argumento da seção.
   - **Limite máximo: ~28 caracteres** (incluindo espaços e seta `→`) para caber em 1 linha sem corte até em telas de `360px`.
   - **Regra obrigatória da 2ª linha (`.cta-sub-text`):** Use sempre **`Apenas R$ [PREÇO] · Acesso Vitalício`** na segunda linha dos botões — **exceto** quando o preço já aparecer na 1ª linha (`.cta-main-text`), caso em que a 2ª linha deve evitar repetição e usar **`Pagamento Único · Acesso Vitalício`**.
4. **Simetria Global de Cards e Copy Curta (REGRA OBRIGATÓRIA):**
   - **Descrições de cards em grid sempre equilibradas:** Nas seções de cards lado a lado — **Seção 03 (`#sec-03` — O que você recebe)**, **Seção 05 (`#sec-05` — Benefícios / Tese)** e **Seção 09 (`#sec-09` — As 3 Etapas / Pilares)** — todas as descrições (`.wyg-desc`, `.benefit-desc`, `.bonus-desc`) dentro da mesma seção devem ter **aproximadamente o mesmo número de caracteres (variação máxima de ±5 caracteres)** para fecharem sempre com a mesma quantidade de linhas e manterem a simetria visual do grid.
   - **Faixas de referência validadas:**
     - Seção 03 (`.wyg-desc`): `~60–66 caracteres` (2 linhas limpas no desktop sem palavra órfã) + bullets curtos de 1 linha (`<= 32 caracteres`).
     - Seção 05 (`.benefit-desc`): `~72–78 caracteres` (3 linhas equilibradas no grid 3×2 e 2×3).
     - Seção 09 (`.bonus-desc`): `~130–136 caracteres` (4 linhas equilibradas no grid 3×1).
   - **Shortbio do Autor (Seção 11 — `.author-bio`):** Deve ser sempre **curta e direta (~140–160 caracteres / no máximo 2 frases / ~25 palavras)** — focada em prova real da operação, sem biografia longa que desequilibra o card horizontal ao lado da foto circular.
   - **Datas dinâmicas (Mês/Ano):** Em todos os pontos que citam o produto/oferta do mês (Seções 03, 08, 09, 12, 13 e ticker), use `<span class="js-current-month-year">Mês/AA</span>` (e `<span class="js-current-year">AAAA</span>` no copyright) calculado dinamicamente no fuso **`America/Sao_Paulo`** (Brasília), sempre conferindo se a data de fallback no HTML bate com a data real atual.
5. **Seção 02 (Vídeo / VSL):**
   - Sempre use um player real (Wistia, Vimeo ou YouTube) — **nunca coloque botão Play falso que rola para o checkout**.
   - Se a headline terminar com dois pontos (`:`), inclua sempre o parágrafo curto `.demo-subcopy` fechando a ideia.
6. **Seção 13 (Resumo da Oferta):**
   - 5 itens principais com **preços individuais riscados** (`.summary-price-old`) cuja soma fecha exatamente o valor âncora (`De R$ 497,00 por apenas:`).
   - Itens complementares com **`Incluso`** em verde (`.summary-price-inc`), como Acesso Vitalício e Imediato e Atualizações.
   - Abaixo do botão principal, exibir os **3 selos de confiança** (`.summary-trust-row`: Pix, Cartão, Compra Segura) e manter o aviso de garantia focado na Seção 12 dedicada (sem poluição redundante na oferta).
7. **Compliance (Meta Ads & CDC):**
   - Nunca prometa renda, lucro ou vendas garantidas; trate valores (ex.: R$ 50/dia) e prazos (ex.: 2 a 3 dias) como **referência de meta/implementação**.
   - Não invente bônus, suporte individual ou acompanhamento inexistentes.
   - Mantenha sempre os **modais reais de Política de Privacidade (LGPD) e Termos de Uso** funcionando no rodapé (nunca aponte links legais para `#` ou para a oferta).

---

## 7. Protocolo Obrigatório de Otimização e Compressão de Imagens

> **REGRA OBRIGATÓRIA DE IMAGENS:** Todas as imagens do site devem ser **redimensionadas para suas escalas reais de exibição** e **comprimidas com `sharp`** (**WebP em qualidade `82–84%`** + **quantização indexada PNG de 256 cores sem artefatos visuais** quando o formato PNG for estritamente necessário). **Portanto, suba apenas as imagens `.webp` (e `.svg` vetoriais) no site e APAGUE SEMPRE da pasta do projeto os arquivos `.jpg`, `.jpeg` e `.png` que não estão sendo usados.**
>
> **Impacto Direto no ROI:** Tráfego frio vindo de Meta Ads / TikTok Ads roda predominantemente em redes móveis (3G/4G/5G oscilante). Cada 1 segundo extra de carregamento por imagens pesadas aumenta o abandono da página em até 32% e eleva o CPA do checkout. **Sempre redimensionar, comprimir com `sharp` e limpar os originais antes de subir para produção.**

### 7.1 Limites Máximos de Peso e Escala Real por Elemento
| Elemento | Escala Real de Exibição (Redimensionar para) | Formato em Produção | Peso Máximo Alvo | Observações |
| :--- | :--- | :--- | :--- | :--- |
| **Mockup Principal** (`#hero-mockup` / `#summary-mockup`) | Largura `~800–960px` (exibido até `~600px`) | **WebP** (`q: 82–84`) | **< 100 KB** | Nunca subir PNG/JPG bruto do Canva (> 600 KB). Redimensionar para escala real, gerar `.webp` e apagar o `.png`/`.jpg` original. |
| **Foto do Autor** (`#author`) | `500×500px` (exibida a `180×180px` desktop / `~360px` mobile) | **WebP** (`q: 82–84`) | **< 35 KB** | Nunca subir foto original de câmera (> 1 MB ou > 1600px). Redimensionar para `500px` máx., gerar `.webp` e apagar o original. |
| **Criativo / Meme** (`.zuck-img`) | `600×600px` (exibida até `~320px` @2x) | **WebP** (`q: 82–84`) | **< 35 KB** | Redimensionar para a escala real antes da compressão em WebP e apagar o original. |
| **Ícones / Pilares** (`bonus1..3` / `pilar1..3`) | Vetorial (`520×520`) ou `300×300px` | **SVG** minificado ou **WebP** | **< 10 KB** (SVG) / **< 25 KB** (WebP) | Preferir sempre SVG com código limpo; se for raster, usar apenas WebP. |
| **PESO TOTAL DA PÁGINA (Todas as imagens)** | — | **WebP + SVG** | **< 250–300 KB** no total | Garante nota máxima de velocidade, LCP imediato e zero arquivos `.jpg`/`.png` sobrando na pasta. |

### 7.2 Padrão de Código HTML (WebP Direto, Dimensões Explícitas e og:image)
Como o formato WebP é suportado nativamente por 98%+ de todos os navegadores modernos e pelos principais scrapers de redes sociais (WhatsApp, Telegram, Facebook, Discord):
1. **Tags `<img>` no corpo da página:** Devem apontar diretamente para `.webp` (sem tags `<picture>` nem duplicatas `.png`/`.jpg`) e declarar `width` e `height` intrínsecos para **CLS = 0**:
   ```html
   <img
     src="./nome-imagem.webp"
     alt="Descrição precisa"
     id="id-elemento"
     width="880"
     height="636"
     loading="lazy"
     decoding="async"
   >
   ```
   *No Hero acima da dobra:* use `loading="eager"` e `fetchpriority="high"` no mockup principal para LCP imediato.
2. **Meta tag `og:image` e `twitter:image`:** Aponte diretamente para o arquivo `.webp` e declare a metatag explícita `og:image:type`:
   ```html
   <meta property="og:image" content="./summary-mockup.webp">
   <meta property="og:image:type" content="image/webp">
   <meta name="twitter:image" content="./summary-mockup.webp">
   ```
   *(Ao publicar em domínio definitivo, garanta que a URL seja absoluta, ex.: `https://seudominio.com/summary-mockup.webp`, conforme exigido por alguns crawlers).*

### 7.3 Como Executar o Redimensionamento, Compressão com Sharp e Limpeza
1. **Pipeline obrigatório via Node.js com `sharp`:**
   - **Redimensionamento:** Redimensione cada imagem para sua **escala real de exibição** (`resize({ width, height, fit: 'inside', withoutEnlargement: true })`) — nunca mantenha resoluções exageradas (ex.: 2000px para exibir em 320px).
   - **Compressão WebP (Padrão de Produção):** Converta para `.webp` com `quality: 82` a `84` e `effort: 6` (preservando nitidez sem artefatos visuais).
   - **Quantização Indexada PNG (Quando PNG for estritamente exigido):** Caso algum ativo externo exija PNG, comprima com quantização indexada de **256 cores** (`png({ palette: true, colours: 256, compressionLevel: 9, quality: 84, effort: 10 })`) verificando visualmente que não houve banding nem artefatos visuais.
   - **Higiene Obrigatória da Pasta (Zero Sobras):** Após confirmar que o HTML referencia todas as imagens em `.webp` (e `.svg`) e validar visualmente no navegador, **apague imediatamente da pasta do projeto todos os arquivos `.jpg`, `.jpeg` e `.png` que não estão sendo usados** para não inflar o repositório nem o deploy.
   ```js
   // Exemplo de pipeline sharp (redimensionar para escala real + WebP 82-84%)
   await sharp('origem.png')
     .resize({ width: 900, withoutEnlargement: true })
     .webp({ quality: 83, effort: 6 })
     .toFile('destino.webp');

   // Apenas se PNG for estritamente necessário (quantização indexada 256 cores):
   await sharp('origem.png')
     .resize({ width: 900, withoutEnlargement: true })
     .png({ palette: true, colours: 256, compressionLevel: 9, quality: 84, effort: 10 })
     .toFile('destino-otimizado.png');
   ```
2. **Alternativa Manual (se fora do ambiente Node):**
   - **Squoosh.app:** Para redimensionar para a escala real e exportar em WebP (qualidade 82–84%), removendo em seguida o `.jpg`/`.png` original da pasta.

---

## 8. Passo a Passo para Clonar o `index.html` para um Novo Produto

Quando for reutilizar este `index.html` para uma nova oferta, siga esta ordem exata:

1. **Metadados (`<head>`):** Atualize `<title>`, `meta[name="description"]`, tags `og:*` / `twitter:*` e o Favicon SVG.
2. **Trackeamento (`<head>`):** Cole seus scripts da **Utmify (UTMs + Pixel)** e **Meta Pixel** no comentário indicado no `<head>`.
3. **Link de Checkout (`<script>`):** Preencha `const CHECKOUT_URL = "https://...";` — o script atualiza automaticamente todos os botões `.js-checkout-link` com `target="_blank" rel="noopener noreferrer"`.
4. **Paleta (se mudar a marca):** Ajuste as cores de marca em `:root` mantendo a regra de contraste das seções claras (`.sec-light-bg`) e o Efeito Von Restorff nos botões.
5. **Ativos Visuais e Otimização:** Substitua `summary-mockup.webp`, `pilar1..3.svg`, `author.webp` (e `zuck_laughing.webp` se mudar o criativo da Seção 08). **Obrigatoriamente redimensione todas as novas imagens para suas escalas reais de exibição e comprima com `sharp` (WebP 82–84% + quantização indexada PNG de 256 cores sem artefatos quando necessário), suba apenas `.webp` (e `.svg`) no site e apague sempre da pasta todos os `.jpg`/`.jpeg`/`.png` não utilizados.**
6. **Vídeo Wistia (`#demo-print`):** Troque o `media-id` pelo novo vídeo na Seção 02.
7. **Textos:** Atualize barra de topo, 3 pares de selos, 10 headlines, 10 botões CTA (`<= 28 chars`), itens do ticker em `initTickers()`, tabela de preços riscados na Seção 13, prazo de garantia em todas as ocorrências, FAQ e textos dos modais legais (Política de Privacidade e Termos de Uso).

---

## 9. Checklist de QA Pré-Publicação (Antes de Subir Tráfego)

- [ ] **`360×640` (Android pequeno):** Barra de topo sem `...`, Hero + CTA + bullets 100% acima da dobra, 0 overflow horizontal, modais legais abrindo e fechando.
- [ ] **`390×844` (iPhone):** Selos e bullets em 1 linha limpa, 0 corte nos 10 botões.
- [ ] **`768×1024` (Tablet retrato):** Nenhum card cortado na borda direita, vídeo Wistia amplo (`~680px`), 0 quebra feia na lista de preços riscados.
- [ ] **`1024×768` e `1440×900` (Laptop / Desktop):** Grids de 2 e 3 colunas alinhados, 0 overflow horizontal, foto do autor redonda `180×180px`.
- [ ] **Otimização de Imagens (REGRA OBRIGATÓRIA):** Todas as imagens redimensionadas para suas escalas reais de exibição e comprimidas com `sharp` (WebP em qualidade 82–84% + quantização indexada PNG de 256 cores sem artefatos visuais quando aplicável); Mockup `< 100 KB` (WebP); fotos de apoio `< 35 KB`; total de imagens da página `< 250–300 KB`; apenas `.webp` (e `.svg`) referenciados com `width`/`height` explícitos e `loading="lazy"` abaixo da dobra; **nenhum `.jpg`, `.jpeg` ou `.png` não utilizado sobrando na pasta**.
- [ ] **Simetria de Copy & Shortbio:** Descrições dos cards em `#sec-03`, `#sec-05` e `#sec-09` com contagem aproximada de caracteres (±5 chars dentro de cada seção) e mesma altura de linhas; `.author-bio` enxuta (`~140–160 chars`, máximo 2 frases); 2ª linha de todos os botões com `Apenas R$ [PREÇO] · Acesso Vitalício` (ou `Pagamento Único · Acesso Vitalício` quando o preço já estiver na 1ª linha).
- [ ] **Funcional e Comercial:** `CHECKOUT_URL` apontando para o checkout correto, Pixel/Utmify disparando `PageView`, vídeo tocando, FAQ expandindo, modais de Privacidade/Termos abrindo, 0 termos/nomes de produtos antigos sobrando no código.

---

## 10. Prompt Pronto para Replicar com IA no Futuro

Sempre que quiser criar uma nova página usando este `index.html` como base, copie e envie este comando junto com o novo briefing:

```text
Use o arquivo index.html e o GUIA-MESTRE.md desta pasta como estrutura base obrigatória para criar uma nova página de vendas para o produto abaixo.

Regras obrigatórias:
1. Mantenha rigorosamente o mapa das 10 seções, a alternância Dark/Branco começando pela Seção 02, os 3 breakpoints responsivos (<768px, 768–1023px, >=1024px) e a trava min-width: 0 nos grids.
2. Garanta o Hero 100% acima da dobra até em 360x640, barra de topo em 1 linha sem truncar, e tipografia limpa (nunca usar word-spacing negativo nem line-height < 1.45 em parágrafos).
3. PROTOCOLO DE IMAGENS: Todas as imagens do site devem ser redimensionadas para suas escalas reais de exibição e comprimidas com sharp (WebP em qualidade 82–84% + quantização indexada PNG de 256 cores sem artefatos visuais quando aplicável). Mockup principal < 100KB em WebP, fotos de apoio < 35KB, total da página < 300KB, usando .webp direto com width/height e lazy loading (sem tags <picture>) e APAGANDO SEMPRE da pasta todos os arquivos .jpg/.jpeg/.png que não estão sendo usados.
4. Use o Efeito Von Restorff com cores dinâmicas alternadas nos botões CTA (.cta-green, .cta-amber, .cta-teal, .cta-blue), com texto diferente em cada botão e máximo de 28 caracteres. Na 2ª linha dos botões (.cta-sub-text), coloque sempre "Apenas R$ [PREÇO] · Acesso Vitalício", exceto nos botões que já trazem o preço na 1ª linha (nesses, use "Pagamento Único · Acesso Vitalício").
5. REGRA GLOBAL DE SIMETRIA: nas seções de cards (#sec-03 O que você recebe, #sec-05 Benefícios e #sec-09 As 3 Etapas), todas as descrições dentro da mesma seção devem ter aproximadamente o mesmo número de caracteres (variação máxima de ±5 caracteres) para fechar no mesmo número de linhas; a shortbio do autor (#sec-11) deve ser bem curta (~140–160 caracteres, máx. 2 frases).
6. Na Seção 13, use 5 itens com preços riscados somando o valor âncora + itens "Incluso" em verde, selos de pagamento abaixo do botão e sem duplicar texto de garantia.
7. Atualize todos os selos nos 3 pontos com ícones coerentes, datas dinâmicas (.js-current-month-year se houver), itens do ticker, FAQ, aviso legal e os modais reais de Política de Privacidade e Termos de Uso.
8. Respeite 100% as diretrizes de compliance do briefing (não inventar bônus, suporte ou promessas de ganho garantido).
9. Ao final, valide visualmente em 360x640, 390x844, 768x1024, 1024x768 e 1440x900.

[COLE AQUI O BRIEFING DO NOVO PRODUTO, CORES, VÍDEO, FOTO E LINK DE CHECKOUT]
```
