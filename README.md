# Banco de Dados Vetorizado para IA (PostgreSQL + pgvector)

## Descrição

Infraestrutura **Plug & Play** para PostgreSQL com suporte a **embeddings** e **busca semântica** via extensão `pgvector`. Ideal para projetos que utilizam **RAG (Retrieval-Augmented Generation)** com Inteligência Artificial.

Clone, rode um comando e tenha o banco pronto.

---

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) instalado
- [Docker Compose](https://docs.docker.com/compose/install/) instalado

---

## Como Usar

### Subir a infraestrutura

```bash
docker-compose up -d
```

Aguarde ~5 segundos para o PostgreSQL inicializar completamente.

### Verificar a extensão pgvector

```bash
docker exec ia-vector-db psql -U admin -d vector_db -c "\dx"
```

A extensão `vector` deve aparecer na listagem.

### Destruir a infraestrutura (remove containers e volumes)

```bash
docker-compose down -v
```

> ⚠️ O flag `-v` apaga os dados persistidos. Omita-o se quiser manter os dados.

---

## Credenciais Padrão

| Parâmetro | Valor |
|-----------|-------|
| Usuário | `admin` |
| Senha | `senha123` |
| Banco | `vector_db` |
| Porta | `5432` |

> Em produção, substitua as credenciais por variáveis de ambiente seguras.

---

## Estrutura do Repositório

```
.
├── docker-compose.yml   # Define o serviço PostgreSQL com pgvector
├── init.sql             # Executado automaticamente na primeira inicialização
└── README.md            # Este arquivo
```

---

## Troubleshooting

| Erro | Causa | Solução |
|------|-------|---------|
| Porta 5432 já em uso | PostgreSQL local rodando | Mude para `5433:5432` no `docker-compose.yml` |
| Extensão `vector` não encontrada | Imagem errada (`postgres:latest`) | Use `pgvector/pgvector:pg16` |
| `init.sql` não executado | Container já foi subido antes | `docker-compose down -v && docker-compose up -d` |
| Banco recusa conexão | PostgreSQL ainda inicializando | Aguarde 5s e tente novamente |

---

## Referências

- [pgvector — GitHub](https://github.com/pgvector/pgvector)
- [12-Factor App](https://12factor.net/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)

---

**Disciplina:** Arquitetura de Software — UniEVANGÉLICA  
**Período:** 2026.1
