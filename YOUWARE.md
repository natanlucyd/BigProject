# YOUWARE.md - BeSmart App

Este arquivo fornece orientações ao YOUWARE Agent (youware.com) ao trabalhar com código neste repositório.

## Visão Geral do Projeto

**BeSmart App** é uma aplicação web moderna de autenticação e dashboard construída com React, TypeScript, Firebase e Tailwind CSS. O aplicativo oferece um sistema completo de autenticação de usuários com Firebase e um dashboard interativo com múltiplas abas.

## Status do Projeto

- **Tipo**: Aplicação Web React + TypeScript com Firebase Authentication
- **Ponto de Entrada**: `src/main.tsx` (entrada da aplicação React)
- **Sistema de Build**: Vite 7.0.0
- **Sistema de Estilização**: Tailwind CSS 3.4.17
- **Autenticação**: Firebase Authentication 11.2.0
- **Roteamento**: React Router DOM 6.30.1
- **Animações**: Framer Motion 11.0.8

## Características Principais

### Sistema de Autenticação Firebase
- Login com email e senha
- Cadastro de novos usuários
- Proteção de rotas autenticadas
- Gerenciamento de sessão automático
- Logout seguro

### Dashboard Interativo
O dashboard possui 4 abas principais:

1. **Início**: Visão geral com cards de acesso rápido às funcionalidades
2. **Perfil**: Exibe informações do usuário (email, ID, data de criação)
3. **Pesquisa**: Interface de busca com categorias (Documentos, Imagens, Vídeos, Outros)
4. **Configurações**: Preferências de notificações, modo escuro e gerenciamento de conta

### Design e Estilização
- **Esquema de Cores**: Purple/Roxo profundo (purple-50 a purple-900)
- **Gradientes**: Transições suaves from-purple-50 to-purple-100
- **Componentes**: Cards arredondados, sombras sutis, efeitos hover
- **Responsividade**: Design adaptável para desktop e mobile
- **Animações**: Transições suaves com Framer Motion

## Arquitetura do Projeto

### Estrutura de Diretórios

```
src/
├── lib/
│   └── firebase.ts          # Configuração do Firebase
├── pages/
│   ├── LoginPage.tsx        # Página de login
│   ├── CadastroPage.tsx     # Página de cadastro
│   └── DashboardPage.tsx    # Dashboard principal com abas
├── components/
│   └── ProtectedRoute.tsx   # Componente de proteção de rotas
├── assets/
│   └── besmart-logo.png     # Logo da aplicação
└── App.tsx                  # Componente raiz com roteamento
```

### Fluxo de Roteamento

- `/` - LoginPage (redireciona para /dashboard se autenticado)
- `/cadastro` - CadastroPage (redireciona para /dashboard se autenticado)
- `/dashboard` - DashboardPage (protegido, requer autenticação)
- `/*` - Redireciona para `/`

### Componentes Principais

#### LoginPage (`src/pages/LoginPage.tsx`)
- Formulário de login com email e senha
- Validação e feedback de erros
- Navegação para página de cadastro
- Redirecionamento automático após login bem-sucedido

#### CadastroPage (`src/pages/CadastroPage.tsx`)
- Formulário de cadastro com validação
- Senha mínima de 6 caracteres
- Feedback de sucesso/erro
- Redirecionamento automático para login após cadastro

#### DashboardPage (`src/pages/DashboardPage.tsx`)
- Header com logo e botão de logout
- Navegação por abas (Início, Perfil, Pesquisa, Configurações)
- Animações de transição entre abas
- Conteúdo específico para cada aba
- Exibição de dados do usuário logado

#### ProtectedRoute (`src/components/ProtectedRoute.tsx`)
- Componente HOC para proteção de rotas
- Verifica autenticação do usuário
- Exibe loading durante verificação
- Redireciona para login se não autenticado

## Configuração Necessária

### Firebase Setup (OBRIGATÓRIO)

Antes de usar a aplicação, configure suas credenciais do Firebase:

