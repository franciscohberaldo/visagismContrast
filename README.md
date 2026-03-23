# Contraste Pessoal · Visagismo

Ferramenta profissional de análise de contraste pessoal usando o método da escala cinza.

## Deploy na Vercel

### Opção 1 — Via GitHub (recomendado)

1. Crie um repositório no GitHub e suba estes arquivos
2. Acesse [vercel.com](https://vercel.com) e faça login
3. Clique em **"Add New Project"**
4. Importe o repositório do GitHub
5. O Vite será detectado automaticamente — clique **Deploy**
6. Pronto! Sua URL estará em `seu-projeto.vercel.app`

### Opção 2 — Via Vercel CLI

```bash
# Instale a CLI
npm i -g vercel

# Na pasta do projeto, instale dependências
npm install

# Teste local
npm run dev

# Deploy
vercel
```

### Opção 3 — Deploy manual (sem Git)

```bash
npm install
npm run build
vercel deploy --prebuilt
```

## Desenvolvimento local

```bash
npm install
npm run dev
```

Acesse `http://localhost:5173`

## Tecnologias

- Vite + React 18
- CSS-in-JS (inline styles)
- Instrument Sans + Newsreader (Google Fonts)
- Canvas API para dessaturação e análise de cores
- WhatsApp Web API para compartilhamento
