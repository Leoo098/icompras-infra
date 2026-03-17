# ICompras - Infraestrutura Compartilhada

## Componentes da Infraestrutura

| Serviço | Função | Portas | Acesso |
|---------|--------|--------|--------|
| **ZooKeeper** | Coordenação do Kafka | 22181 | - |
| **Kafka** | Mensageria | 29092 | - |
| **Kafka UI** | Interface gráfica do Kafka | 8090 | http://localhost:8090 |
| **MinIO** | Bucket S3 | 9000 (API), 9001 (Console) | http://localhost:9001 |

## Como usar

### Pré-requisitos
- Docker e Docker Compose
- Git

### Iniciar toda infraestrutura
```bash
# Clone o repositório
git clone https://github.com/Leoo098/icompras-infra
cd icompras-infra

# Inicie os serviços
docker-compose up -d

# Verifique se tudo está rodando
docker-compose ps
```

### Acessar o MinIO

1 - Acessar o MinIO pela url `http://localhost:9001`

2 - Logar com `MINIO_ROOT_USER` e `MINIO_ROOT_PASSWORD` do MinIO (presentes no docker-compose)

3 - Criar um bucket com o nome `icompras.faturas`

#### Com esses passos executados, o ambiente de broker e bucket está pronto para ser implementado.