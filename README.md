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

```json
{
  "meta": {
    "template": "nome-da-pasta",           ← OBRIGATÓRIO — deve ser igual ao nome da pasta
    "title": "Nome do curso — Subtítulo"   ← OBRIGATÓRIO — aparece no separador do browser
  },
  "theme": {
    "primaryColor": "#F5A623",             ← OBRIGATÓRIO — cor principal
    "bgDark": "#0D0D0D",                   ← OBRIGATÓRIO — fundo das secções escuras
    "bgLight": "#FFFFFF",                  ← OBRIGATÓRIO — fundo das secções claras
    "darkCard": "#1A1A1A",                 ← OBRIGATÓRIO — fundo dos cards
    "darkCardBorder": "#2A2A2A",           ← OBRIGATÓRIO — bordas dos cards
    "fontUrl": "https://fonts.googleapis.com/css2?family=Outfit:wght@400;700&display=swap", ← OPCIONAL — para importar fonte do Google Fonts
    "fontFamily": "'Outfit', sans-serif"   ← OPCIONAL — para aplicar a fonte importada
  },
  "logo": "assets/logo.png",              ← OBRIGATÓRIO — caminho relativo à pasta do nicho
  "hero": {
    "headline": "...",                     ← OBRIGATÓRIO
    "subheadline": "...",                  ← OBRIGATÓRIO
    "videoUrl": null,                      ← OPCIONAL — URL do vídeo ou null
    "videoThumbnail": null,                ← OPCIONAL — imagem de capa do vídeo ou null
    "ctaLabel": "...",                     ← OBRIGATÓRIO — texto do botão
    "stats": [                             ← OBRIGATÓRIO — 2 a 3 estatísticas
      { "value": "10.000+", "label": "Alunos na ArrowPlus" }
    ]
  },
  "whatIs": {
    "title": "...",                        ← OBRIGATÓRIO
    "points": ["...", "..."],              ← OBRIGATÓRIO — array de strings
    "quote": "..."                         ← OPCIONAL — pode ser omitido ou null
  },
  "whatContains": {
    "title": "...",                        ← OBRIGATÓRIO
    "items": [                             ← OBRIGATÓRIO
      { "title": "...", "desc": "..." }
    ]
  },
  "curriculum": null,                     ← OPCIONAL — null se não existir, ou ver estrutura abaixo
  "forWho": {
    "title": "...",                        ← OBRIGATÓRIO
    "yes": ["...", "..."],                 ← OBRIGATÓRIO — array de strings
    "no": ["...", "..."]                   ← OBRIGATÓRIO — array de strings
  },
  "outcomes": {
    "title": "...",                        ← OBRIGATÓRIO
    "items": [                             ← OBRIGATÓRIO
      { "highlight": "...", "rest": "..." }
    ],
    "promise": "..."                       ← OBRIGATÓRIO — pode usar <b>negrito</b>
  },
  "costOfNotStarting": {
    "title": "...",                        ← OBRIGATÓRIO
    "items": [                             ← OBRIGATÓRIO — 3 cards
      { "icon": "🕐", "title": "...", "desc": "..." }
    ],
    "tagline": "..."                       ← OBRIGATÓRIO
  },
  "bio": {
    "name": "...",                         ← OBRIGATÓRIO
    "photo": "assets/foto.jpg",            ← OBRIGATÓRIO
    "paragraphs": ["...", "..."]           ← OBRIGATÓRIO — array de parágrafos
  },
  "faq": null,                            ← OPCIONAL — null se não existir, ou ver estrutura abaixo
  "contact": {
    "title": "...",                        ← OBRIGATÓRIO
    "team": [                              ← OBRIGATÓRIO
      { "photo": "assets/foto.jpg", "name": "..." }
    ],
    "email": "geral@arrowplus.pt",         ← OBRIGATÓRIO
    "whatsapp": "+351 928 060 052",        ← OBRIGATÓRIO — formato de exibição
    "whatsappNumber": "351928060052"       ← OBRIGATÓRIO — só dígitos, sem espaços ou +
  },
  "pricing": {
    "ctaTitle": "...",                     ← OBRIGATÓRIO
    "ctaSubtitle": "...",                  ← OBRIGATÓRIO
    "originalPriceMultiplier": 1.54,       ← OBRIGATÓRIO — ex: 1.54 = preço riscado é 54% acima
    "installments": "...",                 ← OBRIGATÓRIO — ex: "ou 3x de 99,67€"
    "ctaLabel": "...",                     ← OBRIGATÓRIO — texto do botão final
    "benefits": ["...", "..."]             ← OBRIGATÓRIO — array de strings
  }
}
```

### Estrutura do `curriculum` (quando não é null)
```json
{
  "title": "...",
  "modules": [
    {
      "number": "Módulo 01",
      "title": "Nome do módulo",
      "lessons": [
        { "title": "Nome da aula", "duration": "12 min" }
      ]
    }
  ]
}
```

