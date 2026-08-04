# API de Produtos Multicamadas

Projeto completo de uma API REST para gerenciamento de produtos, desenvolvido com **Node.js**, **Express**, **Sequelize** e **PostgreSQL**.

A aplicação utiliza JavaScript CommonJS e uma arquitetura em múltiplas camadas, adequada tanto para estudo quanto para evolução de um projeto real.

## Recursos implementados

- CRUD completo: criar, listar, buscar, substituir, atualizar parcialmente e excluir produtos.
- PostgreSQL com criação automática do banco `db_products`.
- Criação automática da tabela `products` pelo Sequelize.
- Arquitetura separada em domínio, aplicação, infraestrutura e apresentação.
- DTOs para entrada e saída de dados.
- Repository Pattern e injeção manual de dependências.
- Validação de dados com Zod.
- Paginação, filtros e ordenação.
- Tratamento centralizado de erros.
- Proteções HTTP com Helmet e suporte a CORS.
- Health check da API e do PostgreSQL.
- Script de importação idempotente com 50 produtos distintos.
- Coleção do Postman com CRUD, FindByID e testes automatizados.
- Reset didático, testes unitários e documentação OpenAPI.
- Scripts para Windows, Linux e Git Bash.

## Estrutura de pastas

```text
api-produtos-multicamadas/
├── docs/
│   ├── ARCHITECTURE.md
│   └── openapi.yaml
├── postman/
│   └── API-Produtos-Multicamadas.postman_collection.json
├── scripts/
│   ├── check-project.js
│   ├── install.bat
│   ├── install.sh
│   ├── start.bat
│   ├── start.sh
│   ├── start-dev.bat
│   ├── start-dev.sh
│   ├── test.bat
│   └── test.sh
├── src/
│   ├── application/
│   │   ├── dtos/
│   │   └── services/
│   ├── bootstrap/
│   ├── config/
│   ├── domain/
│   │   ├── entities/
│   │   └── repositories/
│   ├── infrastructure/
│   │   ├── database/
│   │   │   └── models/
│   │   └── repositories/
│   ├── presentation/
│   │   ├── controllers/
│   │   ├── middlewares/
│   │   ├── routes/
│   │   └── validators/
│   ├── shared/
│   ├── app.js
│   └── server.js
├── tests/
├── .env.example
├── package.json
├── package-lock.json
├── requests.http
└── README.md
```

## Fluxo de uma requisição

```text
Rota
  -> Validador
    -> Controller
      -> Service
        -> Repository
          -> Sequelize
            -> PostgreSQL
```

A explicação detalhada da arquitetura está disponível em:

```text
docs/ARCHITECTURE.md
```

## Pré-requisitos

- Node.js 18 ou superior.
- PostgreSQL instalado e em execução.
- Um usuário PostgreSQL com senha válida.
- Para a criação automática do banco, o usuário deve possuir a permissão `CREATEDB`.
- Postman para executar a coleção de testes.

Não é necessário criar manualmente o banco ou a tabela.

## Clonar o projeto

```bash
git clone https://github.com/MatheusOkamoto/api-produtos-multicamadas.git
cd api-produtos-multicamadas
```

## Instalação rápida no Windows

1. Clone ou extraia o projeto.
2. Abra a pasta no VS Code.
3. Execute:

```bat
scripts\install.bat
```

4. Abra o arquivo `.env` criado pelo script e informe a senha correta do PostgreSQL:

```env
DB_USER=postgres
DB_PASSWORD=SUA_SENHA
```

5. Inicie a aplicação em modo de desenvolvimento:

```bat
scripts\start-dev.bat
```

## Instalação pelo terminal

No Linux ou Git Bash:

```bash
cp .env.example .env
npm install
npm run dev
```

No PowerShell:

```powershell
Copy-Item .env.example .env
npm install
npm run dev
```

## Configuração do `.env`

O arquivo `.env` deve possuir uma configuração semelhante a:

```env
APP_PORT=3000
NODE_ENV=development

DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=db_products
DB_USER=postgres
DB_PASSWORD=SUA_SENHA
DB_MAINTENANCE_NAME=postgres
DB_LOGGING=false
```

