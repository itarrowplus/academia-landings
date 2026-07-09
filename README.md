# academia-landings

Repositório de conteúdo das landing pages de venda da ArrowPlus Academy.

> **Nota importante:** Este repositório contém apenas os **textos, conteúdos e imagens** das landing pages. O código visual (template React) vive no repositório principal da academia (`arrowplus`). Ao editares aqui, estás a alterar o conteúdo — não precisas de saber programar.

---

## Como funciona

```
Tu editas content.json → push para main → GitHub Action notifica Vercel →
Vercel reconstrói a academia (~2 min) → Landing page atualizada online ✅
```

**Não precisas de tocar no código da academia.**

---

## Estrutura do repositório

```
academia-landings/
  ├── pii360/                    ← uma pasta por nicho
  │   ├── content.json           ← todo o conteúdo da landing page
  │   └── assets/                ← imagens (logo, fotos, etc.)
  ├── reitsessentials/
  │   ├── content.json
  │   └── assets/
  ├── referencia-gits/           ← pasta interna (ignorada pelo sistema)
  └── README.md
```

---

## Como editar uma landing page existente

1. Abre o ficheiro `content.json` do nicho que queres alterar
2. Edita os textos, FAQs, cores, etc.
3. Faz commit e push para `main`
4. Aguarda ~2 minutos — a academia atualiza automaticamente

---

## Como adicionar um novo nicho

1. Cria uma nova pasta com o nome do nicho (ex: `cir/`) — **só minúsculas, sem espaços ou acentos**
2. Dentro dessa pasta, cria o ficheiro `content.json` com a estrutura completa (ver secção abaixo)
3. Cria a subpasta `assets/` e coloca lá as imagens
4. **Importante:** o campo `meta.template` dentro do `content.json` tem de ser exactamente igual ao nome da pasta (ex: se a pasta é `cir`, então `meta.template` é `"cir"`)
5. Faz commit e push para `main`
6. Pede ao dev para adicionar o novo template ao painel de admin

---

## Estrutura completa do content.json

Cada campo está marcado como **obrigatório** ou **opcional** (pode ser `null`).

