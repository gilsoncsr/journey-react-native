# React Native Journey App

Aplicação mobile desenvolvida com React Native durante o NLW Journey da Rocketseat.

## 🚀 Tecnologias

### Mobile

- **React Native**: Framework para aplicações mobile
- **TypeScript**: Superset JavaScript com tipagem estática
- **Expo**: Plataforma para desenvolvimento React Native
- **NativeWind**: Tailwind CSS para React Native
- **React Navigation**: Navegação entre telas
- **AsyncStorage**: Armazenamento local

### Server

- **Node.js**: Runtime JavaScript
- **TypeScript**: Superset JavaScript com tipagem estática
- **Prisma**: ORM para banco de dados
- **PostgreSQL**: Banco de dados

## 📁 Estrutura do Projeto

```
journey-react-native/
├── mobile/        # Aplicação React Native
│   ├── src/       # Código fonte
│   ├── assets/    # Imagens e recursos
│   ├── package.json # Dependências
│   ├── app.json   # Configuração Expo
│   ├── babel.config.js # Configuração Babel
│   ├── metro.config.js # Configuração Metro
│   └── tailwind.config.js # Configuração Tailwind
└── server/        # Backend da aplicação
    ├── src/       # Código fonte da API
    ├── prisma/    # Schemas e migrações do banco
    ├── package.json # Dependências
    └── tsconfig.json # Configuração TypeScript
```

## ⚙️ Configuração

### Mobile

1. **Navegue para a pasta mobile:**

   ```bash
   cd mobile
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

3. **Execute o projeto:**
   ```bash
   npm start
   ```

### Server

1. **Navegue para a pasta server:**

   ```bash
   cd server
   ```

2. **Instale as dependências:**

   ```bash
   npm install
   ```

3. **Configure o banco de dados:**

   ```bash
   npx prisma migrate dev
   ```

4. **Execute em desenvolvimento:**
   ```bash
   npm run dev
   ```

## 🎯 Funcionalidades

- **Mobile**: Interface mobile para o projeto Journey
- **Server**: API para gerenciamento de dados
- **Navegação**: Entre telas da aplicação
- **Design**: Interface responsiva com NativeWind
- **Banco**: Persistência com PostgreSQL

## 📱 Plataformas

- Android
- iOS
- Web (via Expo)

## 🌐 Endpoints

A API estará disponível em `http://localhost:3333`

## 📝 Licença

Este projeto foi desenvolvido durante o NLW Journey da Rocketseat.
