<p align="center">
<a href="https://www.fiap.com.br/"><img src="public/assets/fiapinhos.png" alt="FIAP - Faculdade de Informática e Administração Paulista" border="0" width="30%"></a>
</p>
<h1 align="center">💰🎮 StreamLedger — Dashboard Financeiro para Streamers</h1>

<p align="center">
<img src="https://img.shields.io/badge/NEXT_FIAP_2026-1%C2%BA_lugar-FFD700?style=for-the-badge" />
<a href="https://github.com/FiapinhosProjects/StreamLedger/actions/workflows/ci.yml"><img src="https://github.com/FiapinhosProjects/StreamLedger/actions/workflows/ci.yml/badge.svg" /></a>
<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</p>

<p align="center">
<i>Organize suas finanças de streaming de forma simples, visual e estratégica.</i>
</p>

<p align="center">
<a href="https://stream-ledger-ruddy.vercel.app/"><b>🔗 Ver Demo Online</b></a>
</p>

---

## 🏆 Reconhecimento

O StreamLedger foi o **vencedor do 1º lugar no NEXT FIAP 2026**, a feira de tecnologia e inovação da FIAP, na categoria do curso de Sistemas de Informação.

---

## 🎯 O Problema

O universo do streaming cresce a cada ano, mas muitos criadores enfrentam dificuldades com:

- 📊 Controle financeiro desorganizado
- 💸 Falta de visão sobre receitas e despesas do canal
- 📉 Dificuldade em planejar investimentos e crescimento
- 🤯 Informações espalhadas em diversas plataformas

---

## 🚀 A Solução

O **StreamLedger** reúne em um único ambiente tudo o que um streamer precisa para entender e controlar sua vida financeira:

| Feature | Descrição |
|---------|-----------|
| 📈 Dashboard | Métricas principais: faturamento, custos e lucro |
| 💵 Receitas | Registro de receitas de plataformas de streaming |
| 🧾 Despesas | Controle de gastos relacionados ao canal |
| 📋 Movimentações | Lista completa de transações financeiras |
| 📝 Cadastro | Formulário para registrar novas transações |
| 📊 Gráficos | Receitas, despesas, tendência e projeção de crescimento (Chart.js) |
| 🎯 Metas | Acompanhamento de metas financeiras do canal |
| 🤖 Chatbot | Assistente que interpreta comandos em linguagem natural |
| 📤 Exportação | Relatórios em PDF e planilha |
| 🎮 Top Games | Jogos em alta na Twitch integrados ao dashboard |
| ♿ Acessibilidade | Menu de acessibilidade com ajustes persistentes |
| 🔐 Segurança | Verificação de idade, consentimento parental e login gov.br |
| 📱 PWA | Instalável no celular, com service worker |

---

## 🎨 Design

- 🌑 **Dark Mode** com tons neon verdes
- 🎮 Layout moderno inspirado no universo gamer
- 📱 Componentes responsivos com foco em legibilidade

---

## 🛠 Como Executar

Pré-requisitos: **Node.js 22** e npm.

```bash
git clone https://github.com/FiapinhosProjects/StreamLedger.git
cd StreamLedger
npm install
npm run dev
```

Acesse `http://localhost:3000`.

### Scripts

| Comando | Descrição |
|---------|-----------|
| `npm run dev` | Servidor de desenvolvimento |
| `npm run build` | Build de produção |
| `npm start` | Sobe o build de produção |
| `npm run lint` | ESLint |
| `npm test` | Testes com Vitest (185 testes) |
| `npm run test:coverage` | Testes com relatório de cobertura |

---

## 📁 Estrutura do Projeto

```
├── public/
│   ├── assets/              # Imagens, ícones e vídeo
│   ├── manifest.json        # Manifesto PWA
│   └── sw.js                # Service worker
├── src/
│   ├── app/
│   │   ├── (app)/           # Páginas autenticadas (dashboard, receitas, despesas)
│   │   ├── (auth)/          # Login e verificação de idade
│   │   ├── (marketing)/     # Páginas públicas (home, sobre, newsletter, pesquisa)
│   │   ├── api/             # Rotas de API (chatbot, Twitch)
│   │   ├── globals.css
│   │   └── layout.tsx       # Layout raiz
│   ├── components/
│   │   ├── a11y/            # Menu de acessibilidade
│   │   ├── auth/            # Verificação de idade e consentimento
│   │   ├── chatbot/         # Assistente virtual
│   │   ├── layout/          # Navbar, Footer, Sidebar
│   │   ├── modals/          # Modais de ação (criar, deletar, duplicar, exportar)
│   │   ├── providers/       # Providers globais (acessibilidade, segurança, PWA)
│   │   └── ui/              # Cards, gráficos, tabelas, toast
│   ├── hooks/               # Custom hooks (transações, câmbio, máscaras...)
│   └── lib/                 # Cálculos, formatação, exportação, validação, storage
├── next.config.ts
├── package.json
└── tsconfig.json
```

---

## ✅ Qualidade

- **185 testes automatizados** com Vitest e Testing Library
- **CI no GitHub Actions**: lint, testes e build a cada push
- **TypeScript** em todo o projeto, com ESLint configurado

Quer contribuir? Veja o [guia de contribuição](CONTRIBUTING.md).

---

## 👨‍🎓 Integrantes — Equipe Fiapinhos

| Nome | LinkedIn |
|------|----------|
| Bruna Sousa | [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/brunasousasantos/) |
| Davi Simione | [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/davi-simione-01127830b/) |
| Caio Leme | [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/caiobertaglia/) |
| Gabriel Kott | [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabriel-kott-3494342ab/) |
| Gabriele Lopes | [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gabrielelopes1925/) |

## 👩‍🏫 Tutor

| Nome | LinkedIn |
|------|----------|
| Lucas Gonzalez | [![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/profgonzalez/) |

---

<p align="center">
<b>© 2026 StreamLedger — FIAP</b>
</p>