### Estrutura do `faq` (quando não é null)
```json
{
  "title": "Perguntas Frequentes",
  "items": [
    { "q": "Pergunta?", "a": "Resposta." }
  ]
}
```

### Como funciona `outcomes.items`
Cada item é renderizado na página como: *"Vai ter um **[highlight]** [rest]"*
```json
{ "highlight": "palavra em destaque", "rest": "resto da frase" }
```

---

## Formatação de texto nos campos

Nos campos de texto podes usar HTML inline básico:

| Formatação | Código |
|---|---|
| Negrito | `<b>palavra</b>` |
| Itálico | `<i>palavra</i>` |
| Destaque | `<mark>palavra</mark>` |
| Quebra de linha | `\n` |

**Não usar Markdown** (`**negrito**`, `## título`) — não é renderizado.

---

## Assets (imagens)

- Coloca as imagens em `<nicho>/assets/`
- Formatos recomendados: **WebP** (preferido) ou **JPG/PNG**
- Tamanho máximo por imagem: **500KB**
- No `content.json`, referencia com caminho relativo: `"assets/logo.png"`
- Otimiza antes de fazer upload: [squoosh.app](https://squoosh.app)

---

# 🤖 INSTRUÇÕES PARA O AGENTE IA

> Esta secção destina-se ao assistente de IA (Antigravity). Ler sempre antes de criar ou editar qualquer `content.json`.

---

## Princípio fundamental

**O conteúdo é sempre fornecido pelo cliente — nunca inventado.** O material de origem pode ser:
- Screenshots do site ou landing page real do nicho
- Texto copiado diretamente pelo cliente
- Ficheiros na pasta `referencia-gits/` (código ou repositório do nicho original)
- Instruções directas do cliente

O papel do agente é **mapear esse conteúdo para a estrutura correcta do `content.json`**, respeitando a arquitectura do template.

---

## Arquitectura do template

O template visual renderiza secções fixas com base nos campos do `content.json`:

| Campo | Secção na página | Comportamento se ausente (`null`) |
|---|---|---|
| `meta` | Metadados (browser) | ❌ Obrigatório para a aba |
| `theme` | Cores globais e fontes | ❌ Obrigatório para design |
| `logo` | Logo no topo | ✅ Omitido se `null` |
| `hero` | Abertura — headline, vídeo, stats, botão | ✅ Omitido se `null` |
| `whatIs` | "O que é?" — lista de pontos | ✅ Omitido se `null` |
| `whatContains` | "O que inclui?" — cards | ✅ Omitido se `null` |
| `curriculum` | Módulos e aulas | ✅ Omitido se `null` |
| `forWho` | "É para si?" — SIM / NÃO | ✅ Omitido se `null` |
| `outcomes` | Resultados numerados | ✅ Omitido se `null` |
| `costOfNotStarting` | Custo de não agir | ✅ Omitido se `null` |
| `bio` | Bio do instrutor | ✅ Omitido se `null` |
| `faq` | Accordion de perguntas | ✅ Omitido se `null` |
| `contact` | Email e WhatsApp | ✅ Omitido se `null` |
| `pricing` | Secção de preço + CTA final | ✅ Omitido se `null` |

> **NOTA IMPORTANTE:** O template é 100% dinâmico. **QUALQUER secção pode ser definida como `null` ou simplesmente omitida** se não existir no conteúdo fornecido para aquele nicho (ex: um nicho pode não ter `faq`, outro pode não ter `curriculum` ou `costOfNotStarting`). Além disso, deves sempre configurar a fonte (`fontUrl` e `fontFamily`) se o cliente pedir ou se o nicho de referência tiver uma fonte distinta.

---

## Regras técnicas obrigatórias

1. **`meta.template` = nome exacto da pasta** (ex: pasta `cir` → `"template": "cir"`)
2. **Não usar Markdown nas strings** — só HTML inline: `<b>`, `<i>`, `<mark>`
3. **Aspas dentro de strings** → escapar com `\"` ou reformular a frase
4. **Caminhos de imagens** → sempre relativos: `"assets/nome.jpg"` (nunca absolutos)
5. **`whatsappNumber`** → só dígitos, sem `+`, espaços ou hífens: `"351928060052"`
6. **Secções opcionais sem conteúdo** → definir como `null`, nunca como `{}` ou `[]`
7. **Validar o JSON** antes de commitar — [jsonlint.com](https://jsonlint.com)

---

## Checklist antes de commitar

- [ ] JSON válido (sem vírgulas a mais, sem strings abertas)
- [ ] `meta.template` igual ao nome da pasta
- [ ] Todos os campos obrigatórios preenchidos com conteúdo real (não strings vazias `""`)
- [ ] Secções opcionais sem conteúdo definidas como `null`
- [ ] Caminhos de imagens correspondem a ficheiros que existem em `assets/`
- [ ] `whatsappNumber` sem caracteres especiais
- [ ] Nenhum Markdown nas strings — só HTML inline
