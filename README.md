# 🐷 Kewallet — Guia de Instalação

Seu app de finanças pessoais com IA, pronto para o celular.

---

## 📁 Estrutura do projeto

```
kewallet/
├── index.html       ← o app completo
├── manifest.json    ← configuração PWA (ícone, nome)
├── vercel.json      ← configuração do Vercel
└── icons/           ← pasta para os ícones (crie manualmente)
    ├── icon-192.png
    └── icon-512.png
```

---

## 🎨 Criar os ícones (opcional mas recomendado)

1. Acesse https://favicon.io/favicon-generator/
2. Escreva **K** como letra, escolha uma cor de fundo verde (#22c98a) e texto escuro
3. Baixe e coloque os arquivos `android-chrome-192x192.png` e `android-chrome-512x512.png` na pasta `icons/` renomeando para `icon-192.png` e `icon-512.png`

---

## 🚀 Subir no GitHub

1. Acesse https://github.com/new
2. Crie um repositório chamado `kewallet` (público ou privado)
3. Dentro da pasta `kewallet/` no seu computador, abra o terminal e rode:

```bash
git init
git add .
git commit -m "primeiro commit - Kewallet"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/kewallet.git
git push -u origin main
```

> Substitua `SEU_USUARIO` pelo seu nome de usuário do GitHub.

---

## ☁️ Publicar no Vercel

1. Acesse https://vercel.com e faça login com sua conta GitHub
2. Clique em **"Add New Project"**
3. Selecione o repositório `kewallet`
4. Clique em **"Deploy"** (sem mudar nenhuma configuração)
5. Em 1 minuto você terá o link: `kewallet.vercel.app` ou similar

---

## 📱 Instalar no celular como app

### Android (Chrome):
1. Abra o link do Vercel no Chrome
2. Toque nos 3 pontinhos (menu)
3. Selecione **"Adicionar à tela inicial"**
4. Confirme — o Kewallet aparece como app!

### iPhone (Safari):
1. Abra o link no Safari
2. Toque no ícone de **compartilhar** (quadrado com seta)
3. Selecione **"Adicionar à Tela de Início"**
4. Confirme — app instalado!

---

## 🔑 API da IA (para leitura de prints)

A funcionalidade de leitura de prints usa a IA da Anthropic.
Para funcionar, você precisa de uma chave de API:

1. Acesse https://console.anthropic.com
2. Crie uma conta gratuita
3. Gere uma API Key em **"API Keys"**
4. No arquivo `index.html`, localize a linha que contém:
   ```
   headers: { 'Content-Type': 'application/json' },
   ```
   E adicione sua chave:
   ```
   headers: {
     'Content-Type': 'application/json',
     'x-api-key': 'SUA_CHAVE_AQUI',
     'anthropic-version': '2023-06-01'
   },
   ```

> ⚠️ Para uso pessoal isso funciona. Para compartilhar com outras pessoas, é melhor criar um backend para proteger sua chave.

---

## ✨ Funcionalidades

- 📊 Dashboard com saldo, entradas, saídas e guardado
- 🚨 Alertas automáticos de teto de gastos
- 📸 Leitura de prints com IA (notificações, Pix, extratos)
- 🎯 Metas de economia com progresso visual
- 💳 Controle de parcelamentos
- 📈 Gráficos de gastos por categoria
- 🤖 Análise financeira personalizada com IA
- 💡 Dicas diárias para guardar dinheiro
- 📱 Funciona como app no celular (PWA)

---

Feito com ❤️ para o Kew
