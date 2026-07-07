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
  │       ├── logo.png
  │       ├── artur-mariano.jpg
  │       └── ...
  ├── nicho2/                    ← adicionar mais nichos aqui
  │   ├── content.json
  │   └── assets/
  └── README.md
```

---

## Como editar uma landing page existente

1. Abre este repositório no teu editor (ou no Antigravity)
2. Abre o ficheiro `content.json` do nicho que queres alterar (ex: `pii360/content.json`)
3. Edita os textos, FAQs, cores, etc.
4. Faz commit e push para `main`
5. Aguarda ~2 minutos — a academia atualiza automaticamente

### Exemplos de edições comuns

| O que queres alterar | Onde editar no content.json |
|---|---|
| Título principal da página | `hero.headline` |
| Subtítulo / tagline | `hero.subheadline` |
| Texto do botão de compra | `hero.ctaLabel` ou `pricing.ctaLabel` |
| Cores / branding | `theme.primaryColor`, `theme.bgDark`, etc. |
| Perguntas frequentes (FAQ) | `faq.items` — array de `{ "q": "...", "a": "..." }` |
| Curriculum / módulos | `curriculum.modules` |
| Benefícios na secção de preço | `pricing.benefits` |
| Bio do instrutor | `bio.paragraphs` |
| Contactos | `contact.email`, `contact.whatsapp` |

---

## Estrutura do content.json

Cada `content.json` tem as seguintes secções (todas opcionais excepto `meta` e `theme`):

| Secção | Descrição |
|---|---|
| `meta` | Template e título da página |
| `theme` | Cores do branding (primary, backgrounds, cards) |
| `logo` | Caminho para o logo (relativo à pasta do nicho) |
| `hero` | Headline, subtítulo, vídeo, estatísticas, botão CTA |
| `whatIs` | Secção "O que é?" com pontos numerados e citação |
| `whatContains` | Secção "O que contém?" com cards de features |
| `curriculum` | Módulos e aulas com duração |
| `forWho` | Secção "É para si?" com listas SIM/NÃO |
| `outcomes` | Secção "Quem será você depois?" com resultados |
| `costOfNotStarting` | Secção de urgência "Quanto custa não começar?" |
| `bio` | Bio do instrutor com foto e parágrafos |
| `faq` | Perguntas Frequentes (accordion) |
| `contact` | Contactos da equipa (email, WhatsApp, fotos) |
| `pricing` | Secção final de preço, benefícios e CTA |

### Formatação de texto

Nos campos de texto podes usar HTML básico inline:
- `<b>negrito</b>` → **negrito**
- `<i>itálico</i>` → *itálico*
- `<mark>destaque</mark>` → destaque com fundo
- `\n` → quebra de linha (nas FAQs)

---

## Como adicionar um novo nicho

1. Cria uma nova pasta com o nome do nicho (ex: `pii30/`)
2. Copia o `content.json` de `pii360/` como base
3. Cria a subpasta `assets/` e coloca lá as imagens
4. Edita o `content.json` com o conteúdo do novo nicho
5. Faz commit e push para `main`
6. **Na academia**: pede ao dev para registar o novo template no código e no painel de admin

---

## Assets (imagens)

- Coloca as imagens em `<nicho>/assets/`
- Formatos recomendados: **WebP** (preferido) ou **JPG**
- Tamanho máximo por imagem: **500KB**
- No `content.json`, referencia-as com caminho relativo: `"assets/logo.png"`
- Otimiza antes de fazer upload: [squoosh.app](https://squoosh.app) ou [tinypng.com](https://tinypng.com)

---

## Usar o Antigravity para editar

Se utilizares o Antigravity (AI coding assistant), abre este repositório como workspace e usa os prompts abaixo para editar ou criar landing pages.

### Prompts prontos para usar

#### 📝 Editar textos de uma landing page existente

```
Abre o ficheiro pii360/content.json e altera o seguinte:
- O headline do hero para: "[novo texto aqui]"
- A FAQ "O programa dura quanto tempo?" para: "[nova resposta]"
- Adiciona um novo item na FAQ com pergunta "[pergunta]" e resposta "[resposta]"
Depois faz commit e push para main.
```

#### 🎨 Alterar cores / branding

```
Abre o ficheiro pii360/content.json e altera as cores do tema:
- primaryColor para "#FF6B00" (laranja)
- bgDark para "#1A1A2E" (azul escuro)
Faz commit com mensagem "style: update pii360 brand colors" e push para main.
```

#### ➕ Criar uma landing page nova a partir do template existente

```
Cria uma nova landing page para o nicho "pii30". 
1. Copia a pasta pii360/ para uma nova pasta chamada pii30/
2. Edita o content.json com o seguinte conteúdo:
   - Título: "[título do curso]"
   - Headline: "[headline]"
   - [inclui aqui toda a informação: módulos, FAQs, bio, preço, etc.]
3. Ajusta as referências de assets se necessário
4. Faz commit e push para main
```

#### 📋 Criar landing page a partir de screenshots ou URL

```
Preciso de criar uma nova landing page para o nicho "[nome]".
Aqui estão os screenshots / URL do site de referência: [anexa screenshots]
Cria o content.json com todas as secções visíveis nos screenshots:
textos, FAQs, curriculum, benefícios, bio, contactos, etc.
Usa a mesma estrutura do pii360/content.json como base.
Cria a pasta [nome]/ com o content.json e a subpasta assets/.
Depois faz commit e push para main.
```

#### ✏️ Edição rápida de FAQ

```
No ficheiro [nicho]/content.json, na secção faq.items:
- Altera a resposta da pergunta "[pergunta existente]" para: "[nova resposta]"
- Remove a pergunta "[pergunta a remover]"
- Adiciona no final: { "q": "[nova pergunta]", "a": "[nova resposta]" }
Commit e push.
```

---

## Perguntas Frequentes (sobre este repo)

**P: Preciso de saber programar para editar?**
R: Não. Só precisas de editar texto dentro do ficheiro `content.json`. A estrutura JSON é simples — texto entre aspas.

**P: Quanto tempo demora a ver as alterações online?**
R: Cerca de 2 minutos após o push para `main`.

**P: Posso estragar a academia ao editar aqui?**
R: Não. Este repositório contém apenas conteúdo. Se o JSON ficar inválido (ex: falta uma vírgula), a academia usa a última versão válida em cache.

**P: Como adiciono uma imagem nova?**
R: Coloca a imagem na pasta `<nicho>/assets/` e no `content.json` referencia-a como `"assets/nome-da-imagem.jpg"`.