`DB_MAINTENANCE_NAME` é o banco utilizado para conectar ao servidor PostgreSQL e criar o banco definido em `DB_NAME` quando ele ainda não existe.

O arquivo `.env` não deve ser enviado ao GitHub, pois pode conter credenciais privadas.

## Inicialização

Modo de desenvolvimento, com reinicialização automática:

```bash
npm run dev
```

Modo normal:

```bash
npm start
```

Ao iniciar, a aplicação:

1. conecta ao banco de manutenção;
2. verifica se `db_products` existe;
3. cria o banco quando necessário;
4. conecta o Sequelize ao banco;
5. cria a tabela `products` quando necessário;
6. disponibiliza a API na porta 3000.

Para finalizar a execução, pressione:

```text
Ctrl + C
```

A conexão HTTP e o Sequelize serão encerrados de forma controlada.

## Endereços principais

- API: `http://localhost:3000`
- Health check: `http://localhost:3000/health`
- Produtos: `http://localhost:3000/api/products`

## Health check

Para verificar se a API e o banco de dados estão funcionando:

```http
GET http://localhost:3000/health
```

Exemplo de resposta:

```json
{
  "status": "ok",
  "database": "connected",
  "uptimeSeconds": 119,
  "timestamp": "2026-08-04T11:32:10.836Z"
}
```

## Modelo de produto

| Campo | Tipo | Regras |
|---|---|---|
| `id` | UUID | Gerado automaticamente |
| `sku` | texto | Obrigatório e único |
| `name` | texto | Obrigatório, até 150 caracteres |
| `description` | texto | Opcional |
| `price` | decimal | Obrigatório e maior ou igual a zero |
| `stock` | inteiro | Maior ou igual a zero |
| `active` | booleano | Padrão `true` |
| `createdAt` | data/hora | Gerado automaticamente |
| `updatedAt` | data/hora | Atualizado automaticamente |

## Endpoints do CRUD

| Método | Endpoint | Função |
|---|---|---|
| `POST` | `/api/products` | Criar produto |
| `GET` | `/api/products` | Listar, filtrar e paginar |
| `GET` | `/api/products/:id` | Buscar produto por ID |
| `PUT` | `/api/products/:id` | Substituir os dados editáveis |
| `PATCH` | `/api/products/:id` | Atualizar parcialmente |
| `DELETE` | `/api/products/:id` | Excluir produto |

## Criar um produto

```http
POST /api/products
Content-Type: application/json
```

Exemplo de corpo:

```json
{
  "sku": "MON-001",
  "name": "Monitor 24 polegadas",
  "description": "Monitor IPS Full HD",
  "price": 899.90,
  "stock": 15,
  "active": true
}
```

Resposta esperada:

```text
201 Created
```

## Listagem, paginação e filtros

```http
GET /api/products?page=1&limit=10
```

Filtros disponíveis:

- `name`
- `sku`
- `active=true`
- `active=false`
- `minPrice`
- `maxPrice`
- `sortBy=name`
- `sortBy=sku`
- `sortBy=price`
- `sortBy=stock`
- `sortBy=active`
- `sortBy=createdAt`
- `sortBy=updatedAt`
- `order=ASC`
- `order=DESC`

Exemplo:

```http
GET /api/products?name=monitor&active=true&minPrice=500&maxPrice=2000&sortBy=price&order=ASC
```

## Buscar produto por ID

```http
GET /api/products/:id
```

Exemplo:

```http
GET http://localhost:3000/api/products/1cbd149a-1f58-4d2e-b233-98601bbed86e
```

Resposta esperada:

```text
200 OK
```

Caso o produto não exista:

```json
{
  "success": false,
  "error": {
    "code": "NOT_FOUND",
    "message": "Produto não encontrado."
  }
}
```

## Atualizar um produto

Atualização parcial:

```http
PATCH /api/products/:id
Content-Type: application/json
```

Exemplo:

```json
{
  "name": "Produto atualizado",
  "price": 249.90,
  "stock": 30,
  "active": false
}
```

Resposta esperada:

```text
200 OK
```

