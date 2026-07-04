# academia-landings

Repositório de conteúdo das landing pages de venda da ArrowPlus Academy.

## Como funciona

Cada pasta corresponde a um nicho/landing page. Edita os ficheiros `content.json` para atualizar os textos, secções e FAQ. Quando fazeres push para `main`, a academy é automaticamente reconstruída pelo Vercel em ~2 minutos.

**Não precisas de tocar no código da academy.**

## Estrutura

```
academia-landings/
  ├── pii360/
  │   ├── content.json    ← edita aqui os textos e conteúdo
  │   └── assets/         ← imagens (logo, fotos, etc.)
  ├── nicho2/
  │   ├── content.json
  │   └── assets/
  └── README.md
```

## Como editar uma landing page

1. Clona este repositório: `git clone https://github.com/itarrowplus/academia-landings.git`
2. Edita o ficheiro `content.json` da landing page que queres alterar
3. Faz commit e push para `main`
4. Aguarda ~2 minutos — a academy atualiza automaticamente

## Adicionar um novo nicho

1. Cria uma nova pasta com o nome do nicho (ex: `nicho5/`)
2. Copia a estrutura de `pii360/` como base
3. Edita o `content.json` com o novo conteúdo
4. No painel de admin da academy, vai ao curso correspondente e seleciona o novo template

## Assets (imagens)

Coloca as imagens em `<nicho>/assets/`. Formatos recomendados: WebP ou JPG. Tamanho máximo por imagem: 500KB.
