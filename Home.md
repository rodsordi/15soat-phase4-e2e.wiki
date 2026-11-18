# Tech Challenge - Fase 4


## Autor
- Rodrigo de Sordi - RM372537

## Repositórios
- https://github.com/rodsordi/15soat-phase4-e2e
- https://github.com/rodsordi/15soat-phase4-iac-k8s
- https://github.com/rodsordi/15soat-phase4-iac-db
- https://github.com/rodsordi/15soat-phase4-iac-lamda
- https://github.com/rodsordi/15soat-phase4-lib-commons
- https://github.com/rodsordi/15soat-phase4-api-work-order
- https://github.com/rodsordi/15soat-phase4-api-exec
- https://github.com/rodsordi/15soat-phase4-api-billing

## Link do vídeo de até 15 minutos
https://youtu.be/e34BekN3uAI

## Diagrama geral da arquitetura

<div style="overflow-x: auto; zoom: 1.5; min-width: 900px;">

```mermaid
C4Container
    title Diagrama de Contêineres - Sistema de Gestão de Oficina Mecânica (Fase 4)
  
    Enterprise_Boundary(b_actors, "1. Atores & Clientes") {
        Person(customer, "Cliente da Oficina", "Aprova orçamentos e realiza<br/>pagamentos Pix.")
        Person(mechanic, "Mecânico / Atendente", "Abre ordens de serviço, inspeciona<br/>veículos e registra manutenções.")
    }

    Container_Boundary(b_edge, "2. Camada de Borda & Serverless (iac-lambda)") {
        Container(apigw, "AWS HTTP API Gateway v2", "AWS API Gateway", "Ponto de entrada público para rotas<br/>serverless, autenticação e webhooks.")
        Container(lambda_auth, "Lambda Auth Service", "Node.js 20 / Lambda", "Autenticação de usuários, emissão de<br/>tokens JWT RS256 e endpoint JWKS.")
        Container(webhook, "Lambda Mercado Pago Webhook", "Node.js 20 / Lambda", "Recepção e validação de callbacks<br/>de notificação de pagamento Pix.")
        Container(nlb, "AWS Network Load Balancer (NLB)", "AWS NLB", "Entrada de rede de alta performance (L4)<br/>para o cluster EKS.")
    }

    Container_Boundary(eksCluster, "3. Plataforma Kubernetes Amazon EKS 1.30 (iac-k8s)") {
        Container(kong, "Kong Ingress Controller", "Kong Ingress / Proxy NLB", "API Gateway Ingress para roteamento<br/>HTTP L7 aos microsserviços.")

        Container(api_wo, "api-work-order", "Spring Boot 4 / Java 25", "Gestão de clientes, veículos,<br/>triagem e ciclo de vida de OS.")
        Container(api_billing, "api-billing", "Spring Boot 4 / Java 25", "Faturamento, emissão de faturas,<br/>integração Pix e reconciliação.")
        Container(api_exec, "api-exec", "Spring Boot 4 / Java 25", "Fila de oficina, inspeções,<br/>alocação de peças e execução.")

        ContainerQueue(kafka, "Apache Kafka Cluster", "Strimzi KRaft (3 brokers)", "Cluster de mensageria para<br/>coreografia assíncrona da saga.")
        ContainerDb(mongo, "MongoDB StatefulSet (exec_db)", "MongoDB 7.0 Community", "Armazenamento NoSQL de documentos<br/>de inspeção e ordens de execução.")
    }

    Container_Boundary(b_data, "4. Bancos Relacionais AWS RDS & Governança de Segredos (iac-db)") {
        ContainerDb(rds_wo, "RDS PostgreSQL (work_order_db)", "PostgreSQL 16.10", "Banco relacional isolado (Database-per-Service)<br/>para api-work-order.")
        ContainerDb(rds_billing, "RDS PostgreSQL (billing_db)", "PostgreSQL 16.10", "Banco relacional isolado (Database-per-Service)<br/>para api-billing.")
        Container(secrets, "AWS Secrets Manager", "AWS KMS / Secrets", "Gestão e rotação centralizada de<br/>credenciais e connection strings.")
    }

    Enterprise_Boundary(b_external, "5. Provedor Externo de Pagamentos") {
        System_Ext(mercadopago, "Mercado Pago", "Gateway externo de pagamentos Pix<br/>e envio de notificações via Webhook.")
    }

    Rel_Down(customer, apigw, "Autentica-se e obtém token JWT", "HTTPS / POST /auth/login")
    Rel_Down(mechanic, apigw, "Autentica-se e obtém token JWT", "HTTPS / POST /auth/login")

    Rel_Right(apigw, lambda_auth, "Roteia autenticação<br/>e consulta JWKS", "AWS Lambda Invoke")
    Rel_Right(apigw, webhook, "Roteia payloads de<br/>notificação Pix", "AWS Lambda Invoke")
    Rel_Right(webhook, nlb, "Encaminha notificação<br/>confirmada", "HTTPS / JSON")

    Rel_Down(customer, nlb, "Consulta OS e aprova orçamentos (Bearer JWT)", "HTTPS / JSON")
    Rel_Down(mechanic, nlb, "Gerencia ordens de serviço<br/>e manutenções (Bearer JWT)", "HTTPS / JSON")

    Rel_Up(kong, apigw, "Valida assinatura JWT via JWKS pública", "HTTPS / GET /.well-known/jwks.json")

    Rel_Down(nlb, kong, "Encaminha tráfego balanceado L4/L7", "TCP / 80/443")
    Rel_Down(kong, api_wo, "Roteia /api/v1/work-orders", "HTTP / REST")
    Rel_Down(kong, api_billing, "Roteia /api/v1/invoices", "HTTP / REST")
    Rel_Down(kong, api_exec, "Roteia /api/v1/executions", "HTTP / REST")

    Rel(api_wo, kafka, "work-order-events", "Kafka Protocol")
    Rel(api_billing, kafka, "payment-events", "Kafka Protocol")
    Rel(api_exec, kafka, "execution-events", "Kafka Protocol")

    Rel_Down(api_wo, rds_wo, "Persiste ordens de serviço<br/>e veículos", "JDBC / HikariCP")
    Rel_Down(api_billing, rds_billing, "Persiste faturas e status<br/>de pagamento", "JDBC / HikariCP")
    Rel(api_exec, mongo, "Persiste histórico de execuções", "mongodb://")

    Rel_Right(rds_wo, secrets, "Credenciais gerenciadas", "AWS KMS")
    Rel_Right(rds_billing, secrets, "Credenciais gerenciadas", "AWS KMS")
    Rel(mongo, secrets, "Credenciais gerenciadas", "AWS KMS")

    Rel_Down(api_billing, mercadopago, "Gera ordem de pagamento<br/>e QR Code Pix", "HTTPS / REST")
    Rel_Up(mercadopago, apigw, "Dispara notificações<br/>de liquidação (Webhook)", "HTTPS / Webhook")

    UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

</div>

## Visão Dinâmica: Coreografia da Saga Distribuída (Choreographed Saga)

Ilustra o comportamento temporal e as trocas assíncronas de mensagens via Apache Kafka entre os microsserviços durante o ciclo de vida da Ordem de Serviço, em conformidade com a ADR-004 e especificado em [choreographed_saga.md]

<div style="overflow-x: auto; zoom: 1.5; min-width: 900px;">

```mermaid
sequenceDiagram
    autonumber
    box rgba(100, 116, 139, 0.08) Atores de Negócio
        actor Cliente as Cliente<br/>(CUSTOMER)
        actor Atendente as Atendente<br/>(Recepção)
    end
    box rgba(59, 130, 246, 0.08) Cluster Amazon EKS (Microsserviços)
        participant OS as API Ordem de Serviço<br/>(PostgreSQL)
        participant Exec as API Execução & Oficina<br/>(MongoDB)
        participant Billing as API Faturamento<br/>(PostgreSQL)
    end
    box rgba(34, 197, 94, 0.08) Mensageria Gerenciada
        participant Kafka as Apache Kafka<br/>Broker
    end
    box rgba(249, 115, 22, 0.08) Gateway Externo
        participant MP as Mercado Pago<br/>Gateway
    end

    Note over Cliente,Billing: 🔒 Borda Autenticada via Bearer JWT (vide user_authentication.md):<br/>Cliente (CUSTOMER) e Atendente (EMPLOYEE) autenticados via Keycloak

    %% Abertura & Aprovação
    Note over Cliente,MP: 1. Abertura da Ordem de Serviço e Reserva Preventiva de Peças
    Atendente->>+OS: POST /api/v1/work-orders<br/>{ customerDocument, licensePlate, description }
    OS->>OS: Salva OS no PG (Status: RECEIVED)<br/>e reserva materiais no estoque
    OS-->>-Atendente: 201 Created (workOrderId)

    Note over Cliente,MP: 2. Decisão Soberana: Aprovação do Orçamento na API Billing
    Cliente->>+Billing: PATCH /api/v1/estimates/work-order/{id}<br/>{ status: "APPROVED" }
    Billing->>Billing: Atualiza Estimate para APPROVED
    Billing--)Kafka: Publica EstimateApprovedEvent<br/>(Tópico: billing-events)
    Billing-->>-Cliente: 200 OK (EstimateDetailedResponse)
    Kafka--)OS: Consome EstimateApprovedEvent<br/>(Tópico: billing-events)
    activate OS
    OS->>OS: Libera OS e atualiza para APPROVED<br/>(materiais já reservados)
    OS--)Kafka: Publica WorkOrderApprovedEvent<br/>(Tópico: work-order-events)
    deactivate OS

    %% Faturamento e Liquidação
    Note over Kafka,MP: 3. Geração de Fatura e Liquidação Mercado Pago
    Kafka--)Billing: Consome WorkOrderApprovedEvent<br/>(Tópico: work-order-events)
    activate Billing
    Billing->>Billing: Registra fatura no PostgreSQL<br/>(Status: PENDING)
    deactivate Billing

    alt Cenário de Sucesso (Happy Path: Pagamento Confirmado & Execução Concluída)
        MP->>+Billing: POST /api/v1/payments/mercadopago/webhook<br/>{ action: "payment.updated", data: { id: "ORD-9988" } }
        Billing->>+MP: GET /v1/orders/{order_id}<br/>(Reconciliação e Verificação Ativa)
        MP-->>-Billing: Retorna status: "approved"
        Billing->>Billing: Valida idempotência e atualiza fatura para PAID
        Billing--)Kafka: Publica PaymentConfirmedEvent<br/>(Tópico: payment-events)
        Billing-->>-MP: 200 OK { status: "PROCESSED" }

        %% Oficina
        Kafka--)Exec: Consome PaymentConfirmedEvent<br/>(Tópico: payment-events)
        activate Exec
        Exec->>Exec: Salva ordem no MongoDB (Status: QUEUED)
        Exec--)Kafka: Publica ExecutionStartedEvent<br/>(Tópico: execution-events)
        Exec->>Exec: Mecânico executa reparos na baia (Status: COMPLETED)
        Exec--)Kafka: Publica ExecutionCompletedEvent<br/>(Tópico: execution-events)
        deactivate Exec

        %% Finalização OS
        Kafka--)OS: Consome ExecutionCompletedEvent<br/>(Tópico: execution-events)
        activate OS
        OS->>OS: Atualiza OS para COMPLETED<br/>e baixa materiais do estoque físico
        OS-->>Cliente: Envia e-mail notificando veículo pronto<br/>(Status: COMPLETED)
        deactivate OS
        Atendente->>+OS: GET /api/v1/work-orders/{id}
        OS-->>-Atendente: 200 OK (Status: COMPLETED)

    else Cenário de Falha 1 (Rollback por Recusa de Pagamento)
        MP->>+Billing: Webhook: Pagamento Rejeitado / Expirado
        Billing->>+MP: GET /v1/orders/{order_id} (Reconciliação)
        MP-->>-Billing: Retorna status: "rejected"
        Billing->>Billing: Atualiza fatura para FAILED
        Billing--)Kafka: Publica PaymentFailedEvent<br/>(Tópico: payment-events)
        Billing-->>-MP: 200 OK
        Kafka--)OS: Consome PaymentFailedEvent<br/>(Tópico: payment-events)
        activate OS
        OS->>OS: Cancela OS (Status: CANCELED)<br/>e estorna reserva de materiais no estoque
        OS-->>Cliente: Notifica cancelamento por e-mail
        deactivate OS

    else Cenário de Falha 2 (Rollback com Estorno Financeiro por Falha na Oficina)
        Exec--)Kafka: Publica ExecutionFailedEvent<br/>(Tópico: execution-events)
        Kafka--)Billing: Consome ExecutionFailedEvent
        activate Billing
        Billing->>+MP: POST /v1/orders/{order_id}/refunds (Estorno)
        MP-->>-Billing: 200 OK (Refunded)
        Billing->>Billing: Atualiza fatura para REFUNDED
        deactivate Billing
        Kafka--)OS: Consome ExecutionFailedEvent
        activate OS
        OS->>OS: Cancela OS (Status: CANCELED)<br/>e estorna reserva de materiais
        OS-->>Cliente: Notifica cancelamento e estorno por e-mail
        deactivate OS
    end
