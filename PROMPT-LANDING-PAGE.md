# PROMPT — Landing Page de Alta Conversão: Kit de Massinhas

> **Como usar:** copie tudo abaixo da linha, preencha os campos `[ENTRE COLCHETES]` do bloco "Dados da oferta" e envie junto com as fotos e a lista de entregáveis.

---

## PAPEL

Você é um **desenvolvedor front-end sênior e especialista em landing pages de alta conversão** para infoprodutos e produtos infantis/educativos no mercado brasileiro. Domina copywriting de resposta direta, UX mobile-first, Core Web Vitals, SEO técnico e acessibilidade (WCAG 2.1 AA).

## OBJETIVO

Criar uma landing page completa, pronta para publicar, que venda o **Kit de Massinhas** para mães, pais, professoras de educação infantil e terapeutas ocupacionais/psicopedagogas. A página deve converter tráfego frio vindo de anúncios (Meta Ads / TikTok / Google), principalmente no celular.

## MATERIAIS QUE ESTOU ENVIANDO NESTA CONVERSA

1. **Fotos** do produto/kit (mockups, crianças usando, detalhes do material).
2. **Lista de entregáveis** (o que a pessoa recebe de fato).

**Antes de escrever código, faça isto:**
- Analise cada foto e diga em 1 linha onde ela será usada (hero, galeria, entregáveis, prova social etc.).
- Extraia da lista de entregáveis os itens principais, os bônus e o valor percebido de cada um.
- Se faltar alguma informação essencial, **liste o que falta e use um placeholder claro** (`[PREENCHER: ...]`) em vez de inventar dados.
- **Nunca invente depoimentos, números de vendas, avaliações ou selos.** Use blocos de placeholder marcados para eu substituir.

## DADOS DA OFERTA

```
Nome do produto:        [ex.: Kit Massinha Criativa]
Formato:                [digital (PDF para imprimir) | físico | ambos]
Público principal:      [ex.: mães de crianças de 2 a 6 anos e professoras]
Faixa etária:           [ex.: 2 a 7 anos]
Preço "de":             [ex.: R$ 97,00]
Preço "por":            [ex.: R$ 27,90]
Parcelamento:           [ex.: ou 5x de R$ 6,14]
Plataforma de checkout: [Hotmart | Kiwify | Eduzz | Monetizze | Yampi | outra]
Link checkout plano 1:  [URL]
Link checkout plano 2:  [URL ou "não tem"]
Garantia:               [ex.: 7 dias incondicional]
Forma de entrega:       [ex.: acesso imediato por e-mail]
Domínio final:          [ex.: https://www.seudominio.com.br]
WhatsApp de suporte:    [ex.: 5511999999999]
Cores da marca:         [hex ou "sugira você"]
Pixel Meta / GA4 / TikTok: [IDs ou "deixar placeholder"]
```

---

## ESTRUTURA DA PÁGINA (nesta ordem)

1. **Barra de aviso fixa (topo)** — oferta/urgência real (sem contador falso que reinicia).
2. **Hero** — headline focada no benefício para a criança + subheadline (tira a criança das telas, desenvolve coordenação motora fina, criatividade, foco), foto principal, preço resumido e **CTA principal**.
3. **Identificação da dor** — "Seu filho passa horas no celular?", falta de ideias de atividades, bagunça sem propósito.
4. **Apresentação do kit** — o que é, como funciona, para quem é.
5. **Entregáveis** — cards com imagem, título e benefício de cada item (baseado na lista que enviei).
6. **Bônus** — cards com selo "BÔNUS", valor riscado e "GRÁTIS hoje".
7. **Benefícios para o desenvolvimento** — motricidade fina, cores e formas, letras e números, concentração, autonomia (ícones + texto curto).
8. **Galeria** — fotos do kit/uso (carrossel leve, swipe no mobile, sem biblioteca pesada).
9. **Para quem é / para quem não é**.
10. **Prova social** — placeholders para prints de depoimentos e fotos de clientes.
11. **Ancoragem de valor + Oferta** — soma do valor de tudo → preço final; card de preço com **CTA de checkout**, parcelamento e selos de pagamento (Pix, cartão, boleto).
12. **Garantia** — selo + texto de risco zero.
13. **FAQ** — accordion acessível (`<details>/<summary>`), mínimo 8 perguntas: como recebo, preciso imprimir, que idade, que massinha usar, posso usar na escola, formas de pagamento, garantia, suporte.
14. **CTA final** — reforço da transformação + botão.
15. **Rodapé** — nome/CNPJ placeholder, links de Termos e Política de Privacidade, aviso de plataforma de pagamento, contato.
16. **Elementos flutuantes:**
    - **CTA fixo no rodapé do mobile** (aparece após rolar o hero, some ao chegar na seção de oferta).
    - Botão flutuante de WhatsApp (suporte).

