# Landing page — Cavalaria 2 de Julho

Página de vendas de camisas, bonés e ingressos do Cavalaria 2 de Julho Futebol Americano
(Salvador/BA), feita em **HTML + CSS + JavaScript puro** — sem framework, sem build e sem
dependências de imagem. Basta abrir o `index.html`.

---

## Como abrir

1. Dê dois cliques em `index.html` (abre no navegador), **ou**
2. Sirva a pasta com um servidor local, se preferir:

```bash
npx serve .
# ou
python -m http.server 8080
```

As fontes vêm do Google Fonts (Anton + Barlow). Sem internet, a página continua funcionando
com as fontes de fallback do sistema.

---

## Estrutura

```
cavalaria-2-de-julho/
├── index.html                     → toda a página (textos, produtos, seções)
├── css/styles.css                 → estilos, cores, layout responsivo e animações
├── js/main.js                     → links de compra, menu, filtros, contagem, formulário
├── assets/
│   ├── hero-brasil-bowl.jpg/.webp  → arte do banner (Brasil Bowl 2026)
│   └── favicon.svg                → ícone da aba
└── LEIA-ME.md                     → este arquivo
```

---

## 1. Configurar os links de compra (obrigatório antes de publicar)

Todos os botões de compra já existem e estão ligados a uma chave. Para funcionar, abra
**`js/main.js`** e preencha o objeto `CONFIG.links`:

```js
const CONFIG = {
  links: {
    'camisa-home': '#',            // ← cole aqui o link do produto
    'camisa-away': '#',
    'camisa-torcedor': '#',
    'bone-trucker': '#',
    'bone-aba': '#',
    'kit-torcedor': '#',
    'ingresso': '#',
    'whatsapp': '#'
  },
  ...
};
```

| Chave (`data-buy`)        | Onde aparece                                        |
| ------------------------- | --------------------------------------------------- |
| `camisa-home`             | Card “Camisa Oficial 2026 — Home”                   |
| `camisa-away`             | Card “Camisa Oficial 2026 — Away”                   |
| `camisa-torcedor`         | Card “Camisa Torcedor Dois de Julho”                |
| `bone-trucker`            | Card “Boné Trucker Cavalaria”                       |
| `bone-aba`                | Card “Boné Aba Reta C2J”                            |
| `kit-torcedor`            | Card “Kit Cavalaria — Camisa + Boné”                |
| `ingresso`                | Botão “Comprar ingresso” (seção Ingressos)          |
| `whatsapp`                | Botão “Falar no WhatsApp” (FAQ + rodapé)            |

- Os links abrem em **nova aba** (`target="_blank"` + `rel="noopener noreferrer"`).
- Enquanto a chave estiver como `'#'`, o botão mostra um aviso explicando que o link precisa
  ser configurado — assim ninguém compra em um link vazio.
- Para WhatsApp, use o formato `https://wa.me/5571999999999?text=Quero%20comprar`.

> Dica: se usar uma única loja (Shopify, Nuvemshop etc.), cole o link de cada produto
> específico. Se usar Sympla/Ingresse para o ingresso, cole o link da página de compra.

---

## 2. Trocar produtos, preços e textos

Tudo fica no `index.html`, na seção `<!-- PRODUTOS -->`. Cada produto é um `<article class="product">`:

```html
<article class="product" data-cat="camisas" data-reveal>
  ...
  <p class="product__cat">Camisa · Jogo</p>
  <h3>Camisa Oficial 2026 — Home</h3>
  <p class="product__desc">Descrição curta.</p>
  <p class="price"><s>R$ 249,90</s> <strong>R$ 189,90</strong> <small>ou 3x de R$ 63,30</small></p>
  <a class="btn btn--buy" href="#" data-buy="camisa-home">Comprar</a>
</article>
```

- `data-cat` define o filtro: `camisas`, `bones` ou `kits`.
- Se adicionar/remover produtos, ajuste também os contadores dos filtros
  (`Todos 06`, `Camisas 03`, `Bonés 02`, `Kits 01`).
- Cada card tem uma ilustração SVG (`<use href="#jersey">` ou `#cap`). Para usar foto real,
  troque o `<svg class="art">` por `<img src="assets/sua-foto.jpg" alt="...">`.

O **ingresso único** fica na seção `#ingressos`: o preço está em `.offer__value` (R$ 40), a
observação da meia-entrada em `.offer__note` e o botão em `data-buy="ingresso"`. Não há
setores nem camarote — é uma oferta só.

Títulos, textos do hero, seção “O clube”, FAQ e rodapé estão todos no `index.html`, em português.

---

