# Projeto-DIO---AWS-Step-Functions
 Explorando Workflows Automatizados com AWS Step Functions
# 🚀 Desafio AWS Step Functions - Workflow de Processamento de Pedidos

[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/)
[![Step Functions](https://img.shields.io/badge/AWS%20Step%20Functions-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)](https://aws.amazon.com/pt/step-functions/)
[![Serverless](https://img.shields.io/badge/Serverless-FD5750?style=for-the-badge&logo=serverless&logoColor=white)](https://www.serverless.com/)

## 📌 Sobre o Desafio

Este projeto foi desenvolvido como parte do **Bootcamp GFT - Fundamentos de Cloud com AWS** na plataforma DIO. O objetivo é consolidar conhecimentos em **AWS Step Functions**, aplicando conceitos de orquestração de serviços serverless em um ambiente prático.

O entregável é um repositório organizado contendo anotações, definições de infraestrutura e documentação da experiência, servindo como material de apoio para estudos e futuras implementações.

---

## 🎯 Objetivos de Aprendizagem

- ✅ Aplicar conceitos de orquestração com AWS Step Functions em ambiente prático
- ✅ Documentar processos técnicos de forma clara e estruturada
- ✅ Utilizar GitHub como ferramenta para compartilhamento de documentação técnica
- ✅ Compreender a linguagem Amazon States Language (ASL) para definição de fluxos de trabalho

---

## 🏗️ Arquitetura do Projeto

### Workflow Desenvolvido

O workflow implementado é um **processo de pedidos de e-commerce** que demonstra:

- **Orquestração** de múltiplas funções Lambda
- **Tomada de decisão** com estados `Choice`
- **Tratamento de erros** com `Catch` e `Retry`
- **Integração** com serviços AWS (SNS, DynamoDB)

### Diagrama do Fluxo

```mermaid
graph TD
    A[Início] --> B[Validar Pedido]
    B --> C{Status do Pedido?}
    C -->|VALID| D[Processar Pagamento]
    C -->|INVALID| E[Falha no Pedido]
    D --> F[Enviar para Expedição]
    F --> G[Notificar Cliente via SNS]
    G --> H[Sucesso]
    E --> I[Fim com Erro]

Componentes AWS Utilizados
Serviço	Função no Projeto
Step Functions	Orquestrador principal do workflow
AWS Lambda	Execução das tarefas (validação, pagamento, expedição)
DynamoDB	Persistência dos dados dos pedidos
SNS	Notificações sobre o status do pedido
CloudWatch	Monitoramento e logs

🔧 Definição do Workflow (ASL)
Abaixo está a definição da máquina de estados em Amazon States Language:

json
{
  "Comment": "Workflow de Processamento de Pedidos de E-commerce",
  "StartAt": "Validar Pedido",
  "States": {
    "Validar Pedido": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:validate-order",
      "ResultPath": "$.validation_result",
      "Next": "Escolher Processamento",
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "Falha no Pedido"
        }
      ]
    },
    "Escolher Processamento": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.validation_result.status",
          "StringEquals": "VALID",
          "Next": "Processar Pagamento"
        }
      ],
      "Default": "Falha no Pedido"
    },
    "Processar Pagamento": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:process-payment",
      "Next": "Enviar para Expedição",
      "Retry": [
        {
          "ErrorEquals": ["PaymentError"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2
        }
      ]
    },
    "Enviar para Expedição": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:ship-order",
      "Next": "Sucesso no Pedido"
    },
    "Sucesso no Pedido": {
      "Type": "Succeed"
    },
    "Falha no Pedido": {
      "Type": "Fail",
      "Cause": "O pedido não pôde ser processado.",
      "Error": "OrderProcessingFailed"
    }
  }
}

🚀 Como Executar
Pré-requisitos
Conta AWS com permissões para Step Functions, Lambda, DynamoDB e SNS

AWS CLI configurado

(Opcional) AWS SAM CLI

Passo a Passo
Criar as funções Lambda:

bash
cd lambda/validate_order
npm install
zip -r function.zip .
aws lambda create-function --function-name validate-order --runtime nodejs18.x --handler index.handler --zip-file fileb://function.zip --role arn:aws:iam::ACCOUNT_ID:role/lambda-execution-role
Criar a máquina de estados:

Acesse o console AWS Step Functions

Clique em "Create state machine" e selecione "Blank"

Cole a definição ASL do arquivo infra/workflow.asl.json

Substitua REGION e ACCOUNT_ID pelos valores da sua conta

Testar o workflow:

json
{
  "order": {
    "id": "ORD-001",
    "customer_id": "CUST-001",
    "items": [
      {"product_id": "PROD-001", "quantity": 1, "price": 3500.00}
    ],
    "total": 3500.00,
    "payment": {"method": "credit_card", "card_number": "4111111111111111"}
  }
}
📸 Capturas de Tela
Criação da Máquina de Estados
https://images/stepfunctions-create.png

Execução Bem-Sucedida
https://images/execution-success.png

Tratamento de Erros
https://images/execution-failed.png

💡 Insights e Aprendizados
Principais Takeaways
Orquestração vs Coreografia: Step Functions centraliza a lógica de negócio, facilitando manutenção e visibilidade do fluxo completo.

Tratamento de Erros: O uso de Catch e Retry permite criar workflows robustos que lidam com falhas de forma graciosa.

Integrações Nativas: A integração direta com serviços como SNS e DynamoDB elimina a necessidade de funções Lambda "glue".

Tipos de Máquina:

Standard: Para workflows longos (até 1 ano) com rastreabilidade completa

Express: Para cargas de alta frequência e curta duração

Boas Práticas Aplicadas
✅ Separação da definição ASL em arquivo versionado

✅ Uso de IAM com privilégio mínimo

✅ Logs habilitados no CloudWatch para depuração

✅ Tratamento de erros com retry e fallback

📚 Referências
Documentação AWS Step Functions

Amazon States Language (ASL)

AWS SAM - Serverless Application Model

DIO - Formação GFT Cloud