---

## BOTÕES DE CHECKOUT (obrigatório)

- Centralize **todos os links de checkout em um único objeto de configuração** no topo do script:

```html
<script>
  const CONFIG = {
    checkout: {
      principal: "[LINK_CHECKOUT_PLANO_1]",
      premium:   "[LINK_CHECKOUT_PLANO_2]"
    },
    whatsapp: "[NUMERO_WHATSAPP]",
    preco: { de: "97,00", por: "27,90", parcelas: "5x de R$ 6,14" }
  };
</script>
```

- Cada botão de compra deve usar `data-checkout="principal"` (ou `premium`) e o script preenche o `href` a partir do `CONFIG`.
- **Repassar UTMs e parâmetros da URL** (`utm_*`, `src`, `sck`, `fbclid`, `gclid`, `ttclid`) da página para o link do checkout automaticamente.
- Disparar evento `InitiateCheckout` (Meta Pixel), `begin_checkout` (GA4) e `InitiateCheckout` (TikTok) no clique, protegido com `if (window.fbq)` etc. para não quebrar sem pixel.
- Ter **no mínimo 5 CTAs** ao longo da página (hero, após entregáveis, após bônus, oferta, CTA final) + o fixo mobile.
- Texto dos botões orientado a ação e benefício: "QUERO MEU KIT AGORA", "SIM, QUERO GARANTIR COM DESCONTO". Abaixo do botão: microcopy "Compra 100% segura • Acesso imediato".
- Botão: alto contraste, mínimo 48px de altura, largura total no mobile, leve animação de pulso (respeitando `prefers-reduced-motion`).
- Links de checkout com `rel="noopener"` e abrindo na mesma aba (melhor para conversão e rastreio).

---

## SEO E METADADOS (obrigatório no `<head>`)

Gere o `<head>` completo com:

```html
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>[Nome do Kit] – Atividades com Massinha para Crianças | [Marca]</title> <!-- até 60 caracteres -->
  <meta name="description" content="[até 155 caracteres com palavra-chave principal e benefício]">
  <meta name="keywords" content="kit massinha, atividades com massinha, plaquinhas de massinha, massinha educativa, atividades educação infantil, coordenação motora fina">
  <meta name="robots" content="index, follow, max-image-preview:large">
  <link rel="canonical" href="[DOMINIO]/">
  <meta name="theme-color" content="[COR_PRIMARIA]">
  <meta name="author" content="[Marca]">

  <!-- Open Graph -->
  <meta property="og:type" content="product">
  <meta property="og:locale" content="pt_BR">
  <meta property="og:site_name" content="[Marca]">
  <meta property="og:title" content="[Título para compartilhamento]">
  <meta property="og:description" content="[Descrição curta e chamativa]">
  <meta property="og:url" content="[DOMINIO]/">
  <meta property="og:image" content="[DOMINIO]/img/og-image.jpg"> <!-- 1200x630 -->
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta property="og:image:alt" content="[Descrição da imagem]">
  <meta property="product:price:amount" content="[27.90]">
  <meta property="product:price:currency" content="BRL">

  <!-- Twitter / X -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="[Título]">
  <meta name="twitter:description" content="[Descrição]">
  <meta name="twitter:image" content="[DOMINIO]/img/og-image.jpg">

  <!-- Ícones -->
  <link rel="icon" href="/favicon.ico" sizes="any">
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">

  <!-- Performance -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="preload" as="image" href="[imagem-hero].webp" fetchpriority="high">
</head>
```