```json
{
  "meta": {
    "template": "nome-da-pasta",           ← OBRIGATÓRIO — deve ser igual ao nome da pasta
    "title": "Nome do curso — Subtítulo"   ← OBRIGATÓRIO — aparece no separador do browser
  },
  "theme": {
    "primaryColor": "#F5A623",             ← OBRIGATÓRIO — cor principal (botões, títulos)
    "bgDark": "#0D0D0D",                   ← OBRIGATÓRIO — fundo das secções escuras
    "bgLight": "#FFFFFF",                  ← OBRIGATÓRIO — fundo das secções claras
    "darkCard": "#1A1A1A",                 ← OBRIGATÓRIO — fundo dos cards
    "darkCardBorder": "#2A2A2A"            ← OBRIGATÓRIO — bordas dos cards
  },
  "logo": "assets/logo.png",              ← OBRIGATÓRIO — caminho relativo à pasta do nicho
  "hero": {
    "headline": "Frase principal...",      ← OBRIGATÓRIO
    "subheadline": "Para quem é...",       ← OBRIGATÓRIO
    "videoUrl": null,                      ← OPCIONAL — URL do vídeo (YouTube embed ou null)
    "videoThumbnail": null,                ← OPCIONAL — imagem de capa do vídeo ou null
    "ctaLabel": "Quero entrar",            ← OBRIGATÓRIO — texto do botão
    "stats": [                             ← OBRIGATÓRIO — 2 a 3 estatísticas de credibilidade
      { "value": "10.000+", "label": "Alunos na ArrowPlus" }
    ]
  },
  "whatIs": {
    "title": "O que é o [nome]?",          ← OBRIGATÓRIO
    "points": ["ponto 1", "ponto 2"],      ← OBRIGATÓRIO — 2 a 4 pontos explicativos
    "quote": "Frase de impacto"            ← OPCIONAL — citação ou tagline final
  },
  "whatContains": {
    "title": "O que inclui",               ← OBRIGATÓRIO
    "items": [                             ← OBRIGATÓRIO — 3 a 6 itens do que está incluído
      { "title": "Nome do item", "desc": "Descrição breve" }
    ]
  },
  "curriculum": null,                     ← OPCIONAL — null se não houver módulos estruturados
  "forWho": {
    "title": "Este curso é para si?",      ← OBRIGATÓRIO
    "yes": ["item 1", "item 2"],           ← OBRIGATÓRIO — 4 a 6 perfis de cliente ideal
    "no": ["item 1", "item 2"]             ← OBRIGATÓRIO — 3 a 5 perfis de quem NÃO deve comprar
  },
  "outcomes": {
    "title": "O que vai conseguir",        ← OBRIGATÓRIO
    "items": [                             ← OBRIGATÓRIO — resultados concretos (3 a 5)
      { "highlight": "palavra em destaque", "rest": "resto da frase" }
    ],
    "promise": "Frase de garantia"         ← OBRIGATÓRIO — pode usar <b>negrito</b>
  },
  "costOfNotStarting": {
    "title": "Quanto custa não começar?",  ← OBRIGATÓRIO
    "items": [                             ← OBRIGATÓRIO — 3 consequências de não agir
      { "icon": "🕐", "title": "Título", "desc": "Descrição" }
    ],
    "tagline": "Frase de fechamento"       ← OBRIGATÓRIO
  },
  "bio": {
    "name": "Nome do instrutor",           ← OBRIGATÓRIO
    "photo": "assets/foto.jpg",            ← OBRIGATÓRIO — caminho relativo
    "paragraphs": ["parágrafo 1", "..."]   ← OBRIGATÓRIO — 3 a 5 parágrafos de bio
  },
  "faq": null,                            ← OPCIONAL — null se não houver FAQ, ou:
  "contact": {
    "title": "Tem alguma dúvida?",         ← OBRIGATÓRIO
    "team": [                              ← OBRIGATÓRIO — 1 a 3 membros da equipa
      { "photo": "assets/foto.jpg", "name": "Nome" }
    ],
    "email": "geral@arrowplus.pt",         ← OBRIGATÓRIO
    "whatsapp": "+351 928 060 052",        ← OBRIGATÓRIO — formato de exibição
    "whatsappNumber": "351928060052"       ← OBRIGATÓRIO — só números, sem espaços
  },
  "pricing": {
    "ctaTitle": "Título da secção de preço",   ← OBRIGATÓRIO
    "ctaSubtitle": "Subtítulo explicativo",    ← OBRIGATÓRIO
    "originalPriceMultiplier": 1.54,           ← OBRIGATÓRIO — multiplicador do preço riscado
    "installments": "ou 3x de 99,67€",         ← OBRIGATÓRIO — texto das prestações
    "ctaLabel": "Quero começar agora",          ← OBRIGATÓRIO — texto do botão final
    "benefits": ["benefício 1", "benefício 2"] ← OBRIGATÓRIO — 4 a 7 itens incluídos
  }
}
```

---

## Formatação de texto nos campos

Nos campos de texto podes usar HTML inline básico:

| Formatação | Código | Resultado |
|---|---|---|
| Negrito | `<b>palavra</b>` | **palavra** |
| Itálico | `<i>palavra</i>` | *palavra* |
| Destaque amarelo | `<mark>palavra</mark>` | destaque |
| Quebra de linha | `\n` | nova linha (usado nas FAQs) |

---

## Assets (imagens)

