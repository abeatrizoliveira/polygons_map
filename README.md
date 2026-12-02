# Mapa de Áreas de Jacareí

Sistema que permite efetuar o cadastro de poligonos descritivos de uma certa área. As áreas podem ser classificadas como escolares, industriais ou residenciais.

## Requisitos

- Docker
- Docker Compose

## Como executar a aplicação

1. Clone o repositório e acesse a pasta do projeto.

2. Construa as imagens e inicie os containers:

   ```bash
   docker compose up --build
   ```

3. Aguarde a inicialização dos serviços.

4. Acesse a aplicação pelo navegador:

   http://localhost:5000

## Banco de dados

O projeto utiliza PostgreSQL 16, executado em um container Docker.

Na primeira inicialização, o Docker configura automaticamente o banco de dados `areas_db` e executa os scripts SQL na seguinte ordem:

1. `src/banco/schema.sql`: cria a tabela `areas` e define sua estrutura.
2. `src/banco/seed.sql`: insere dados pré-cadastrados para utilização na aplicação.

Os dados são armazenados em um volume Docker chamado `pgdata`, garantindo sua persistência mesmo após os containers serem encerrados.

**Importante:** os scripts de inicialização são executados automaticamente apenas quando o banco é criado pela primeira vez. Se o volume já existir, alterações nos arquivos SQL não serão aplicadas automaticamente.

### Acessando o banco de dados

Para acessar o terminal do PostgreSQL dentro do container, execute:

```bash
docker compose exec db psql -U postgres -d areas_db
```

Para sair do terminal do PostgreSQL:

```sql
\q
```

## Como funciona a aplicação

Cada área é representada por um polígono desenhado no mapa e cadastrado com um nome e um tipo de ocupação:

- Escolar
- Industrial
- Residencial

Uma mesma área pode possuir mais de um tipo, e os polígonos podem se sobrepor.

Ao clicar em uma localização do mapa, o sistema identifica todos os polígonos que contêm aquele ponto e retorna a união dos tipos correspondentes.

## Dados pré-cadastrados

O arquivo `src/banco/seed.sql` contém exemplos de áreas de Jacareí, incluindo:

- Fatec;
- Etec;
- Indústrias próximas à Rodovia Presidente Dutra;
- Áreas residenciais;
- Parque Meia Lua.

Esses dados são utilizados para demonstrar o funcionamento da aplicação.

## Comandos úteis

**Parar os containers:**

```bash
docker compose down
```

**Parar os containers e remover também os dados do banco:**

```bash
docker compose down -v
```

Atenção: o último comando remove o volume `pgdata`, apagando os dados armazenados no banco. Na próxima inicialização, o banco será criado novamente e os scripts SQL serão executados do zero.