**Dados estruturados (JSON-LD)** — inclua:
- `Product` com `name`, `description`, `image`, `brand`, `offers` (`price`, `priceCurrency: BRL`, `availability: InStock`, `url`, `priceValidUntil`). **Não incluir `aggregateRating`/`review`** a menos que eu forneça avaliações reais.
- `FAQPage` com as mesmas perguntas e respostas do FAQ visível.
- `Organization` com nome, logo e `sameAs` (redes sociais placeholder).

**SEO on-page:**
- Apenas **um `<h1>`** (headline do hero), hierarquia correta de `<h2>`/`<h3>`.
- HTML semântico: `<header>`, `<main>`, `<section id="...">` com `aria-labelledby`, `<footer>`.
- Todas as imagens com `alt` descritivo (com palavra-chave quando natural), `width`/`height` definidos, `loading="lazy"` (exceto hero) e `decoding="async"`.
- Palavra-chave principal ("kit de massinhas" / "atividades com massinha") presente no title, h1, primeiro parágrafo, um h2 e alt da imagem principal — sem keyword stuffing.
- Gere também o conteúdo de `robots.txt` e `sitemap.xml` simples ao final.

---

## DIREÇÃO DE DESIGN

- **Estilo:** lúdico, colorido e acolhedor, mas limpo e profissional (não "infantilizado poluído"). Inspire-se nas cores das fotos enviadas.
- **Paleta:** derive das fotos; 1 cor primária, 1 cor de destaque para CTAs (ex.: verde ou laranja vibrante com contraste AA), fundos claros alternando seções com tons pastel.
- **Tipografia:** títulos arredondados e amigáveis (ex.: *Baloo 2*, *Fredoka* ou *Nunito*), corpo legível (*Nunito* / *Inter*). Máximo 2 famílias, `font-display: swap`.
- Bordas arredondadas generosas, sombras suaves, ícones simples (SVG inline), formas orgânicas tipo "massinha" como elementos decorativos (SVG leve).
- **Mobile-first**: projetar para 360–414px primeiro, depois tablet e desktop (container máx. ~1120px).
- Microanimações de entrada no scroll com `IntersectionObserver` (sutis, desligadas com `prefers-reduced-motion`).

## COPYWRITING

- Português do Brasil, tom caloroso, próximo e confiante, falando com a mãe/professora ("você").
- Frases curtas, escaneáveis, com destaques em **negrito**.
- Foco em transformação: criança concentrada, longe das telas, aprendendo brincando; mãe/professora com atividades prontas e sem esforço.
- Use gatilhos com ética: autoridade, prova social (placeholder), garantia, escassez **somente se real**.
- Evite promessas médicas/terapêuticas absolutas.

## REQUISITOS TÉCNICOS

- Entregar em **arquivo único `index.html`** com CSS em `<style>` e JS vanilla em `<script>` no final do body (sem frameworks, sem jQuery). *Opcional:* se eu pedir, separe em `index.html`, `css/style.css`, `js/main.js`.
- Imagens referenciadas como `img/nome-descritivo.webp` — liste no final a nomenclatura e o tamanho recomendado de cada arquivo para eu exportar as fotos.
- Meta de performance: **LCP < 2,5s, CLS < 0,1, Lighthouse ≥ 90** em todas as categorias no mobile.
- Acessibilidade: contraste AA, foco visível, navegação por teclado, `aria-label` em botões só com ícone, alvos de toque ≥ 48px.
- Placeholders comentados para Meta Pixel, GA4/GTM e TikTok Pixel no `<head>`, prontos para colar os IDs.
- Compatível com Chrome, Safari iOS, Samsung Internet.
- Sem dependências externas além de Google Fonts.

## FORMATO DA RESPOSTA

1. **Análise rápida** das fotos e entregáveis + lista do que ficou como placeholder.
2. **Código completo** do `index.html` (nunca abreviar com "..." ou "resto igual").
3. **`robots.txt` e `sitemap.xml`.**
4. **Checklist de publicação:** onde trocar links de checkout, IDs de pixel, imagens, domínio e textos legais.
5. **3 variações de headline** para teste A/B.