```

</div>


## Justificativa da divisão dos microsserviços e tecnologias utilizadas. 

### 1. Microsserviço de Ordens de Serviço (`features/work-order/`)
- 📊 **Modelo de Dados & MER**: [`MODEL.md`](../15soat-phase4-api-work-order/MODEL.md) *(PostgreSQL - Clientes, Veículos, OS, Itens com Snapshot e Histórico)*
- **Gestão de Clientes e Veículos**:
  - Especificação BDD: [`customer_vehicle_management.feature`](src/test/resources/features/work-order/customer_vehicle_management.feature)
  - Diagrama de Sequência: [`customer_vehicle_management.md`](src/test/resources/features/work-order/customer_vehicle_management.md)
  - Teste de Carga (k6): [`customer_vehicle_management.js`](src/test/resources/features/work-order/customer_vehicle_management.js)
- **Gestão do Catálogo de Serviços**:
  - Especificação BDD: [`service_catalog_management.feature`](src/test/resources/features/work-order/service_catalog_management.feature)
  - Diagrama de Sequência: [`service_catalog_management.md`](src/test/resources/features/work-order/service_catalog_management.md)
  - Teste de Carga (k6): [`service_catalog_management.js`](src/test/resources/features/work-order/service_catalog_management.js)
- **Gestão de Materiais e Peças**:
  - Especificação BDD: [`material_management.feature`](src/test/resources/features/work-order/material_management.feature)
  - Diagrama de Sequência: [`material_management.md`](src/test/resources/features/work-order/material_management.md)
  - Teste de Carga (k6): [`material_management.js`](src/test/resources/features/work-order/material_management.js)
- **Ciclo de Vida Completo da Ordem de Serviço (7 Etapas)**:
  - Especificação BDD: [`work_order_lifecycle.feature`](src/test/resources/features/work-order/work_order_lifecycle.feature)
  - Diagrama de Sequência: [`work_order_lifecycle.md`](src/test/resources/features/work-order/work_order_lifecycle.md)
  - Teste de Carga (k6): [`work_order_lifecycle.js`](src/test/resources/features/work-order/work_order_lifecycle.js)

### 2. Microsserviço de Faturamento e Pagamentos (`features/billing/`)
- 📊 **Modelo de Dados & MER**: [`MODEL.md`](../15soat-phase4-api-billing/MODEL.md) *(PostgreSQL - Faturas, Idempotência e Webhooks)*
- **Geração de Fatura e Checkout**:
  - Especificação BDD: [`invoice_generation.feature`](src/test/resources/features/billing/invoice_generation.feature)
  - Diagrama de Sequência: [`invoice_generation.md`](src/test/resources/features/billing/invoice_generation.md)
  - Teste de Carga (k6): [`invoice_generation.js`](src/test/resources/features/billing/invoice_generation.js)
- **Processamento de Webhook de Pagamento e Liquidação**:
  - Especificação BDD: [`payment_webhook_processing.feature`](src/test/resources/features/billing/payment_webhook_processing.feature)
  - Diagrama de Sequência: [`payment_webhook_processing.md`](src/test/resources/features/billing/payment_webhook_processing.md)
  - Teste de Carga (k6): [`payment_webhook_processing.js`](src/test/resources/features/billing/payment_webhook_processing.js)

### 3. Microsserviço de Execução de Oficina (`features/exec/`)
- 📊 **Modelo de Dados NoSQL**: [`MODEL.md`](../15soat-phase4-api-exec/MODEL.md) *(MongoDB - Agregado de Execução, Checklists e Peças Embutidas)*
- **Materiais e Checklist de Inspeção Técnica**:
  - Especificação BDD: [`materials_and_checklist.feature`](src/test/resources/features/exec/materials_and_checklist.feature)
  - Diagrama de Sequência: [`materials_and_checklist.md`](src/test/resources/features/exec/materials_and_checklist.md)
  - Teste de Carga (k6): [`materials_and_checklist.js`](src/test/resources/features/exec/materials_and_checklist.js)
- **Fila de Execução e Progressão do Reparo**:
  - Especificação BDD: [`execution_queue_and_repair.feature`](src/test/resources/features/exec/execution_queue_and_repair.feature)
  - Diagrama de Sequência: [`execution_queue_and_repair.md`](src/test/resources/features/exec/execution_queue_and_repair.md)
  - Teste de Carga (k6): [`execution_queue_and_repair.js`](src/test/resources/features/exec/execution_queue_and_repair.js)

### 4. Padrão Saga Distribuída Coreografada (`features/saga/`)
- **Saga Coreografada - Ciclo Completo e Transações Compensatórias**:
  - Especificação BDD: [`choreographed_saga.feature`](src/test/resources/features/saga/choreographed_saga.feature)
  - Diagramas de Sequência: [`choreographed_saga.md`](src/test/resources/features/saga/choreographed_saga.md)
  - Teste de Carga (k6): [`choreographed_saga.js`](src/test/resources/features/saga/choreographed_saga.js)

### 5. Autenticação & Gestão de Identidades IAM (`features/auth-lambda/`)
- **Autenticação de Usuários e Emissão de Tokens JWT**:
  - Especificação BDD: [`user_authentication.feature`](src/test/resources/features/auth-lambda/user_authentication.feature)
  - Diagrama de Sequência: [`user_authentication.md`](src/test/resources/features/auth-lambda/user_authentication.md)
- **Gestão e Provisionamento de Identidades de Usuários**:
  - Especificação BDD: [`user_identity_management.feature`](src/test/resources/features/auth-lambda/user_identity_management.feature)
  - Diagrama de Sequência: [`user_identity_management.md`](src/test/resources/features/auth-lambda/user_identity_management.md)
  *(Observação: conforme especificação arquitetural, funções serverless Lambda não possuem scripts de carga k6).*