## Excluir um produto

```http
DELETE /api/products/:id
```

Resposta esperada:

```text
204 No Content
```

O código `204` indica que o produto foi excluído com sucesso e que a resposta não possui conteúdo.

## Resposta padronizada de sucesso

```json
{
  "success": true,
  "data": {
    "id": "1cbd149a-1f58-4d2e-b233-98601bbed86e",
    "sku": "MON-001",
    "name": "Monitor 24 polegadas",
    "description": "Monitor IPS Full HD",
    "price": 899.9,
    "stock": 15,
    "active": true,
    "createdAt": "2026-08-03T12:00:00.000Z",
    "updatedAt": "2026-08-03T12:00:00.000Z"
  }
}
```

## Resposta padronizada de erro

```json
{
  "success": false,
  "error": {
    "code": "BAD_REQUEST",
    "message": "Dados da requisição inválidos.",
    "details": [
      {
        "field": "price",
        "message": "Too small: expected number to be >=0"
      }
    ]
  }
}
```

## Importação de 50 produtos

O projeto contém um script de importação com 50 produtos distintos.

Para executar:

```bash
npm run seed
```

O script está localizado em:

```text
src/infrastructure/database/seed.js
```

Cada produto possui:

- SKU único;
- nome;
- descrição;
- preço;
- quantidade em estoque;
- status ativo ou inativo.

A importação utiliza `bulkCreate` com a opção `ignoreDuplicates`, permitindo que o comando seja executado novamente sem duplicar produtos que possuam o mesmo SKU.

Após a importação, os produtos podem ser consultados pelo endpoint:

```http
GET http://localhost:3000/api/products?page=1&limit=100
```

Para confirmar diretamente no PostgreSQL que existem 50 registros:

```sql
SELECT COUNT(*) AS total_produtos
FROM products;
```

Resultado esperado:

```text
 total_produtos
----------------
             50
```

## Reset do banco didático

```bash
npm run db:reset
```

Esse comando recria as tabelas e remove os dados existentes.

Utilize apenas em ambiente de desenvolvimento ou durante aulas e testes.

## Testes automatizados do projeto

Os testes do serviço utilizam o executor nativo do Node.js e um repositório em memória:

```bash
npm test
```

## Verificação estrutural e sintática

```bash
npm run check
```

O script confirma a presença dos arquivos essenciais e executa `node --check` nos arquivos JavaScript.

Resultado esperado:

```text
Estrutura obrigatória presente e todos os arquivos JavaScript têm sintaxe válida.
```

## Testar pelo VS Code

Abra o arquivo:

```text
requests.http
```

Utilize a extensão REST Client do VS Code.

Execute primeiro a criação de um produto, copie o UUID retornado para a variável `productId` e depois execute as demais operações.

## Testar com curl

Criar produto:

```bash
curl -X POST http://localhost:3000/api/products \
  -H "Content-Type: application/json" \
  -d '{"sku":"CABO-001","name":"Cabo USB-C","price":39.90,"stock":30,"active":true}'
```

Listar produtos:

```bash
curl http://localhost:3000/api/products
```

## Testes com Postman

A coleção utilizada para testar a API está disponível em:

```text
postman/API-Produtos-Multicamadas.postman_collection.json
```

Para utilizá-la:

1. abra o Postman;
2. clique em **Import**;
3. selecione o arquivo da coleção;
4. mantenha a API em execução;
5. execute as requisições individualmente ou pelo Collection Runner.

A coleção contém as seguintes requisições:

| Ordem | Método | Operação |
|---|---|---|
| 1 | `GET` | Listar produtos |
| 2 | `POST` | Criar produto |
| 3 | `GET` | Buscar produto por ID |
| 4 | `PATCH` | Atualizar produto |
| 5 | `DELETE` | Excluir produto |

A variável de coleção `baseUrl` possui o valor:

```text
http://localhost:3000
```

Quando um produto é criado, seu UUID é armazenado automaticamente na variável `productId`.

Essa variável é reutilizada nas operações de busca por ID, atualização e exclusão.

O fluxo automatizado segue esta ordem:

```text
Listar produtos
  -> Criar produto
    -> Salvar productId
      -> Buscar produto por ID
        -> Atualizar produto
          -> Excluir produto
```

## Validação do CRUD no Postman

O fluxo completo foi executado pelo Collection Runner com os seguintes resultados:

- 5 requisições executadas;
- 16 testes automatizados;
- 16 testes aprovados;
- 0 testes ignorados;
- 0 falhas;
- 0 erros.

Os códigos HTTP validados foram:

```text
GET     /api/products       -> 200 OK
POST    /api/products       -> 201 Created
GET     /api/products/:id   -> 200 OK
PATCH   /api/products/:id   -> 200 OK
DELETE  /api/products/:id   -> 204 No Content
```

Os testes verificam:

- sucesso da listagem;
- presença de uma lista de produtos;
- existência de pelo menos 50 produtos;
- criação de um novo produto;
- retorno do UUID do produto criado;
- armazenamento automático do `productId`;
- busca do produto correto pelo ID;
- presença dos campos obrigatórios;
- atualização dos campos enviados;
- exclusão do produto;
- ausência de conteúdo na resposta do DELETE.

## Códigos HTTP utilizados

- `200 OK`: consulta ou atualização concluída.
- `201 Created`: produto criado.
- `204 No Content`: produto excluído.
- `400 Bad Request`: entrada inválida.
- `404 Not Found`: produto ou rota inexistente.
- `409 Conflict`: SKU duplicado.
- `500 Internal Server Error`: erro inesperado.
- `503 Service Unavailable`: health check sem conexão com o banco.

## Uso de inteligência artificial

A inteligência artificial foi utilizada como ferramenta de apoio durante o desenvolvimento do projeto.

Seu uso envolveu:

- análise da arquitetura em múltiplas camadas;
- orientação para configuração do Node.js e PostgreSQL;
- auxílio na elaboração do script com 50 produtos distintos;
- apoio na configuração da coleção do Postman;
- elaboração de testes automatizados para o CRUD e o FindByID;
- diagnóstico de erros durante a execução;
- revisão da documentação e dos comandos utilizados.

As alterações sugeridas foram aplicadas, executadas e verificadas manualmente.

A API, a conexão com o PostgreSQL, a importação dos produtos e as operações do Postman foram validadas no ambiente local.

A inteligência artificial foi utilizada como ferramenta auxiliar, enquanto a execução, a verificação dos resultados e a validação final foram realizadas pelo desenvolvedor.

## Solução de problemas

### Erro `28P01`

O usuário ou a senha do PostgreSQL estão incorretos.

Corrija os valores no arquivo `.env`:

```env
DB_USER=postgres
DB_PASSWORD=SUA_SENHA
```

### Erro `ECONNREFUSED`

O serviço PostgreSQL não está iniciado ou está utilizando outra porta.

Verifique:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
```

### Comando `psql` não reconhecido

O PostgreSQL pode estar instalado sem ter sido adicionado ao `PATH` do Windows.

Exemplo de execução pelo caminho completo:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" --version
```

### Erro ao criar o banco

O usuário não possui permissão `CREATEDB`.

Um administrador pode conceder essa permissão com:

```sql
ALTER USER postgres CREATEDB;
```

Também é possível criar o banco `db_products` manualmente e manter o mesmo nome no arquivo `.env`.

### Porta 3000 ocupada

Altere no `.env`:

```env
APP_PORT=3001
```

Depois acesse a API utilizando a nova porta.

### SKU duplicado

O campo `sku` é único.

Ao tentar criar outro produto com o mesmo SKU, a API poderá retornar:

```text
409 Conflict
```

Utilize um SKU diferente para cada novo produto.

## Documentação OpenAPI

A especificação da API está disponível em:

```text
docs/openapi.yaml
```

O arquivo pode ser aberto em ferramentas compatíveis com OpenAPI 3.

## Próximas evoluções naturais

- autenticação e autorização;
- categorias e fornecedores;
- movimentações de estoque;
- soft delete e auditoria;
- testes de integração HTTP;
- migrations para ambientes produtivos;
- containerização;
- implantação em nuvem.