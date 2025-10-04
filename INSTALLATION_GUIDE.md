# Guia de Instalação e Configuração do Projeto Full-Stack

Este guia detalha os passos necessários para configurar, executar e implantar o projeto full-stack, que inclui um backend em Node.js/Express e um frontend em HTML/CSS/JS puro. O projeto demonstra autenticação (email/senha e Google OAuth), envio de e-mails via Nodemailer e integração de pagamentos com Stripe.

## 1. Visão Geral do Projeto

O objetivo deste projeto é fornecer uma base didática para o desenvolvimento full-stack, cobrindo funcionalidades essenciais como:

*   **Autenticação de Usuários**: Cadastro, login com email/senha e integração com Google OAuth 2.0.
*   **Segurança**: Uso de JWT para tokens de sessão e bcrypt para hash de senhas.
*   **Envio de E-mails**: Integração com Nodemailer para envio de e-mails transacionais (ex: confirmação de cadastro).
*   **Processamento de Pagamentos**: Integração com a API do Stripe para simular transações financeiras.
*   **Frontend Responsivo**: Interface de usuário construída com HTML, CSS e JavaScript puros, sem frameworks, para facilitar o entendimento.

## 2. Pré-requisitos

Antes de iniciar a configuração, certifique-se de ter os seguintes softwares instalados em seu sistema:

