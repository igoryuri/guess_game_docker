# Guess Game - Docker Compose

Jogo de adivinhação desenvolvido em Flask e React, utilizando PostgreSQL para persistência dos dados.

Este repositório utiliza como base a aplicação disponibilizada pelo professor em:
<https://github.com/fams/guess_game>

O código-fonte da aplicação original foi mantido sem alterações. O trabalho consistiu em preparar a infraestrutura com Docker Compose para executar o frontend, múltiplas instâncias do backend e o banco de dados PostgreSQL.

## URL da aplicação

Após executar `docker compose up -d`, acesse:

**<http://localhost:8080>**

Essa é a única URL necessária. O frontend é servido pelo NGINX nessa porta e as chamadas ao backend são encaminhadas internamente pelo proxy reverso (`http://localhost:8080/api/...`).

## Sumário

- [Arquitetura](#arquitetura)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como instalar e executar](#como-instalar-e-executar)
- [Como jogar](#como-jogar)
- [Atualização dos componentes](#atualização-dos-componentes)
- [Decisões de design](#decisões-de-design)
- [Resiliência](#resiliência)
- [Comandos úteis](#comandos-úteis)

## Arquitetura

A solução é composta pelos seguintes serviços:

| Serviço | Imagem | Função | Porta exposta no host |
|---|---|---|---|
| `frontend` | `guess-game-frontend:${FRONTEND_VERSION}` | NGINX: serve o React, proxy reverso e balanceador de carga | `8080` → `80` |
| `backend1` | `guess-game-backend:${BACKEND_VERSION}` | Aplicação Flask (instância 1) | nenhuma |
| `backend2` | `guess-game-backend:${BACKEND_VERSION}` | Aplicação Flask (instância 2) | nenhuma |
| `postgres` | `postgres:${POSTGRES_VERSION}` | Banco de dados do jogo | nenhuma |

Além dos serviços:

- **Volume** `postgres_data`: armazena os dados do PostgreSQL de forma persistente.
- **Rede** `guess-network` (bridge): rede exclusiva para a comunicação entre os containers.

Fluxo das requisições:

```text
                 Usuário (navegador)
                         |
                         |  http://localhost:8080
                         v
              +----------------------+
              |        NGINX         |
              |  - arquivos do React |
              |  - proxy reverso     |
              |  - load balancer     |
              +----------+-----------+
                         |
                         |  /api/*  (round-robin)
              +----------+-----------+
              |                      |
              v                      v
      +---------------+      +---------------+
      |  backend1     |      |  backend2     |
      |  Flask :5000  |      |  Flask :5000  |
      +-------+-------+      +-------+-------+
              |                      |
              +----------+-----------+
                         |
                         v
              +----------------------+
              |  PostgreSQL :5432    |
              +----------+-----------+
                         |
                         v
              volume persistente: postgres_data
```

## Tecnologias utilizadas

- Python 3.12 / Flask
- Node.js 18.17.0 / React
- NGINX 1.27
- PostgreSQL 16
- Docker e Docker Compose

As versões de Python e Node.js seguem as versões indicadas para a aplicação original.

## Estrutura do repositório

```text
guess_game/
|-- .env                  # versões das imagens (facilita a atualização)
|-- docker-compose.yml    # definição e orquestração dos serviços
|-- Dockerfile            # imagem do backend Python/Flask
|-- requirements.txt
|-- run.py
|-- guess/                # código original do backend
|-- repository/           # código original do backend
`-- frontend/
    |-- Dockerfile        # build do React + imagem final NGINX
    |-- default.conf      # configuração do NGINX (proxy reverso e balanceamento)
    |-- package.json
    `-- src/              # código original do frontend
```

### `Dockerfile` (backend)

- Imagem base `python:3.12-slim`.
- Instala as dependências de `requirements.txt`.
- Inicia a aplicação Flask na porta interna `5000`.
- A mesma imagem é usada pelas duas instâncias (`backend1` e `backend2`).

### `frontend/Dockerfile` (frontend + NGINX)

Utiliza *multi-stage build*:

1. **Estágio de build** (`node:18.17.0`): instala as dependências com `npm ci` e gera o build do React.
2. **Estágio final** (`nginx:1.27-alpine`): recebe apenas os arquivos estáticos gerados e a configuração `default.conf`.

Durante o build é definida a variável `REACT_APP_BACKEND_URL=/api`. Assim, o React chama o backend pelo mesmo endereço em que foi carregado (`http://localhost:8080/api`), sem precisar conhecer o endereço dos containers Flask.

### `frontend/default.conf` (NGINX)

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;

upstream flask_backend {
    zone flask_backend 64k;
    server backend1:5000 resolve;
    server backend2:5000 resolve;
}
```

- `location /` serve os arquivos do React (com `try_files` para as rotas do React Router).
- `location /api/` encaminha as requisições para o `upstream flask_backend`, removendo o prefixo `/api`:
  - `/api/create` → `/create`
  - `/api/guess/<game_id>` → `/guess/<game_id>`
  - `/api/health` → `/health`

### `docker-compose.yml`

Define o PostgreSQL, as duas instâncias Flask, o frontend/NGINX, o volume persistente, a rede interna, o health check, as dependências entre serviços e a política de reinício.

### `.env`

Centraliza as versões das imagens:

```env
POSTGRES_VERSION=16
BACKEND_VERSION=1.0
FRONTEND_VERSION=1.0
```

O Docker Compose lê esse arquivo automaticamente. Caso ele não exista, são usados os mesmos valores como padrão (`${BACKEND_VERSION:-1.0}`, etc.).

## Como instalar e executar

### Pré-requisitos

- Docker
- Docker Compose (v2, comando `docker compose`)
- Git

No Windows, pode ser utilizado o Docker Desktop.

### 1. Clonar o repositório

```shell
git clone https://github.com/igoryuri/guess_game_docker.git
cd guess_game_docker
```

### 2. Subir os serviços

```shell
docker compose up -d
```

Na primeira execução, o Docker Compose constrói as imagens do backend e do frontend e baixa a imagem do PostgreSQL. Em seguida, inicia:

1. PostgreSQL (e aguarda ficar *healthy*);
2. Backend Flask 1 e Backend Flask 2;
3. Frontend React / NGINX.

### 3. Verificar os containers

```shell
docker compose ps
```

Todos devem estar `Up` e o PostgreSQL deve aparecer como `healthy`.

### 4. Acessar a aplicação

Abra **<http://localhost:8080>** no navegador.

Para testar a API pelo NGINX:

```shell
curl http://localhost:8080/api/health
```

No PowerShell:

```powershell
Invoke-RestMethod http://localhost:8080/api/health
```

Resposta esperada:

```json
{ "status": "ok" }
```

### 5. Parar a aplicação

```shell
docker compose down
```

Os containers e a rede são removidos, mas o volume do PostgreSQL é preservado. Para iniciar novamente, basta executar `docker compose up -d`.

> **Atenção:** `docker compose down -v` remove também o volume `postgres_data`, apagando os dados do jogo.

## Como jogar

1. Acesse <http://localhost:8080>.
2. **Criar um jogo:** entre na opção de criação, informe uma palavra ou frase secreta e guarde o `game_id` retornado.
3. **Adivinhar:** entre na opção de tentativa, informe o `game_id` e a palavra que deseja tentar. O backend retorna o resultado da tentativa.

## Atualização dos componentes

Cada componente pode ser atualizado de forma independente **apenas trocando a versão da imagem** no arquivo `.env`, sem alterar código nem o `docker-compose.yml`.

### Backend

1. Altere a versão no `.env`:

   ```env
   BACKEND_VERSION=1.1
   ```

2. Reconstrua e recrie os containers:

   ```shell
   docker compose up -d --build
   ```

As duas instâncias (`backend1` e `backend2`) passam a usar `guess-game-backend:1.1`. A versão anterior (`1.0`) continua disponível localmente; para voltar, basta restaurar `BACKEND_VERSION=1.0` e rodar `docker compose up -d`.

Também é possível atualizar uma instância por vez, mantendo a outra atendendo as requisições:

```shell
docker compose up -d --build --no-deps backend1
docker compose up -d --no-deps backend2
```

### Frontend

```env
FRONTEND_VERSION=1.1
```

```shell
docker compose up -d --build frontend
```

O frontend é reconstruído sem afetar o backend nem o PostgreSQL.

### PostgreSQL

```env
POSTGRES_VERSION=16.4
```

```shell
docker compose up -d postgres
```

Os dados permanecem no volume `postgres_data`. Quando o PostgreSQL é recriado, os backends são reiniciados automaticamente (`depends_on` com `restart: true`) para reabrir a conexão com o banco.

> Atualizações *minor* (ex.: `16` → `16.4`) podem ser feitas trocando apenas a tag. Atualizações de versão principal (ex.: `16` → `17`) alteram o formato dos arquivos do banco e exigem migração dos dados (por exemplo, com `pg_dump`/`pg_restore`).

### Atualização sem `.env`

As versões também podem ser passadas diretamente na linha de comando:

```shell
BACKEND_VERSION=1.1 docker compose up -d --build
```

## Decisões de design

### Duas instâncias do backend

Foram utilizadas duas instâncias Flask (`backend1` e `backend2`) da mesma imagem para que o NGINX realize o balanceamento de carga e para que as requisições não dependam de um único container.

### NGINX como frontend, proxy reverso e balanceador

O mesmo container NGINX:

- serve os arquivos estáticos gerados pelo React;
- recebe as chamadas em `/api`;
- atua como proxy reverso;
- distribui as requisições entre os backends.

Isso permite disponibilizar toda a aplicação através de uma única porta e evita problemas de CORS, já que frontend e API ficam na mesma origem.

### Estratégia de balanceamento de carga

- Estratégia **round-robin** (padrão do NGINX): as requisições são distribuídas alternadamente entre `backend1` e `backend2`.
- `zone flask_backend 64k`: o estado do upstream fica em memória compartilhada, então o round-robin é único entre todos os *workers* do NGINX.
- **Failover passivo:** se uma instância não responder, o NGINX a marca como indisponível temporariamente e envia as requisições para a outra.
- `resolver 127.0.0.11` + `resolve`: o NGINX consulta periodicamente o DNS interno do Docker. Quando um backend é recriado (por exemplo, numa atualização de versão) e recebe outro IP, o NGINX passa a usar o novo endereço automaticamente, sem precisar reiniciar o proxy.

### Volume dedicado para o banco

O PostgreSQL utiliza o volume nomeado `postgres_data`, montado em `/var/lib/postgresql/data`. Os dados ficam separados do ciclo de vida do container: sobrevivem a `docker compose down`, à recriação do container e à troca de versão da imagem.

### Rede interna

Os containers utilizam a rede `guess-network` (bridge). Os serviços se encontram pelo nome (`postgres`, `backend1`, `backend2`) através do DNS interno do Docker.

Somente o NGINX publica porta no host (`8080`). O PostgreSQL (`5432`) e os backends (`5000`) ficam acessíveis apenas dentro da rede Docker, evitando exposição desnecessária.

### Health check do PostgreSQL

O PostgreSQL possui um health check com `pg_isready`. Os backends só iniciam depois que o banco está saudável (`condition: service_healthy`), evitando falhas de conexão durante a inicialização do banco.

### Versões parametrizadas

As tags das imagens estão definidas por variáveis (`${BACKEND_VERSION}`, `${FRONTEND_VERSION}`, `${POSTGRES_VERSION}`) com valores no `.env`. Assim, atualizar um componente é apenas trocar uma linha, sem editar o `docker-compose.yml` ou o código.

### Código original preservado

O objetivo do trabalho é a conteinerização e orquestração. Por isso o código-fonte Flask e React não foi alterado; as mudanças concentram-se em `Dockerfile`, `frontend/Dockerfile`, `frontend/default.conf`, `docker-compose.yml`, `.env` e neste README.

## Resiliência

| Situação | Comportamento |
|---|---|
| Um container falha (processo encerra) | `restart: unless-stopped` faz o Docker reiniciá-lo automaticamente |
| Um backend fica fora do ar | O NGINX envia as requisições para a outra instância |
| Um backend é recriado com outro IP | O NGINX reencontra o backend pelo DNS interno (`resolve`) |
| O PostgreSQL é reiniciado/recriado pelo Compose | Os backends são reiniciados automaticamente (`restart: true` no `depends_on`) e reabrem a conexão |
| Containers removidos (`docker compose down`) | Os dados permanecem no volume `postgres_data` |

A política `unless-stopped` reinicia os containers em caso de falha e quando o Docker é reiniciado, exceto se tiverem sido parados manualmente (`docker compose stop`).

> **Limitação conhecida da aplicação:** o backend abre uma única conexão com o banco ao iniciar. Se o PostgreSQL cair sozinho e for reiniciado pelo Docker (fora do Compose), os backends podem continuar com a conexão antiga. Nesse caso, basta executar `docker compose restart backend1 backend2`. Como o código da aplicação não faz parte do escopo do trabalho, ele não foi alterado.

## Comandos úteis

```shell
# estado dos containers
docker compose ps

# logs de todos os serviços / em tempo real / de um serviço
docker compose logs
docker compose logs -f
docker compose logs backend1

# reconstruir as imagens
docker compose build
docker compose up -d --build

# reiniciar os backends
docker compose restart backend1 backend2
```

Para verificar o balanceamento, faça algumas requisições e compare os logs das duas instâncias:

```shell
for i in $(seq 1 10); do curl -s http://localhost:8080/api/health; done
docker compose logs backend1 | grep health
docker compose logs backend2 | grep health
```
