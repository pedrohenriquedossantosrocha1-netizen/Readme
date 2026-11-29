# 📱 App BBPatCare++

> Aplicativo de extencao do Banco do brasil focado em pets

**Disciplina:** Residencia Tecnologica | **Instituição:** Universidade Catolica de Brasilia | **Professor(a):*Gislene Santana* 

**Integrantes:**
- Pedro Henrique dos Santos - [RA/Matrícula]
- Miguel Albuquerque - [RA/Matrícula]
- Pedro  - [RA/Matrícula]
- Pedro  Cardoso de Andrade- [RA/Matrícula]
- Pedro  - [RA/Matrícula]
-   - [RA/Matrícula]
-   - [RA/Matrícula]
-   - [RA/Matrícula]

---

## 📑 Sumário

1. [Sobre o projeto](#-sobre-o-projeto)
2. [Tecnologias utilizadas](#-tecnologias-utilizadas)
3. [Pré-requisitos](#-pré-requisitos)
4. [Como clonar o projeto](#-como-clonar-o-projeto)
5. [Como instalar as dependências](#-como-instalar-as-dependências)
6. [Variáveis de ambiente](#-variáveis-de-ambiente)
7. [Como rodar o projeto localmente](#-como-rodar-o-projeto-localmente)
8. [Estrutura de pastas](#-estrutura-de-pastas)
9. [Problemas comuns](#-problemas-comuns)

---

## 📖 Sobre o projeto

[Descreva em 3 a 5 linhas: qual problema o app resolve, quem é o público e quais são as principais funcionalidades.]

**Principais funcionalidades:**
- [Funcionalidade 1]
- [Funcionalidade 2]
- [Funcionalidade que usa IA. Ex.: chatbot, geração de texto, reconhecimento de imagem]

---

## 🛠 Tecnologias utilizadas

| Camada | Tecnologia |
|---|---|
| Front-end / App | [Ex.: React Native, Flutter, React] |
| Back-end | [Ex.: Node.js + Express, Python + FastAPI] |
| Banco de dados | [Ex.: PostgreSQL, MongoDB, Firebase] |
| Inteligência Artificial | [Ex.: OpenAI API, Google Gemini, Anthropic Claude] |

---

## ✅ Pré-requisitos

Antes de começar, você precisa ter instalado:

- [Git](https://git-scm.com/) (qualquer versão recente)
- [Node.js](https://nodejs.org/) versão **[18 ou superior]** (inclui o npm)
  - *Se o projeto for Python:* [Python](https://www.python.org/) **[3.10 ou superior]**
  - *Se for Flutter:* [Flutter SDK](https://docs.flutter.dev/get-started/install)
- Um editor de código, como o [VS Code](https://code.visualstudio.com/)
- Para testar no celular: app **Expo Go** (Android/iOS) ou um emulador (Android Studio / Xcode) *[ajuste conforme o seu projeto]*
- Uma **chave de API** do serviço de IA usado (veja a seção [Variáveis de ambiente](#-variáveis-de-ambiente))

Para conferir se está tudo instalado:

```bash
git --version
node --version
npm --version
```

---

## 📥 Como clonar o projeto

```bash
# 1. Clone o repositório
git clone https://github.com/[USUARIO]/[NOME-DO-REPOSITORIO].git

# 2. Entre na pasta do projeto
cd [NOME-DO-REPOSITORIO]
```

---

## 📦 Como instalar as dependências

Na raiz do projeto, execute:

```bash
npm install
```

<details>
<summary>Usa outro gerenciador ou linguagem? Clique aqui</summary>

```bash
# Yarn
yarn install

# Python (recomendado usar ambiente virtual)
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows
pip install -r requirements.txt

# Flutter
flutter pub get
```
</details>

> Se o projeto tiver front-end e back-end em pastas separadas, repita o processo em cada uma:
> ```bash
> cd backend && npm install
> cd ../frontend && npm install
> ```

---

## 🔐 Variáveis de ambiente

O projeto usa variáveis de ambiente para guardar **chaves de API e dados sensíveis**. Elas **não ficam no repositório** (o arquivo `.env` está no `.gitignore`).

### Passo a passo

**1.** Copie o arquivo de exemplo:

```bash
cp .env.example .env
```
*(No Windows: `copy .env.example .env`)*

**2.** Abra o `.env` e preencha com os seus valores:

```env
# ===== Inteligência Artificial =====
AI_API_KEY=sua_chave_aqui
AI_MODEL=nome-do-modelo
AI_API_URL=https://url-da-api-de-ia

# ===== Servidor =====
PORT=3000
NODE_ENV=development

# ===== Banco de dados =====
DATABASE_URL=sua_string_de_conexao

# ===== Outros serviços (se houver) =====
# FIREBASE_API_KEY=
# JWT_SECRET=
```

### Descrição das variáveis

| Variável | Obrigatória | Descrição | Exemplo |
|---|---|---|---|
| `AI_API_KEY` | ✅ Sim | Chave de acesso ao serviço de IA | `sk-xxxxxxxx` |
| `AI_MODEL` | ✅ Sim | Modelo de IA utilizado | `[nome-do-modelo]` |
| `AI_API_URL` | ⚪ Não | Endpoint da API (se não usar o padrão do SDK) | `https://...` |
| `PORT` | ⚪ Não | Porta do servidor local (padrão: 3000) | `3000` |
| `DATABASE_URL` | ✅ Sim | String de conexão com o banco de dados | `postgresql://user:senha@localhost:5432/db` |

### Como obter a chave de API

1. Acesse o painel do provedor de IA: **[link do console do serviço, ex.: https://platform.openai.com / https://aistudio.google.com / https://console.anthropic.com]**
2. Crie uma conta ou faça login.
3. Vá até a seção **API Keys** e clique em **Create API Key**.
4. Copie a chave gerada (ela só é exibida uma vez) e cole em `AI_API_KEY` no seu `.env`.

> ⚠️ **Nunca** envie sua chave de API para o GitHub, nem compartilhe em prints ou mensagens. Se a chave vazar, revogue-a no painel e gere outra.
>
> 💡 Alguns provedores oferecem créditos ou plano gratuito para testes. Verifique na página de preços do serviço.

---

## ▶️ Como rodar o projeto localmente

**1.** Confirme que as dependências foram instaladas e o `.env` está preenchido.

**2.** Inicie o projeto:

```bash
npm start
```

<details>
<summary>Outros comandos (ajuste conforme o seu projeto)</summary>

```bash
# Modo desenvolvimento (recarrega ao salvar)
npm run dev

# Back-end e front-end separados (use dois terminais)
cd backend && npm run dev
cd frontend && npm start

# Expo / React Native
npx expo start

# Python / FastAPI
uvicorn main:app --reload

# Flutter
flutter run
```
</details>

**3.** Acesse o app:

- **Web / API:** abra [http://localhost:3000](http://localhost:3000) no navegador
- **Celular (Expo):** escaneie o QR Code exibido no terminal com o app Expo Go
- **Emulador:** pressione `a` (Android) ou `i` (iOS) no terminal

### ✔️ Como saber se funcionou

Ao rodar, você deve ver no terminal algo como:

```
Servidor rodando na porta 3000
```

E, ao usar a funcionalidade de IA no app, a resposta deve ser exibida normalmente.

---

## 📂 Estrutura de pastas

```
[NOME-DO-REPOSITORIO]/
├── src/                # Código-fonte principal
│   ├── components/     # Componentes de interface
│   ├── services/       # Integração com APIs (inclui serviço de IA)
│   ├── routes/         # Rotas da aplicação
│   └── utils/          # Funções auxiliares
├── .env.example        # Modelo das variáveis de ambiente
├── .gitignore
├── package.json        # Dependências e scripts
└── README.md           # Este arquivo
```

*(Ajuste para refletir a estrutura real do projeto.)*

---

## 🧯 Problemas comuns

| Problema | Possível causa e solução |
|---|---|
| `command not found: npm` | Node.js não instalado. Instale pelo site oficial. |
| `Error: Invalid API key` / `401 Unauthorized` | Chave de API errada, expirada ou com espaços extras no `.env`. |
| `Cannot find module ...` | Dependências não instaladas. Rode `npm install` novamente. |
| `EADDRINUSE: port already in use` | Outra aplicação usa a porta. Troque o valor de `PORT` no `.env`. |
| Variáveis do `.env` aparecem como `undefined` | O arquivo precisa se chamar exatamente `.env` e ficar na raiz. Reinicie o projeto após editar. |
| `429 Too Many Requests` | Limite de uso da API de IA atingido. Aguarde ou verifique seu plano. |

---

## 📄 Licença

Projeto desenvolvido para fins acadêmicos. [Opcional: adicione uma licença, ex.: MIT.]
