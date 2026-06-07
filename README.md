# Academia API

API de gerenciamento de academia desenvolvida com Node.js, Express e Prisma ORM, com banco de dados hospedado na Render.

---

## Tecnologias

- **Node.js** com ES Modules (`"type": "module"`)
- **Express** para as rotas HTTP
- **Prisma ORM** para modelagem e acesso ao banco
- **PostgreSQL** como banco de dados (hospedado na Render)
- **JWT** para autenticação
- **bcrypt** para hash de senhas

---

## Histórico de banco de dados

O projeto passou por duas configurações de banco antes de chegar na atual.

### 1. Banco local (início do desenvolvimento)

No começo o banco rodava localmente. O `.env` estava assim:

```env
DATABASE_URL="postgresql://postgres:senha@localhost:5432/academia"
JWT_SECRET="chave_local_qualquer"
PORT=3000
```

Funcionava bem para desenvolver, mas o banco só existia na minha máquina.

### 2. Aiven (primeira hospedagem remota)

Depois migrei para a **Aiven**, que oferecia MySQL gerenciado na nuvem. A connection string da Aiven tem um formato bem característico — incluía o parâmetro `?ssl-mode=REQUIRED` obrigatório, e o `.env` ficava assim:

```env
DATABASE_URL="mysql://usuario:senha@host.aivencloud.com:porta/nome_do_banco?ssl-mode=REQUIRED"
JWT_SECRET="minha_chave"
PORT=3000
```

A migração para a Render fez parte do próprio escopo do projeto — o professor propôs como etapa do trabalho hospedar o banco em um serviço diferente da Aiven, então aproveitei para conhecer outra plataforma e documentar o processo.

### 3. Render (configuração atual)

A Render oferece PostgreSQL gratuito sem prazo de trial de 30 dias (o banco dura 90 dias antes de expirar, e a Render avisa por e-mail antes de deletar). Aproveitei a migração para trocar o banco de MySQL para PostgreSQL, o que exigiu atualizar o `provider` no `schema.prisma` e reescrever as migrations.

---

## O que o plano gratuito da Render oferece

| Item | Detalhe |
|---|---|
| **Armazenamento** | 1 GB |
| **Conexões simultâneas** | até 97 |
| **RAM** | 256 MB |
| **Tempo de sleep** | O banco **não dorme** — diferente do web service gratuito, o PostgreSQL fica ativo o tempo todo |
| **Expiração** | 90 dias — a Render avisa por e-mail antes de deletar |
| **Região** | Oregon (US West) no plano gratuito |
| **Backups automáticos** | Não incluídos no gratuito |

### É compatível com Prisma?

Sim. O Prisma suporta PostgreSQL nativamente. O `schema.prisma` ficou assim:

```prisma
datasource db {
  provider = "postgresql"
}
```

Na época da Aiven era `provider = "mysql"`. Trocar o provider e recriar as migrations foi suficiente para a migração funcionar.

---

## Criando a conta e o banco na Render

