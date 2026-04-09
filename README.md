# 🚀 Board App

Uma aplicação moderna construída com **Next.js**, utilizando autenticação via GitHub e banco de dados PostgreSQL. Ideal para gerenciar tarefas, boards ou qualquer fluxo organizado de trabalho.

---

## ✨ Tecnologias

* ⚡ Next.js
* 🧠 TypeScript
* 🗄️ PostgreSQL
* 🔐 Better Auth
* 📦 PNPM
* 🐳 Docker

---

## 📦 Configuração do Ambiente

Crie um arquivo `.env` na raiz do projeto com as seguintes variáveis:

```env
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/board"
BETTER_AUTH_SECRET="OUX1BLjyvxb0xihXPZ0vjM0zYGrTHA2M"
BETTER_AUTH_URL="http://localhost:3000"
GITHUB_CLIENT_ID="Ov23XXXXXXXX8F6lg"
GITHUB_CLIENT_SECRET="76885XXXXXXXXXXXXX2c6c"
```

---

## 🔑 Como obter credenciais do GitHub

Para habilitar login com GitHub:

1. Acesse: https://github.com/settings/developers
2. Clique em **"New OAuth App"**
3. Preencha:

   * **Application name**: nome da sua aplicação
   * **Homepage URL**: `http://localhost:3000`
   * **Authorization callback URL**: `http://localhost:3000/api/auth/callback/github`
4. Clique em **Create application**
5. Copie:

   * `Client ID`
   * `Client Secret`

E adicione no seu `.env`.

---

## 🐳 Rodando o PostgreSQL com Docker

Execute o comando abaixo para subir o banco:

```bash
docker run --name board-postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=board \
  -p 5432:5432 \
  -d postgres
```

---

## 🛠️ Setup do Projeto

Instale as dependências:

```bash
pnpm install
```

---

## 🗄️ Banco de Dados

Execute as migrations:

```bash
pnpm run db:migrate
```

Popule o banco com dados iniciais:

```bash
pnpm run db:seed
```

---

## ▶️ Rodando a aplicação

Inicie o servidor de desenvolvimento:

```bash
pnpm run dev
```

Acesse em:

```
http://localhost:3000
```

---

## 📁 Estrutura do Projeto

```
.
├── app/
├── components/
├── lib/
├── prisma/
├── public/
└── styles/
```

---

## 📌 Observações

* Certifique-se que o PostgreSQL esteja rodando antes de executar as migrations.
* As credenciais do GitHub são obrigatórias para autenticação funcionar.
* Use `.env.local` para ambientes locais, se preferir.

---

## 💡 Dica

Caso algo não funcione:

```bash
pnpm install
pnpm run db:migrate
pnpm run db:seed
pnpm run dev
```
