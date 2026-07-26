# FinRendax - Educação Financeira & Renda Extra 📚💰

**FinRendax** é um aplicativo completo de educação financeira que combina aprendizado gamificado, ferramentas de investimento, acompanhamento de ações em tempo real e oportunidades de renda extra.

## 🎯 Funcionalidades Principais

### 📚 Educação Financeira
- **Video-Aulas**: Conteúdo em vídeo estruturado sobre finanças pessoais
- **Cursos Interativos**: Módulos de aprendizado progressivos
- **Glossário Financeiro**: Definições de termos e conceitos
- **Artigos e Conteúdos**: Blog com dicas e análises

### 🎮 Gamificação (Estilo Duolingo)
- **Sistema de Pontos**: Ganhe XP ao completar lições
- **Streaks**: Mantenha sua sequência diária de aprendizado
- **Badges e Achievements**: Desbloqueie conquistas
- **Leaderboard**: Compita com outros usuários
- **Quizzes Interativos**: Teste seus conhecimentos

### 💼 Simulador de Investimentos
- **Portfólio Virtual**: Simule investimentos sem risco
- **Múltiplos Ativos**: Ações, fundos, criptomoedas, títulos
- **Análise de Rentabilidade**: Calcule ROI e performance
- **Histórico de Transações**: Acompanhe movimentações

### 📊 Planilha Financeira
- **Controle de Gastos**: Categorize e analise despesas
- **Orçamento Mensal**: Crie metas de gastos por categoria
- **Relatórios Detalhados**: Gráficos e estatísticas
- **Exportação de Dados**: Baixe em CSV/PDF

### 📈 Acompanhamento de Ações em Tempo Real
- **Cotações Live**: Dados em tempo real do mercado
- **Watchlist Personalizada**: Acompanhe seus ativos favoritos
- **Alertas de Preço**: Notificações quando preço atinge limite
- **Análise Técnica**: Gráficos com indicadores
- **Notícias de Mercado**: Feeds de notícias financeiras

### 💡 Oportunidades de Renda Extra
- **Marketplace**: Visualize oportunidades de renda
- **Freelance**: Conexão com plataformas de freelancing
- **Dropshipping**: Guias e recursos
- **Affiliate Marketing**: Programas de afiliação
- **Criptomoedas**: Mining, staking, airdrops
- **Buscador de Promos**: Cashback, cupons e descontos

### 📱 Recursos Gerais
- **Autenticação**: Login seguro com email/social
- **Perfil do Usuário**: Dados pessoais e histórico
- **Notificações Push**: Lembretes e alertas importantes
- **Sincronização**: Dados sincronizados entre web e mobile
- **Modo Offline**: Acesse conteúdo offline (mobile)

## 🏗️ Estrutura do Projeto

```
FinRendax/
├── backend/                    # API Backend
│   ├── src/
│   │   ├── modules/           # Módulos de funcionalidades
│   │   │   ├── auth/
│   │   │   ├── courses/
│   │   │   ├── investments/
│   │   │   ├── portfolio/
│   │   │   ├── stocks/
│   │   │   ├── finance/
│   │   │   ├── gamification/
│   │   │   ├── opportunities/
│   │   │   └── notifications/
│   │   ├── services/          # Serviços externos
│   │   │   ├── market-data/
│   │   │   ├── email/
│   │   │   └── payment/
│   │   ├── models/            # Modelos de dados
│   │   ├── middleware/
│   │   ├── utils/
│   │   └── config/
│   ├── tests/
│   ├── .env.example
│   ├── package.json
│   └── Dockerfile
│
├── web/                        # Frontend Web (React/Next.js)
│   ├── src/
│   │   ├── components/        # Componentes reutilizáveis
│   │   ├── pages/             # Páginas da aplicação
│   │   ├── screens/           # Telas principais
│   │   ├── services/          # API calls
│   │   ├── store/             # Estado global
│   │   ├── hooks/
│   │   ├── utils/
│   │   ├── styles/
│   │   └── assets/
│   ├── public/
│   ├── tests/
│   ├── package.json
│   └── next.config.js
│
├── mobile/                     # App Mobile (React Native)
│   ├── src/
│   │   ├── components/
│   │   ├── screens/
│   │   ├── navigation/
│   │   ├── services/
│   │   ├── store/
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── assets/
│   ├── app.json
│   ├── package.json
│   └── eas.json
│
├── docs/                       # Documentação
│   ├── API.md
│   ├── ARCHITECTURE.md
│   ├── SETUP.md
│   └── CONTRIBUTING.md
│
├── .github/
│   ├── workflows/             # CI/CD
│   └── ISSUE_TEMPLATE/
│
├── docker-compose.yml
├── .gitignore
└── package.json (monorepo)
```

