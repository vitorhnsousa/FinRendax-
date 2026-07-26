# Guia de Setup - FinRendax

## 📋 Pré-requisitos

- **Node.js**: v18.0.0 ou superior
- **npm**: v9.0.0 ou superior (ou yarn)
- **Docker**: para desenvolvimento local com banco de dados
- **Git**: para controle de versão

### Verificar instalação
```bash
node --version
npm --version
docker --version
```

## 🚀 Setup Inicial

### 1. Clone o Repositório
```bash
git clone https://github.com/vitorhnsousa/FinRendax-.git
cd FinRendax-
```

### 2. Setup do Monorepo
```bash
npm install
```

## 🔧 Backend Setup

### 1. Instalar Dependências
```bash
cd backend
npm install
```

### 2. Variáveis de Ambiente
```bash
cp .env.example .env
```

Configure o `.env`:
```
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/finrendax

# JWT
JWT_SECRET=sua_chave_secreta_super_segura
JWT_REFRESH_SECRET=sua_chave_de_refresh_super_segura

# External APIs
ALPHA_VANTAGE_KEY=sua_api_key
IEX_CLOUD_KEY=sua_api_key

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=seu_email@gmail.com
SMTP_PASS=sua_senha

# Stripe (opcional)
STRIPE_SECRET_KEY=sua_stripe_key

# Redis
REDIS_URL=redis://localhost:6379

# Node Environment
NODE_ENV=development
```

### 3. Banco de Dados
```bash
# Com Docker Compose (recomendado)
docker-compose up -d

# Ou setup local do PostgreSQL
# Criar banco: createdb finrendax

# Executar migrations
npm run db:migrate

# Seed inicial (opcional)
npm run db:seed
```

### 4. Rodar Backend
```bash
npm run dev
```

Backend estará em: `http://localhost:3001`

## 💻 Frontend Web Setup

### 1. Instalar Dependências
```bash
cd ../web
npm install
```

### 2. Variáveis de Ambiente
```bash
cp .env.local.example .env.local
```

Configure:
```
NEXT_PUBLIC_API_URL=http://localhost:3001/api
NEXT_PUBLIC_WS_URL=ws://localhost:3001
```

### 3. Rodar Aplicação
```bash
npm run dev
```

Web estará em: `http://localhost:3000`

## 📱 Mobile Setup

### 1. Instalar Dependências
```bash
cd ../mobile
npm install
```

### 2. Variáveis de Ambiente
```bash
cp .env.example .env
```

Configure:
```
API_URL=http://localhost:3001/api
WS_URL=ws://localhost:3001
```

### 3. Rodar Aplicação

#### Com Expo Go (mais rápido)
```bash
npx expo start

# Escanear QR code com seu celular
```

#### Simulador Android
```bash
npx expo start
# Pressione 'a' no terminal
```

#### Simulador iOS (Mac)
```bash
npx expo start
# Pressione 'i' no terminal
```

#### Build APK (Android)
```bash
npx eas build --platform android
```

#### Build IPA (iOS)
```bash
npx eas build --platform ios
```

## 🐳 Docker Compose (Completo)

Para rodar toda a stack com Docker:

```bash
# Na raiz do projeto
docker-compose up -d

# Verificar containers
docker-compose ps

# Ver logs
docker-compose logs -f backend

# Parar tudo
docker-compose down
```

## ✅ Verificações

### Backend
```bash
cd backend

# Lint
npm run lint

# Testes
npm run test

# Build
npm run build
```

### Web
```bash
cd web

# Lint
npm run lint

# Type check
npm run type-check

# Build
npm run build
```

### Mobile
```bash
cd mobile

# Lint
npm run lint

# Type check
npm run type-check
```

## 🗄️ Banco de Dados

### Criar banco
```bash
createdb finrendax
```

### Executar migrations
```bash
npm run db:migrate
```

### Revert migration
```bash
npm run db:rollback
```

### Seed do banco
```bash
npm run db:seed
```

### Reset completo (⚠️ CUIDADO)
```bash
npm run db:reset
```

## 🔌 APIs Externas

### Alpha Vantage (Cotações de Ações)
1. Acesse: https://www.alphavantage.co/
2. Crie uma conta
3. Copie sua API Key
4. Adicione ao `.env`: `ALPHA_VANTAGE_KEY=sua_key`

### IEX Cloud (Dados de Mercado)
1. Acesse: https://iexcloud.io/
2. Crie uma conta
3. Copie seu token
4. Adicione ao `.env`: `IEX_CLOUD_KEY=seu_token`

## 🔍 Verificação Final

```bash
# 1. Backend
curl http://localhost:3001/health

# 2. Web
open http://localhost:3000

# 3. Mobile
# Verificar no simulador/dispositivo

# 4. Banco
psql -h localhost -U postgres -d finrendax -c "SELECT version();"
```

## 🆘 Troubleshooting

### "Port already in use"
```bash
# Linux/Mac
lsof -ti:3001 | xargs kill -9

# Windows
netstat -ano | findstr :3001
taskkill /PID <PID> /F
```

### "Cannot connect to database"
```bash
# Verificar se PostgreSQL está rodando
docker-compose ps

# Verificar logs
docker-compose logs postgres
```

### "CORS error"
- Verifique `NEXT_PUBLIC_API_URL` no `.env.local`
- Verifique CORS_ORIGINS no `.env` do backend

### "npm install fails"
```bash
# Limpar cache
npm cache clean --force

# Deletar node_modules
rm -rf node_modules package-lock.json

# Reinstalar
npm install
```

## 📚 Próximos Passos

1. ✅ Leia [ARCHITECTURE.md](./ARCHITECTURE.md)
2. ✅ Configure as APIs externas
3. ✅ Rode os testes: `npm run test`
4. ✅ Comece a desenvolver!

## 🚀 Comandos Úteis

```bash
# Desenvolvimento
npm run dev              # Todos os serviços
npm run dev:backend     # Só backend
npm run dev:web         # Só web
npm run dev:mobile      # Só mobile

# Testes
npm run test            # Todos os testes
npm run test:watch      # Watch mode

# Build
npm run build           # Build para produção
npm run build:all       # Build tudo

# Linting
npm run lint            # Lint tudo
npm run lint:fix        # Lint e corrigir

# Docker
docker-compose up       # Iniciar
docker-compose down     # Parar
docker-compose logs     # Ver logs
```

---

Sucesso! 🎉 Se tiver problemas, abra uma issue no GitHub.