- Coloca as imagens em `<nicho>/assets/`
- Formatos recomendados: **WebP** (preferido) ou **JPG/PNG**
- Tamanho máximo por imagem: **500KB**
- No `content.json`, referencia com caminho relativo: `"assets/logo.png"`
- Otimiza antes de fazer upload: [squoosh.app](https://squoosh.app)

---

---

# 🤖 INSTRUÇÕES PARA O AGENTE IA

> Esta secção destina-se ao assistente de IA (Antigravity). Quando o cliente pede para criar ou editar uma landing page, o agente deve ler estas instruções antes de escrever qualquer conteúdo.

---

## ANTES DE COMEÇAR

1. **Lê sempre este README na íntegra** antes de criar ou editar qualquer `content.json`
2. **Confirma o nome da pasta** que o cliente quer criar/editar — esse nome vai para `meta.template`
3. **Pede ao cliente o máximo de informação** antes de inventar: preço, nome do curso, público-alvo, bio do instrutor, o que está incluído, garantias
4. **Se o cliente fornecer material de referência** (screenshots, URL, PDF, texto), usa-o como base — não inventes conteúdo que não foi fornecido
5. **Nunca inventes o preço** — se não for fornecido, usa `null` nos campos de preço

---

## REGRAS DE CONTEÚDO

### Língua e tom
- Escreve sempre em **Português de Portugal** (não brasileiro)
- Trata o leitor por **"si"** e **"seu/sua"** — nunca "você" ou "seu/sua" em estilo brasileiro
- Tom: **profissional mas acessível** — como um consultor sénior a falar com um cliente adulto
- Evita superlativos vazios: ~~"incrível"~~, ~~"fantástico"~~, ~~"o melhor do mercado"~~
- Usa linguagem de **transformação e resultados**, não de features

### Headline do hero
- Deve conter uma **promessa concreta e específica** (o que o cliente vai conseguir)
- Idealmente menciona um **prazo ou condição** ("em 360 dias", "sem sair de casa")
- Máximo 2 frases
- Podes usar `<mark>texto</mark>` para destacar a parte mais importante
- ❌ Mau: "O melhor curso de investimento imobiliário"
- ✅ Bom: "Compre o seu primeiro imóvel para investimento nos próximos 360 dias com segurança, aplicando a minha fórmula passo por passo"

### Secção forWho (É para si?)
- **SIM** — descreve o cliente ideal com especificidade: situação actual, motivações, limitações
- **NÃO** — inclui sempre quem procura resultados rápidos sem esforço, e quem já domina o tema
- Cada item deve ser uma frase completa, não só uma palavra
- ❌ Mau: `"Iniciantes"`
- ✅ Bom: `"Quer começar a investir mas não sabe por onde começar"`

### Bio do instrutor
- Deve seguir um **arco narrativo**: experiência → problema que viu no mercado → solução que criou
- 3 a 5 parágrafos
- Inclui credenciais concretas (anos de experiência, número de alunos, resultados)
- Termina com a razão pessoal de ter criado este produto

### FAQ
- Se o cliente fornece FAQs, usa-as. Se não, cria 5 a 8 perguntas baseadas nas **objecções mais comuns** de compra:
  - Quanto tempo tenho de acesso?
  - É certificado?
  - E se não gostar?
  - Preciso de conhecimentos prévios?
  - Como funciona o acesso?
  - É adequado para a minha situação?
- Respostas directas, sem rodeios, max 3 frases cada

### costOfNotStarting (Custo de não começar)
- 3 itens que descrevem consequências **reais e concretas** de não tomar acção
- Usa emojis relevantes no campo `icon`
- Evita culpabilizar — o tom é de urgência empática, não pressão

---

## O QUE NUNCA FAZER

- ❌ Usar `lorem ipsum` ou texto de placeholder
- ❌ Inventar preços, datas, estatísticas ou credenciais
- ❌ Omitir campos obrigatórios (ver lista acima) — se não tiveres info, pede ao cliente
- ❌ Usar `markdown` dentro de campos JSON (ex: `**negrito**`) — usa HTML: `<b>negrito</b>`
- ❌ Usar aspas duplas dentro de strings JSON sem escapar: usa `\"` ou reformula a frase
- ❌ Deixar o campo `meta.template` diferente do nome da pasta
- ❌ Criar campos que não existem na estrutura — o template React não os vai renderizar
- ❌ Usar nomes de ficheiros de imagens que não existem na pasta `assets/`

---

## CHECKLIST ANTES DE FAZER COMMIT

- [ ] `meta.template` é igual ao nome da pasta
- [ ] Todos os campos obrigatórios estão preenchidos (ou com `null` se opcionais)
- [ ] O JSON é válido (sem vírgulas a mais, sem aspas por fechar)
- [ ] Não há texto em Português do Brasil
- [ ] Os caminhos das imagens em `assets/` são ficheiros que realmente existem
- [ ] Os campos `whatsapp` e `whatsappNumber` estão coerentes (mesmo número, formatos diferentes)
- [ ] O `originalPriceMultiplier` faz sentido (ex: `1.54` → preço riscado é 54% acima do real)

---

## PROMPT SUGERIDO PARA O CLIENTE USAR

Quando o cliente quiser criar ou editar uma landing page, deve usar este prompt base:

```
Lê as instruções no README do academia-landings antes de começar.

Quero [criar / editar] a landing page do nicho "[nome-da-pasta]".

Informações do curso:
- Nome: [nome completo do curso]
- Instrutor: [nome]
- Preço: [valor em €]
- Duração/acesso: [ex: 360 dias, acesso vitalício]
- Público-alvo: [quem é o cliente ideal]
- O que está incluído: [lista do que o aluno recebe]
- Cor principal do branding: [código hex ou descrição]

[Opcional] Material de referência: [cola aqui textos, ou menciona ficheiros na pasta referencia-gits/]

[Se editar] Quero alterar especificamente: [descreve o que mudar]
```