## 🚀 Tech Stack Recomendado

### Backend
- **Runtime**: Node.js v18+
- **Framework**: Express.js / NestJS
- **Banco de Dados**: PostgreSQL (relacional) + Redis (cache)
- **ORM**: Prisma ou TypeORM
- **Real-time**: WebSockets (Socket.io) ou Supabase Realtime
- **Autenticação**: JWT + Refresh Tokens
- **APIs Externas**: Alpha Vantage, IEX Cloud (cotações), Stripe (pagamentos)

### Frontend Web
- **Framework**: Next.js 14+ (App Router)
- **UI Library**: Shadcn/ui ou Material-UI
- **Charts**: Recharts ou Chart.js
- **State Management**: Zustand ou Redux Toolkit
- **Real-time**: Socket.io client
- **Forms**: React Hook Form + Zod

### Mobile
- **Framework**: React Native + Expo (ou Bare Workflow)
- **Navigation**: React Navigation
- **UI**: NativeBase ou React Native Paper
- **State**: Zustand ou Redux
- **Charts**: react-native-chart-kit
- **Storage**: AsyncStorage + Realm
- **Push Notifications**: Expo Notifications

### DevOps
- **Containerização**: Docker
- **Orquestração**: Docker Compose (dev) / Kubernetes (prod)
- **CI/CD**: GitHub Actions
- **Hospedagem**: AWS / DigitalOcean / Vercel (web)
- **Banco de Dados**: PostgreSQL hospedado

## 📋 Roadmap

### Fase 1: MVP (2-3 meses)
- [ ] Sistema de autenticação
- [ ] Módulo de cursos (básico)
- [ ] Simulador de investimentos (v1)
- [ ] Planilha financeira (básica)
- [ ] Web e Mobile básicos

### Fase 2: Core Features (2-3 meses)
- [ ] Acompanhamento de ações em tempo real
- [ ] Gamificação completa
- [ ] Módulo de renda extra
- [ ] Notificações push
- [ ] Análise técnica

### Fase 3: Expansão (2-3 meses)
- [ ] Integrações com APIs de payment
- [ ] Community features
- [ ] Premium plans
- [ ] Analytics avançado
- [ ] Machine Learning (recomendações)

### Fase 4: Otimizações (ongoing)
- [ ] Performance
- [ ] Segurança
- [ ] UX/UI refinements
- [ ] Suporte ao usuário

## 🛠️ Setup Inicial

### Pré-requisitos
- Node.js 18+
- Docker & Docker Compose
- Git

### Instalação

```bash
# Clone o repositório
git clone https://github.com/vitorhnsousa/FinRendax-.git
cd FinRendax-

# Setup Monorepo
npm install

# Backend
cd backend
npm install
cp .env.example .env
npm run dev

# Em outro terminal - Web
cd web
npm install
npm run dev

# Em outro terminal - Mobile
cd mobile
npm install
npx expo start
```

Veja [SETUP.md](./docs/SETUP.md) para instruções detalhadas.

## 📚 Documentação

- [Arquitetura do Projeto](./docs/ARCHITECTURE.md)
- [API Documentation](./docs/API.md)
- [Como Contribuir](./CONTRIBUTING.md)
- [Guia de Setup](./docs/SETUP.md)

## 🤝 Como Contribuir

Veja [CONTRIBUTING.md](./CONTRIBUTING.md) para detalhes sobre como contribuir.

## 📄 Licença

MIT License - veja LICENSE.md

## 👨‍💻 Autor

- **Vitor Sousa** - [@vitorhnsousa](https://github.com/vitorhnsousa)

## 📞 Contato & Suporte

- Email: [seu-email@example.com]
- Issues: [GitHub Issues](https://github.com/vitorhnsousa/FinRendax-/issues)

---

**FinRendax** - Transformando vidas através da educação financeira 🚀
