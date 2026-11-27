# Sistema de Reservas

API REST para gerenciar a locação de espaços (quadras, salas, auditórios, estúdios e outros), com cálculo automático do valor e bloqueio de conflitos de horário.

## Funcionalidades

- Cadastro de usuários com senha armazenada em hash
- Login com token JWT de acesso (60 minutos) e de renovação (7 dias)
- Cadastro e listagem de recursos, com tipo e valor por hora
- Criação e listagem de locações:
  - valor total calculado pela duração e pelo valor por hora do recurso
  - recusa de horários que se sobrepõem a outra locação não cancelada
  - recusa de recurso inexistente, inativo ou sem valor por hora

## Tecnologias

Python 3.13, FastAPI, Pydantic, SQLAlchemy, PostgreSQL 16, Docker Compose, PyJWT e pwdlib (Argon2).

## Como rodar

Pré-requisitos: Python 3.13 e Docker. Os comandos abaixo são para PowerShell.

1. Clone o repositório e entre na pasta:

   ```powershell
   git clone https://github.com/cauefinger/sistema-de-reservas.git
   cd sistema-de-reservas
   ```

2. Crie o ambiente virtual e instale as dependências:

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```

3. Crie o arquivo `.env` a partir do exemplo e preencha a `SECRET_KEY`:

   ```powershell
   copy .env.example .env
   python -c "import secrets; print(secrets.token_hex(32))"
   ```

4. Suba o banco de dados:

   ```powershell
   docker compose up -d
   ```

5. Inicie a API (as tabelas são criadas na primeira execução):

   ```powershell
   uvicorn main:app --reload
   ```

A documentação interativa fica em http://127.0.0.1:8000/docs.

## Rotas

| Método | Rota | Descrição |
|---|---|---|
| POST | `/autenticacao/create` | Cadastra um usuário |
| POST | `/autenticacao/login` | Retorna os tokens de acesso e de renovação |
| POST | `/autenticacao/refresh` | Gera um novo token de acesso |
| GET | `/recurso/` | Lista os recursos |
| POST | `/recurso/` | Cadastra um recurso |
| GET | `/locacao/` | Lista as locações |
| POST | `/locacao/` | Cria uma locação |

## Estrutura

```
controller/   rotas da API
service/      regras de negócio
model/        tabelas (SQLAlchemy)
schemas/      validação de entrada e saída (Pydantic)
database/     conexão com o banco
security.py   geração dos tokens JWT
```

## Próximos passos

- [ ] Exigir token para acessar as rotas de recurso e locação
- [ ] Melhorar o controle de status da locação
- [ ] Mover as credenciais do `docker-compose.yml` para o `.env`
