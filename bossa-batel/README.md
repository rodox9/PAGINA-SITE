# Apartamento mobiliado no Batel

Landing page do apartamento mobiliado para alugar no Batel — Rua Dr. Pedrosa, 445, Curitiba/PR.

Atendimento exclusivo pela **Bossa Experiência Imobiliária** via WhatsApp: `+55 41 99535-1000`.

## Stack

- HTML único (sem framework, sem build, sem dependências)
- CSS inline + Google Fonts (Inter)
- Vanilla JS pra galeria, lightbox e formulário → WhatsApp

## Estrutura

```
.
├── index.html          # página principal
├── img/                # fotos do imóvel (16 fotos)
│   ├── sala-01..05.jpg
│   ├── cozinha-01..02.jpg
│   ├── quarto-01..04.jpg
│   ├── lavanderia-01.jpg
│   ├── banheiro-01..02.jpg
│   └── varanda-01..02.jpg
├── vercel.json         # config para Vercel
└── README.md
```

## Deploy local

Basta abrir `index.html` no navegador.

## Deploy Vercel

1. Suba este repositório para o GitHub
2. Em [vercel.com/new](https://vercel.com/new), importe o repositório
3. Vercel detecta automaticamente — clique em **Deploy**

A página vai ficar em `https://<nome-do-projeto>.vercel.app`.

## Como editar

- **Telefone WhatsApp**: edite a constante `CONFIG.phone` no `<script>` do `index.html`
- **Texto da mensagem**: `CONFIG.propertyShort` e `CONFIG.propertyLong`
- **Fotos**: substitua os arquivos em `img/` mantendo o nome
- **Conteúdo**: edite diretamente as seções no `index.html`