## 3. Próximo jogo e contagem regressiva

A contagem usa duas fontes (mantenha as duas iguais):

1. `index.html` → `<div class="countdown" data-countdown="2026-12-13T14:00:00-03:00">`
2. `js/main.js` → `gameDate: '2026-12-13T14:00:00-03:00'` (fallback)

Atualize também as datas visíveis (“13 de dezembro”, “14h”, “Joia da Princesa”) na seção
`#ingressos` e na barra superior. Se a data passar, os números ficam em `00`.

---

## 4. Contatos e redes sociais

Ainda no `index.html`:

- **Rodapé**: links de Instagram, Facebook e YouTube (perfis `cavalaria2dejulhofa` /
  `CavalariaFA`). Confirme os perfis oficiais antes de publicar.
- **E-mail**: `contato@cavalaria2dejulho.com.br` é um placeholder — troque pelo e-mail real.
- **WhatsApp**: configure `CONFIG.links.whatsapp`.

---

## 5. Newsletter

O formulário valida o e-mail e mostra a mensagem de sucesso, mas **não envia para lugar nenhum**
(não há back-end). Para receber os contatos, conecte o `<form id="newsletter">` a:

- **Formspree** (`action="https://formspree.io/f/SEU_ID" method="POST"`), ou
- **Mailchimp / Brevo** (embed), ou
- uma função serverless (Netlify Functions, Vercel).

Se usar `action`, remova o `event.preventDefault()` do `setupNewsletter()` em `js/main.js`
para o envio nativo funcionar.

---

## 6. Identidade visual

O banner usa a arte oficial do **Brasil Bowl 2026** enviada por você
(`assets/hero-brasil-bowl.jpg` e `.webp`). O escudo provisório que existia antes foi removido:
o header agora usa um selo “C2J” + a marca em texto (“CAVALARIA / 2 DE JULHO”), e a seção do
jogo usa o mesmo selo.

Se você tiver o **escudo oficial em PNG/SVG com fundo transparente**, é só enviar o arquivo
que eu coloco no header, no rodapé e no selo do jogo.

Para trocar a imagem do banner, substitua os dois arquivos em `assets/` mantendo os nomes
(ou ajuste o `url(...)` em `.hero__bg`, no `css/styles.css`). O overlay escuro por cima da
imagem também fica em `.hero__bg::after` — é ele que garante a leitura do texto.

As ilustrações de **camisa e boné** dos produtos continuam sendo SVGs originais desta página.

Cores principais (em `css/styles.css`, bloco `:root`):

| Token        | Cor       | Uso                          |
| ------------ | --------- | ---------------------------- |
| `--ink`      | `#060b18` | Fundos escuros               |
| `--navy`     | `#0a1836` | Azul do clube                |
| `--red`      | `#e11d2e` | Botões de compra e destaques |
| `--gold`     | `#f5b418` | CTA principal, títulos       |
| `--bone`     | `#f4efe3` | Seções claras                |
| `--paper`    | `#fbf8f0` | Fundo geral                  |

Tipografia: **Anton** (títulos), **Barlow Condensed** (labels/números) e **Barlow** (texto).

---

## 7. Publicar

Opções simples (arraste a pasta inteira):

- **Netlify Drop** — <https://app.netlify.com/drop>
- **Vercel** — `vercel` na pasta
- **GitHub Pages** — suba o conteúdo no repositório e ative Pages
- **Hospedagem própria** — envie os arquivos via FTP

Depois de publicar, teste em um celular real: menu, filtros, botões de compra e formulário.

---

## Checklist antes de publicar

- [ ] Todos os `CONFIG.links` preenchidos (nenhum `#`)
- [ ] Preços e descrições conferidos
- [ ] Data/local do próximo jogo atualizados
- [ ] E-mail, WhatsApp e redes sociais reais
- [ ] Escudo oficial aplicado (se for usar)
- [ ] Newsletter conectada a um serviço
- [ ] Teste no celular: menu, filtros, compra e âncoras
- [ ] Domínio e título/descrição (`<title>` e `<meta name="description">`) revisados

---

## O que já está pronto

- Banner/hero com a arte do Brasil Bowl 2026, CTAs e estatísticas do clube
- Loja com 6 produtos, filtros por categoria e botão de compra individual
- Seção de ingressos com oferta única, contagem regressiva e informações do jogo
- História do clube, títulos e citação do presidente
- FAQ em acordeão
- Newsletter com validação
- Menu mobile, header fixo, animações de entrada e respeito a `prefers-reduced-motion`
- Layout responsivo (testado em 1440 px e 390 px), foco visível e navegação por teclado