1. Acesse [render.com](https://render.com) e crie uma conta (pode usar o login do GitHub)
2. No dashboard, clique em **New +** → **PostgreSQL**
3. Preencha:
   - **Name**: nome identificador do banco (ex: `academia-db`)
   - **Database**: nome do banco em si (ex: `academia`)
   - **User**: será gerado automaticamente
   - **Region**: Oregon (única opção gratuita)
   - **Plan**: selecione **Free**
4. Clique em **Create Database**

Em alguns segundos o banco já está disponível.

---

## Onde encontrar a connection string

Na página do banco na Render, role até a seção **Connections**. Você vai ver os campos separados (host, porta, usuário, senha) e também as URLs prontas:

- **Internal Database URL** — usada quando a API também está hospedada na Render (comunicação interna)
- **External Database URL** — usada para conectar de fora, como da sua máquina local

Use a **External Database URL**. Ela tem este formato:

```
postgresql://usuario:senha@host.oregon-postgres.render.com:5432/nome_do_banco
```

---

## O que é uma connection string e o que cada parte significa

Uma connection string é uma URL que reúne tudo que o Prisma precisa para encontrar e acessar o banco: onde ele está, como se autenticar e qual banco usar dentro do servidor.

```
postgresql://USUARIO:SENHA@HOST:PORTA/NOME_DO_BANCO
```

| Parte | O que é |
|---|---|
| `postgresql://` | O protocolo — define que é um banco PostgreSQL (na Aiven era `mysql://`) |
| `USUARIO` | Nome de usuário criado para acessar o banco |
| `SENHA` | Senha desse usuário |
| `HOST` | Endereço do servidor (na Render: `dpg-xxx.oregon-postgres.render.com`) |
| `PORTA` | Porta de acesso — PostgreSQL usa `5432` por padrão |
| `NOME_DO_BANCO` | O banco específico dentro do servidor |

Exemplo com as partes identificadas:

```
postgresql://academia_user:xK9mP2qR@dpg-abc123.oregon-postgres.render.com:5432/academia
              └─ usuário ─┘ └─ senha ─┘ └──────────────── host ─────────────────┘ └─porta─┘ └── banco ──┘
```

Na Aiven, a string tinha o mesmo conceito mas com protocolo `mysql://` e um parâmetro extra de SSL no final (`?ssl-mode=REQUIRED`), que a Aiven exigia para aceitar conexões.

---

## Como atualizei o `.env` para apontar para o banco remoto

Abri o `.env` e substituí o `DATABASE_URL` pela External Database URL copiada da Render:

```env
# antes — Aiven (MySQL)
DATABASE_URL="mysql://usuario:senha@host.aivencloud.com:21394/academia?ssl-mode=REQUIRED"

# depois — Render (PostgreSQL)
DATABASE_URL="postgresql://academia_user:xK9mP2qR@dpg-abc123.oregon-postgres.render.com:5432/academia"

JWT_SECRET="minha_chave_secreta"
PORT=3000
```

Além da URL, atualizei o `provider` no `schema.prisma` de `mysql` para `postgresql`.

---

## Como rodei as migrations no banco remoto

Com o `DATABASE_URL` apontando para a Render, rodei:

```bash
npx prisma migrate deploy
```

O `migrate deploy` aplica todas as migrations da pasta `prisma/migrations` em sequência, sem criar arquivos novos. É o comando certo para ambientes fora do desenvolvimento.

Como a troca de MySQL para PostgreSQL exigiu reescrever as migrations do zero, antes disso rodei:

```bash
npx prisma migrate dev --name init
```

Isso gerou uma migration limpa já em sintaxe PostgreSQL. Depois o `migrate deploy` aplicou ela no banco da Render normalmente.

---

## Por que o `.env` não vai para o GitHub

O `.gitignore` do projeto inclui `.env`:

```
.env
node_modules/
```

O Git ignora completamente esse arquivo — ele nunca aparece em commits e nunca vai para o repositório remoto.

O motivo é direto: o `.env` contém credenciais reais. Se o `DATABASE_URL` fosse para o GitHub, qualquer pessoa com acesso ao repositório teria o endereço, usuário e senha do banco. Isso vale tanto para a Aiven quanto para a Render.

É por isso que o projeto tem um `.env.example` versionado — ele mostra quais variáveis existem sem expor nenhum valor real. Quem clonar o projeto cria o próprio `.env` com as credenciais do banco que for usar.

Essa separação também é o que torna a troca de serviço tão simples: como o banco é configurado por variável de ambiente, migrar da Aiven para a Render foi só trocar o valor de `DATABASE_URL` no `.env` — nenhum arquivo versionado precisou mudar.

---

## O que acontece com os dados que estavam no banco anterior

Os dados não vão junto. Nenhum registro é migrado automaticamente.

O `prisma migrate deploy` cria apenas a **estrutura** do banco — tabelas, colunas, índices e chaves estrangeiras. Ele não move dados de um banco para outro.

Tudo que estava cadastrado na Aiven (alunos, instrutores, planos, fichas) ficou lá. O banco da Render começou completamente vazio, só com as tabelas criadas.

Isso é o comportamento esperado: banco local e Aiven eram ambientes de desenvolvimento e teste. O banco da Render é o ambiente atual, que começa limpo e passa a ser alimentado pelo uso da aplicação.

Se quisesse migrar os dados, seria necessário exportar um dump do banco da Aiven e importar no banco da Render — mas como era só dados de teste, não fazia sentido fazer isso.

---

## Rodando o projeto

```bash
# Instalar dependências
npm install

# Aplicar as migrations no banco configurado no .env
npx prisma migrate deploy

# Iniciar em desenvolvimento
npm run dev

# Iniciar em produção
npm start
```

---

## Variáveis de ambiente

Crie um `.env` na raiz com base no `.env.example`:

```env
DATABASE_URL="sua_connection_string_aqui"
JWT_SECRET="uma_chave_secreta_longa_e_aleatoria"
PORT=3000
```