1. Acesse [Firebase Console](https://console.firebase.google.com/)
2. Crie um projeto ou use existente
3. Ative **Authentication > Sign-in method > Email/Password**
4. Copie as credenciais do projeto
5. Edite `src/lib/firebase.ts`:

```typescript
const firebaseConfig = {
  apiKey: "SUA_API_KEY",
  authDomain: "SEU_AUTH_DOMAIN",
  projectId: "SEU_PROJECT_ID",
  storageBucket: "SEU_STORAGE_BUCKET",
  messagingSenderId: "SEU_MESSAGING_SENDER_ID",
  appId: "SEU_APP_ID"
};
```

## Comandos de Desenvolvimento

### Instalação de Dependências
```bash
npm install
```

### Build para Produção
```bash
npm run build
```

O build gera os arquivos otimizados no diretório `dist/`.

## Stack Tecnológico Completo

### Framework e Linguagem
- **React**: 18.3.1 - Biblioteca UI
- **TypeScript**: 5.8.3 - Tipagem estática
- **Vite**: 7.0.0 - Build tool e dev server

### Autenticação e Backend
- **Firebase**: 11.2.0 - Authentication e serviços backend

### Roteamento e Estado
- **React Router DOM**: 6.30.1 - Roteamento SPA
- **Zustand**: 4.4.7 - State management (disponível mas não usado atualmente)

### UI e Estilização
- **Tailwind CSS**: 3.4.17 - Framework CSS
- **Headless UI**: 1.7.18 - Componentes acessíveis
- **Lucide React**: 0.533.0 - Biblioteca de ícones
- **Framer Motion**: 11.0.8 - Biblioteca de animações
- **clsx**: 2.1.0 - Utilitário de classes condicionais

### Ferramentas de Build
- **@vitejs/plugin-react**: 4.5.2 - Plugin React para Vite
- **@youware/vite-plugin-react**: 1.0.2 - Plugin customizado Youware
- **PostCSS**: 8.5.6 - Processador CSS
- **Autoprefixer**: 10.4.21 - Prefixos CSS automáticos

## Padrões de Código

### Componentes React
- Use functional components com hooks
- TypeScript para todas as props e estados
- Organize imports: React, bibliotecas externas, locais
- Nomeie componentes com PascalCase

### Estilização
- Use Tailwind CSS classes utilitárias
- Evite CSS inline exceto para valores dinâmicos
- Mantenha consistência nas cores purple
- Use gradientes para fundos e destaques

### Gerenciamento de Estado
- `useState` para estado local dos componentes
- Firebase `onAuthStateChanged` para estado de autenticação
- Props para comunicação pai-filho
- Context API ou Zustand para estado global (se necessário no futuro)

### Segurança
- Nunca exponha credenciais Firebase no código
- Valide inputs de usuário
- Use `trim()` em emails e senhas
- Implemente feedback adequado de erros

## Recursos Implementados

### Autenticação
- ✅ Login com email/senha
- ✅ Cadastro de novos usuários
- ✅ Logout seguro
- ✅ Proteção de rotas
- ✅ Persistência de sessão
- ✅ Redirecionamento automático

### Interface
- ✅ Design responsivo
- ✅ Animações suaves
- ✅ Loading states
- ✅ Feedback de erros/sucesso
- ✅ Navegação por abas
- ✅ Cards informativos
- ✅ Ícones lucide-react

### Dashboard
- ✅ Aba Início com overview
- ✅ Aba Perfil com dados do usuário
- ✅ Aba Pesquisa com categorias
- ✅ Aba Configurações com preferências
- ✅ Header com logout
- ✅ Transições animadas

## Possíveis Melhorias Futuras

1. **Perfil de Usuário**
   - Upload de foto de perfil
   - Edição de nome de exibição
   - Atualização de email
   - Alteração de senha

2. **Pesquisa**
   - Implementar busca funcional
   - Integrar com Firebase Firestore
   - Filtros e ordenação
   - Histórico de pesquisas

3. **Configurações**
   - Modo escuro funcional
   - Preferências de idioma
   - Notificações reais
   - Exportação de dados

4. **Features Adicionais**
   - Recuperação de senha
   - Autenticação social (Google, etc.)
   - Verificação de email
   - Dashboard analytics
   - Sistema de notificações

## Notas Importantes

- **Não modifique** `index.html` - Entry point Vite crítico
- **Configure Firebase** antes do primeiro uso
- **Execute `npm install`** após clonar o repositório
- **Execute `npm run build`** para build de produção
- Logo está em `src/assets/besmart-logo.png`
- Todas as páginas usam o esquema de cores purple
- Componentes são totalmente tipados com TypeScript

## Troubleshooting

### Build Errors
- Verifique se `npm install` foi executado
- Confirme versões de Node.js compatíveis
- Limpe cache: `rm -rf node_modules package-lock.json && npm install`

### Firebase Errors
- Verifique credenciais em `src/lib/firebase.ts`
- Confirme que Email/Password está ativado no Firebase Console
- Verifique regras de segurança do Firebase

### Routing Issues
- Certifique-se que `BrowserRouter` está no `App.tsx`
- Verifique que todas as rotas estão definidas
- Confirme que `ProtectedRoute` está funcionando

## Referências

- [React Documentation](https://react.dev/)
- [Firebase Auth Documentation](https://firebase.google.com/docs/auth)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [React Router Documentation](https://reactrouter.com/)
- [Framer Motion Documentation](https://www.framer.com/motion/)
