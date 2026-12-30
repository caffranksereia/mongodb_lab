# Database Lab — MongoDB

## MongoDB Fundamentals

O MongoDB é um banco de dados NoSQL orientado a documentos,
que utiliza o formato BSON (Binary JSON) para armazenar dados.

### MongoDB Commands

| Command | Description |
|---------|-------------|
| `mongo` | Cliente legado do MongoDB |
| `mongosh` | Cliente moderno do MongoDB |
| `mongod` | Processo servidor do MongoDB |

![Comando mongo](assets/image.png)

### O que acontece quando executamos mongosh?

![Executando mongo](assets/executamos_mongo.png)

Ao executar o comando `mongosh`, o cliente tenta estabelecer
uma conexão com o servidor MongoDB.

Por padrão, executar:

```bash
mongosh
```

Equivale a conectar-se ao endereço local:

```bash
mongosh "mongodb://127.0.0.1:27017"
```

#### Connection URI

| Component | Description |
|-----------|-------------|
| `mongodb://` | Esquema da URI de conexão |
| `127.0.0.1` | Endereço de loopback (localhost) |
| `27017` | Porta TCP padrão do MongoDB |

### Client-Server Architecture

- **Client (mongosh)** — Envia comandos e recebe respostas.
- **Server (mongod)** — Processa operações e gerencia os dados.

O encerramento do cliente não interrompe o funcionamento
do servidor.

## Troubleshooting

### Connection refused

O cliente tentou estabelecer uma conexão TCP, mas a conexão
foi recusada.

Possíveis causas:

- Servidor MongoDB desligado.
- Porta de conexão incorreta.
- Servidor não escutando no endereço informado.
- Container Docker parado.
- Firewall rejeitando a conexão.

## Docker

### Connecting to MongoDB

Para acessar o MongoDB dentro de um container Docker:

```bash
docker exec -it mongodb mongosh -u admin -p
```

### Command Breakdown

| Argument | Description |
|----------|-------------|
| `docker exec` | Executa um comando dentro de um container em execução |
| `-i` | Mantém a entrada padrão (STDIN) aberta |
| `-t` | Aloca um pseudoterminal (TTY) |
| `mongodb` | Nome do container |
| `mongosh` | Inicia o cliente MongoDB Shell |
| `-u admin` | Especifica o usuário de autenticação |
| `-p` | Solicita a senha de autenticação |

### Container Management

```bash
docker ps
docker start mongodb
docker stop mongodb
docker restart mongodb
docker logs mongodb
```

## References

- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [MongoDB Shell](https://www.mongodb.com/docs/mongodb-shell/)
- [Docker Documentation](https://docs.docker.com/)
