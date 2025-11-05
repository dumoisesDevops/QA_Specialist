
# Projeto QA Especialista – Roadmap + Labs

Este repositório contém estudos e projetos focados em se tornar Especialista em QA.

## Conteúdo
- Automação Backend + Contratos (Pact, Supertest)
- Observabilidade (OTEL, Grafana, Jaeger)
- Testes com filas (Kafka/RabbitMQ)
- Validação ClickHouse
- Performance (k6)
- Segurança (OWASP ZAP)
Objetivo do Projeto

Criar uma plataforma de “Parking API” com arquitetura moderna e aplicar:

Área	Tecnologia
Testes backend	Supertest + Jest
Contract testing	Pact
Mensageria	RabbitMQ ou Kafka
Data pipeline	ClickHouse
Observabilidade	OpenTelemetry, Grafana, Jaeger
Performance	k6
Security testing	OWASP ZAP
CI/CD	GitHub Actions

O resultado: um case completo que parece projeto real de empresa.

📂 Arquitetura da solução
Client (opcional) ──> Parking API (Node.js)
                       ├── PostgreSQL (CRUD vagas/veículos)
                       ├── RabbitMQ (eventos entrada/saída)
                       ├── ClickHouse (registro de eventos)
                       └── OpenTelemetry → Grafana + Jaeger


Eventos exemplo:

Carro entrou no estacionamento → envia evento → grava no ClickHouse

Carro saiu → envia evento → grava no ClickHouse

💡 Casos de uso da API
Endpoint	Descrição
POST /spots	Criar vaga
GET /spots	Listar vagas
POST /entry	Registrar entrada de veículo (publica evento)
POST /exit	Registrar saída de veículo (evento)
GET /analytics	KPIs (por exemplo, tempo médio estacionado)
🛠️ Passo a passo para construir o projeto
✅ Etapa 1 — Iniciar repo com backend
Node + Express + TypeScript
PostgreSQL
Prisma (ou Sequelize)


Endpoints simples. Só CRUD + events.

✅ Etapa 2 — Testes de API (Supertest)

Criar testes para:

Criar vaga

Veículo entrando

Veículo saindo

Erros (vaga inexistente, placa inválida, etc.)

✅ Etapa 3 — Testes de Contrato com Pact

Fluxo:

API expõe contrato

Testes geram pact file

Pact Broker (local em docker)

Verificação da API contra o contrato

✅ Etapa 4 — Mensageria (RabbitMQ / Kafka)

Ao POST /entry:

{
 "plate": "ABC1234",
 "spotId": 12,
 "timestamp": "2025-01-01T10:00:00Z"
}


Enviar evento → consumer grava no ClickHouse

✅ Etapa 5 — ClickHouse

Tabela de eventos:

timestamp	plate	spotId	event
2025-01-01 10:00	ABC1234	12	entry

Query de validação nos testes:

SELECT count(*) FROM events WHERE plate='ABC1234'

✅ Etapa 6 — Observabilidade

Adicionar OTEL SDK:

traces em requests

spans em operações de DB

tagging de eventos

exporter para Jaeger + Prometheus

Dashboard Grafana:

TPS

Latência da API

Tempo médio estacionado

Falhas por endpoint

✅ Etapa 7 — Teste de Performance (k6)

Cenários:

Pico de entradas simultâneas

500 veículos entrando/saíndo

Stress progressivo

Outputs → Prometheus → Grafana

✅ Etapa 8 — Security (ZAP)

Pipeline de CI:

SAST (ESLint + Sonarcloud opcional)

ZAP API scan com OpenAPI spec

Gera relatório e publica

✅ Etapa 9 — CI/CD (GitHub Actions)

Pipeline:

Job	Ação
build	Node + Lint + Typecheck
unit-tests	Jest
contract-tests	Pact
integration + queue	subir containers e testar
performance (optional nightly)	k6
security	ZAP scan
deploy local	compose
🎁 Resultado final

Você terá uma estrutura assim:

/parking-api
 ├─ src
 ├─ tests
 │   ├─ supertest
 │   ├─ pact
 │   ├─ integration-rabbitmq
 │   └─ clickhouse-validation
 ├─ k6
 ├─ zap
 ├─ docker-compose.yml (API + Rabbit + ClickHouse + Grafana + Jaeger)
 └─ README.md

🧭 Roadmap de execução
Semana	Entregas
1	API + DB + Supertest
2	Pact + CI inicial
3	RabbitMQ + ClickHouse
4	Observabilidade stack
5	k6 + dashboards
6	ZAP + pipeline final
7	Documentação + vídeo explicação
