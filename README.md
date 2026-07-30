# Controle de Vendas — Comissões

Sistema simples para registrar vendas e calcular automaticamente a comissão (padrão: **1,5%** sobre o valor líquido de cada venda). A taxa é ajustável na própria interface.

## Funcionalidades

- Registro de vendas (data, produto/cliente, valor líquido)
- Cálculo automático da comissão a partir da taxa configurada
- Totais gerais e filtro por mês
- Dados salvos automaticamente no navegador (`localStorage`) — não há back-end nem banco de dados

## Rodando localmente

Pré-requisitos: [Node.js](https://nodejs.org/) 18 ou superior.

```bash
npm install
npm run dev
```

Abra o endereço mostrado no terminal (normalmente `http://localhost:5173`).

## Gerando a versão de produção

```bash
npm run build
npm run preview
```

Os arquivos finais ficam na pasta `dist/`.

## Publicando (GitHub Pages, Vercel, Netlify)

Qualquer uma dessas opções funciona bem para este projeto, pois ele não precisa de servidor/back-end:

- **Vercel / Netlify**: conecte o repositório do GitHub e use o comando de build `npm run build` com a pasta de saída `dist`.
- **GitHub Pages**: rode `npm run build`, publique o conteúdo de `dist/` na branch `gh-pages` (pode usar a ferramenta [`gh-pages`](https://www.npmjs.com/package/gh-pages) para automatizar).

## Observação sobre os dados

Como os dados ficam salvos em `localStorage`, eles existem apenas no navegador/dispositivo onde o sistema foi usado. Se quiser acessar as mesmas vendas em vários dispositivos, será necessário adicionar um back-end (ex: Supabase, Firebase) — posso ajudar com isso se for útil.

## Estrutura do projeto

```
controle-vendas/
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    └── index.css
```