*   **Node.js**: Versão 14.x ou superior. Pode ser baixado em [nodejs.org](https://nodejs.org/).
*   **npm** (Node Package Manager): Geralmente vem junto com a instalação do Node.js.
*   **Git**: Para clonar o repositório do projeto. Pode ser baixado em [git-scm.com](https://git-scm.com/).
*   **Conta Google Cloud Platform**: Necessária para configurar o Google OAuth 2.0.
*   **Conta Stripe**: Necessária para configurar a integração de pagamentos.
*   **Conta Gmail (ou outro provedor SMTP)**: Necessária para configurar o envio de e-mails via Nodemailer.

## 3. Configuração do Ambiente

Siga os passos abaixo para configurar o projeto em sua máquina local.

### 3.1. Clonar o Repositório

Abra seu terminal ou prompt de comando e execute o seguinte comando para clonar o projeto:

```bash
git clone <URL_DO_REPOSITORIO>
cd fullstack-project
```

### 3.2. Instalar Dependências do Backend

Navegue até o diretório `backend` e instale as dependências:

```bash
cd backend
npm install
```

### 3.3. Instalar Dependências do Frontend

Navegue até o diretório `frontend` e instale as dependências (se houver, neste projeto não há `package.json` no frontend, mas é uma boa prática):

```bash
cd ../frontend
# Se houver um package.json no frontend, execute:
# npm install
```

## 4. Configuração do Backend

O backend requer a configuração de variáveis de ambiente para funcionar corretamente.

### 4.1. Variáveis de Ambiente (`.env`)

No diretório `backend`, crie um arquivo chamado `.env` e preencha-o com as seguintes variáveis. Você pode usar o arquivo `.env.example` como modelo.

```dotenv
PORT=3000
NODE_ENV=development

# JWT Secret
JWT_SECRET=sua_chave_secreta_jwt_aqui
JWT_EXPIRES_IN=1h

# Google OAuth 2.0
GOOGLE_CLIENT_ID=seu_client_id_google
GOOGLE_CLIENT_SECRET=seu_client_secret_google
GOOGLE_CALLBACK_URL=http://localhost:3000/api/auth/google/callback

# Email (Nodemailer - Exemplo com Gmail)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=seu_email@gmail.com
EMAIL_PASS=sua_senha_de_aplicativo_gmail
EMAIL_FROM=seu_email@gmail.com

# Stripe Payments
STRIPE_SECRET_KEY=sk_test_sua_chave_secreta_stripe
STRIPE_PUBLISHABLE_KEY=pk_test_sua_chave_publica_stripe

# Frontend URL (para CORS e redirecionamentos)
FRONTEND_URL=http://localhost:8080
```

**Explicação das Variáveis:**

*   `PORT`: Porta em que o servidor backend será executado.
*   `NODE_ENV`: Ambiente de execução (ex: `development`, `production`).
*   `JWT_SECRET`: Uma string longa e aleatória usada para assinar os tokens JWT. **Mantenha-a segura e nunca a exponha.**
*   `JWT_EXPIRES_IN`: Tempo de expiração dos tokens JWT (ex: `1h`, `7d`).
*   `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_CALLBACK_URL`: Credenciais obtidas no Google Cloud Platform para autenticação OAuth. O `GOOGLE_CALLBACK_URL` deve corresponder ao URL de redirecionamento configurado no GCP.
*   `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USER`, `EMAIL_PASS`, `EMAIL_FROM`: Configurações para o Nodemailer. Para Gmail, `EMAIL_PASS` deve ser uma [senha de aplicativo](https://support.google.com/accounts/answer/185833) gerada no Google, não a senha da sua conta principal.
*   `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`: Chaves de API obtidas no painel do Stripe. Use as chaves de teste para desenvolvimento.
*   `FRONTEND_URL`: O URL do seu frontend, usado para configurar o CORS e redirecionamentos após autenticação.

### 4.2. Obtenção de Credenciais

#### Google OAuth 2.0

1.  Acesse o [Google Cloud Console](https://console.cloud.google.com/).
2.  Crie um novo projeto ou selecione um existente.
3.  No menu de navegação, vá para **APIs e Serviços > Credenciais**.
4.  Clique em **Criar Credenciais > ID do cliente OAuth**.
5.  Selecione **Aplicativo da Web** como tipo de aplicativo.
6.  Adicione `http://localhost:8080` (ou o URL do seu frontend) em **URIs de JavaScript autorizados**.
7.  Adicione `http://localhost:3000/api/auth/google/callback` (ou o URL do seu backend) em **URIs de redirecionamento autorizados**.
8.  Copie o **ID do Cliente** e o **Segredo do Cliente** para o seu arquivo `.env`.

#### Stripe Payments

1.  Acesse o [Dashboard do Stripe](https://dashboard.stripe.com/).
2.  Certifique-se de que o modo de teste esteja ativado (toggle no canto superior direito).
3.  No menu lateral, vá para **Desenvolvedores > Chaves de API**.
4.  Copie a **Chave publicável** (`pk_test_...`) e a **Chave secreta** (`sk_test_...`) para o seu arquivo `.env`.

#### Envio de E-mail (Gmail com Senha de Aplicativo)

1.  Acesse as [Configurações de Segurança da sua Conta Google](https://myaccount.google.com/security).
2.  Certifique-se de que a **Verificação em duas etapas** esteja ativada.
3.  Procure por **Senhas de app** (ou Senhas de aplicativo).
4.  Gere uma nova senha de aplicativo para o seu aplicativo. Copie esta senha para a variável `EMAIL_PASS` no seu arquivo `.env`.

## 5. Configuração do Frontend

O frontend é um aplicativo estático em HTML/CSS/JS. Ele se comunica com o backend através de requisições HTTP.

### 5.1. URL do Backend

No arquivo `frontend/js/config.js` (ou similar, se criado), certifique-se de que a `API_BASE_URL` aponte para o seu backend. Por padrão, será `http://localhost:3000/api`.

```javascript
// frontend/js/config.js
const APP_CONFIG = {
    API_BASE_URL: "http://localhost:3000/api",
    // Outras configurações...
};
```

## 6. Executando o Projeto

### 6.1. Iniciar o Backend

No diretório `backend`, execute:

```bash
npm start
# Ou para desenvolvimento com nodemon (reinicia automaticamente):
npm run dev
```

O servidor backend estará rodando em `http://localhost:3000` (ou na porta configurada em `PORT`).

### 6.2. Iniciar o Frontend

Como o frontend é estático, você pode abri-lo diretamente no navegador ou usar um servidor web simples.

#### Opção 1: Abrir diretamente no navegador

Navegue até o arquivo `frontend/index.html` em seu explorador de arquivos e abra-o com seu navegador preferido. O URL será algo como `file:///caminho/para/seu/projeto/frontend/index.html`.

**Nota**: Para algumas funcionalidades (como requisições AJAX e Google OAuth), pode ser necessário servir o frontend através de um servidor HTTP para evitar problemas de CORS e segurança do navegador. A opção 2 é recomendada.

#### Opção 2: Usar um servidor HTTP simples (Recomendado)

Você pode usar o `http-server` do Node.js para servir o frontend. Se não tiver, instale globalmente:

```bash
npm install -g http-server
```

Então, no diretório `frontend`, execute:

```bash
http-server -p 8080
```

O frontend estará acessível em `http://localhost:8080`.

## 7. Implantação (Exemplo com Render.com)

Para implantar o projeto em um ambiente de produção, você precisará de um provedor de hospedagem. Este exemplo usa o [Render.com](https://render.com/), mas os princípios são aplicáveis a outros serviços como Heroku, Vercel, AWS, etc.

### 7.1. Implantação do Backend (Node.js)

1.  **Crie um novo serviço web no Render**: Conecte seu repositório Git.
2.  **Configurações de Build**: Defina o comando de build como `npm install` e o comando de início como `npm start`.
3.  **Variáveis de Ambiente**: Adicione todas as variáveis do seu arquivo `.env` (JWT_SECRET, GOOGLE_CLIENT_ID, STRIPE_SECRET_KEY, etc.) como variáveis de ambiente no Render. **É crucial que `FRONTEND_URL` seja o URL do seu frontend implantado e `GOOGLE_CALLBACK_URL` seja o URL do seu backend implantado seguido de `/api/auth/google/callback`**.
4.  **Domínios Autorizados**: No Google Cloud Console e no Stripe Dashboard, atualize os URIs de redirecionamento e domínios autorizados para incluir o URL do seu backend e frontend implantados.

### 7.2. Implantação do Frontend (Estático)

1.  **Crie um novo serviço de site estático no Render**: Conecte seu repositório Git.
2.  **Configurações de Build**: Defina o comando de build como `npm run build` (se você tivesse um processo de build) ou deixe em branco se for apenas HTML/CSS/JS puro. O diretório de publicação deve ser `frontend`.
3.  **Variáveis de Ambiente**: Se o seu frontend tiver um `config.js` ou similar, certifique-se de que `API_BASE_URL` aponte para o URL do seu backend implantado.

## 8. Testando as Funcionalidades

Após a configuração e execução, você pode testar as funcionalidades:

*   **Cadastro e Login**: Crie uma nova conta com email/senha ou use o login com Google.
*   **Dashboard**: Explore as seções de perfil, e-mail e pagamentos.
*   **Envio de E-mail**: Na seção de e-mail, preencha os campos e envie um e-mail de teste.
*   **Pagamentos**: Na seção de pagamentos, selecione um produto e use os [cartões de teste do Stripe](https://stripe.com/docs/testing) para simular uma transação.

## 9. Solução de Problemas Comuns

*   **Erros de CORS**: Verifique se `FRONTEND_URL` está configurado corretamente no `.env` do backend e se o URL do frontend está correto no `config.js` do frontend.
*   **Falha no Google OAuth**: Verifique se `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` e `GOOGLE_CALLBACK_URL` estão corretos e correspondem às configurações no Google Cloud Console.
*   **Falha no Envio de E-mail**: Certifique-se de que `EMAIL_USER` e `EMAIL_PASS` estão corretos e que você está usando uma senha de aplicativo para Gmail, se aplicável.
*   **Falha no Stripe**: Verifique se `STRIPE_SECRET_KEY` e `STRIPE_PUBLISHABLE_KEY` estão corretos e se você está usando as chaves de teste no ambiente de desenvolvimento.

--- 

**Autor**: Manus AI
**Data**: 01 de Outubro de 2025

