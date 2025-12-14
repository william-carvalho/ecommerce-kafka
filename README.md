
# 🚀 Projeto: Arquitetura de Microsserviços com Saga Orquestrada

Este repositório contém um projeto completo que demonstra, **na prática**, a implementação do **padrão Saga Orquestrada** em uma arquitetura de microsserviços.

O objetivo do projeto é servir como **referência técnica e educacional**, abordando conceitos fundamentais de **arquitetura distribuída**, **consistência eventual**, **orquestração de fluxos**, **mensageria com Kafka** e **separação clara de responsabilidades entre serviços**.

O cenário simula um fluxo real de negócio envolvendo **pedido, validação de produto, pagamento e controle de estoque**, utilizando tecnologias modernas amplamente adotadas no mercado.

---

## 📚 Sumário

- Tecnologias
- Ferramentas utilizadas
- Arquitetura Proposta
- Execução do projeto
- Acessando a aplicação
- Acessando tópicos com Redpanda Console
- Dados da API
- Acesso ao MongoDB

---

## 🧰 Tecnologias

- Java 17
- Spring Boot 3
- Apache Kafka
- API REST
- PostgreSQL
- MongoDB
- Docker
- Docker Compose
- Redpanda Console

---

## 🛠️ Ferramentas Utilizadas

- IntelliJ IDEA (Community Edition)
- Docker
- Gradle

---

## 🧩 Arquitetura Proposta

O projeto implementa uma arquitetura baseada no **padrão Saga Orquestrada**, composta pelos seguintes microsserviços:

- **Order-Service**: Criação do pedido inicial e consulta dos eventos da Saga (MongoDB)
- **Orchestrator-Service**: Orquestração do fluxo da Saga (sem banco próprio)
- **Product-Validation-Service**: Validação de produtos (PostgreSQL)
- **Payment-Service**: Processamento de pagamentos (PostgreSQL)
- **Inventory-Service**: Controle de estoque (PostgreSQL)

Todos os serviços são inicializados via **docker-compose**, garantindo um ambiente reproduzível.

---

## ▶️ Execução do Projeto

### Pré-requisitos

- Docker
- Java 17
- Gradle 7.6+
- Python 3 (opcional)

### Execução completa via Docker Compose

```bash
docker-compose up --build -d
```

### Execução automatizada

```bash
python build.py
```

### Execução manual

```bash
gradle build -x test
gradle bootRun
```

---

## 🌐 Acessando a Aplicação

Swagger:

http://localhost:3000/swagger-ui.html

---

## 📡 Redpanda Console

http://localhost:8081

---

## 📦 Dados da API

### Endpoint para iniciar a Saga

POST http://localhost:3000/api/order

### Endpoint para visualizar a Saga

GET http://localhost:3000/api/event?orderId={id}
GET http://localhost:3000/api/event?transactionId={id}

---

## 🗄️ Acesso ao MongoDB

```bash
docker exec -it order-db mongosh "mongodb://admin:123456@localhost:27017"
```

Comandos úteis:

```bash
show dbs
use admin
show collections
db.order.find()
db.event.find()
```
