

# 📦 Como rodar localmente


### 1. Clone o repositório
``git clone https://github.com/seu-usuario/ifeventos-backend.git
cd ifeventos-backend
``
### 2. Instale as dependências
``npm install
``
### 3. Crie o arquivo de variáveis de ambiente
``cp .env.example .env``


> ✍️ Edite o arquivo `.env` com suas configurações (exemplo abaixo):

```env
DATABASE_URL="postgresql://usuario:senha@localhost:5432/ifeventos"
CLOUDINARY_URL="cloudinary://<api_key>:<api_secret>@<cloud_name>"
JWT_SECRET="sua_chave_secreta"
```


Certifique-se de que você possui um banco PostgreSQL criado com o nome `ifeventos` ou atualize o nome no DATABASE_URL do .env

###  4. Execute as migrações para criar as tabelas no banco
``npx prisma migrate dev``

###  5. Rode o servidor em modo desenvolvimento

```
npm run dev
