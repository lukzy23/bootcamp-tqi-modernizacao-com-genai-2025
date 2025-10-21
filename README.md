# Desafio de Projeto - Gerenciamento de Instâncias EC2 na AWS

## Sobre o Projeto

Este laboratório tem como objetivo **consolidar conhecimentos em gerenciamento de instâncias EC2 na AWS**, aplicando os conceitos aprendidos em um ambiente prático e documentando processos técnicos de forma clara e estruturada.

**Desenvolvido como parte do Bootcamp TQI na plataforma [Digital Innovation One (DIO)](https://www.dio.me/)**

### Objetivos
- Aplicar os conceitos aprendidos em um ambiente prático
- Documentar processos técnicos de forma clara e estruturada
- Demonstrar integração entre serviços AWS (EC2, EBS, S3, Lambda)
- Criar arquiteturas escaláveis e resilientes

---

## Objetivos de Aprendizagem

Durante este desafio, desenvolvi competências para:

-  **Gerenciar instâncias EC2** na AWS
-  **Criar e utilizar AMIs** (Amazon Machine Images)
-  **Implementar snapshots com EBS** para backup de dados
-  **Desenhar arquiteturas AWS** integrando S3, EC2 e Lambda
-  **Documentar processos técnicos** de forma clara e profissional
-  **Utilizar GitHub** como ferramenta de versionamento e documentação
-  **Implementar automação** com scripts e ferramentas AWS
-  **Aplicar boas práticas** de segurança e custos

---

##  Estrutura do Repositório

```
amazon-tqi/
├── README.md                      #  Documentação principal
├── docs/                          #  Documentação detalhada
│   ├── EC2.md                     #  Conceitos sobre EC2
│   ├── AMI.md                     #  Amazon Machine Images
│   ├── EBS-Snapshots.md           #  Elastic Block Store e Snapshots
├── images/                        #  imagens
```

---

## Principais Conceitos Abordados

### 1. **Amazon EC2 (Elastic Compute Cloud)**
Serviço fundamental da AWS que fornece capacidade computacional escalável na nuvem. O EC2 permite criar e gerenciar servidores virtuais (instâncias) de forma flexível e sob demanda.

**Conceitos-chave:**
- Instâncias: servidores virtuais
- AMI: imagens de sistemas operacionais/software  
- Security Groups: firewalls de controle de tráfego
- Modelos de precificação: On-Demand, Reserved, Spot

 [Documentação completa sobre EC2](docs/EC2.md)

### 2. **AMI (Amazon Machine Image)**
Template pré-configurado contendo o sistema operacional, aplicações e configurações necessárias para lançar instâncias EC2. As AMIs garantem consistência e reprodutibilidade na criação de ambientes.

**Benefícios:**
- Consistência entre ambientes
- Velocidade no lançamento de instâncias
- Backup completo do sistema
- Base para Auto Scaling Groups

 [Documentação completa sobre AMI](docs/AMI.md)

### 3. **EBS Snapshots**
Serviço nativo de backup da AWS que cria cópias point-in-time dos volumes EBS. Essencial para estratégias de disaster recovery e proteção de dados.

**Características:**
- Backups incrementais (economia de espaço)
- Durabilidade de 99.999999999% ("11 noves")
- Armazenamento regional no S3
- Restauração rápida de dados

 [Documentação completa sobre EBS e Snapshots](docs/EBS-Snapshots.md)

### 4. **Arquitetura AWS**
Integração de múltiplos serviços AWS (S3, EC2, Lambda) para criar soluções escaláveis, resilientes e de alta disponibilidade.

**Padrões implementados:**
- Arquitetura Serverless (S3 + Lambda)
- Arquitetura com VM (EC2 + EBS + S3)
- Processamento de eventos automático
- Backup e disaster recovery

 [Documentação completa sobre Arquitetura](docs/Arquitetura.md)

---

## Diagramas de Arquitetura AWS

Como parte do desafio, criei diagramas de arquitetura AWS integrando múltiplos serviços para demonstrar diferentes padrões de implementação:

### Arquitetura Serverless Mínima — S3 + Lambda

![Arquitetura Serverless S3 + Lambda](images/arquitetura_s3_lambda.jpg)

**Fluxo resumido:**
1. Usuário faz upload no S3
2. Evento ObjectCreated dispara a Lambda
3. Lambda processa e grava resultado em S3

### Arquitetura Simples com VM — EC2 + EBS + S3

![Arquitetura EC2 + EBS + S3](images/arquitetura_ec2_ebs_s3.jpg)

**Fluxo resumido:**
1. Usuário envia arquivo ao S3 (ou diretamente para a EC2)
2. EC2 baixa do S3, processa usando EBS para armazenamento de bloco
3. EC2 salva resultados no S3 (opcional)

### Integração Completa — S3 + Lambda + EC2 + EBS

```
┌─────────┐      Upload      ┌──────┐      Event       ┌────────┐
│ Usuário │ ───────────────> │  S3  │ ───────────────> │ Lambda │
└─────────┘                  └──────┘                   └────────┘
                                │                           │
                                │                           │
                                │                           ▼
                                │                      ┌────────┐
                                │                      │  EC2   │
                                │                      │ Instance│
                                │                      └────────┘
                                │                           │
                                │                           ▼
                                │                      ┌────────┐
                                │                      │  EBS   │
                                │                      │ Volumes│
                                │                      └────────┘
                                │                           │
                                │                           ▼
                                │                      ┌────────┐
                                │                      │Snapshots│
                                │                      │ Backup │
                                │                      └────────┘
                                │                           │
                                ▼                           ▼
                             ┌──────────────────────────────────┐
                             │         Resultado Final           │
                             │      Processamento Completo       │
                             └──────────────────────────────────┘
```

**Fluxo completo:**
1. Upload de arquivo → S3
2. Trigger automático → Lambda
3. Processamento serverless → EC2
4. Armazenamento persistente → EBS
5. Backup automático → Snapshots

---

## Principais Aprendizados

### Insights Adquiridos

1. ** Elasticidade e Escalabilidade**: Compreendi como o EC2 permite ajustar recursos computacionais de acordo com a demanda, otimizando custos e performance.

2. ** Infraestrutura como Código**: Aprendi que AMIs são fundamentais para criar ambientes consistentes e automatizar deploys, garantindo reprodutibilidade.

3. ** Backup e Recuperação**: Os snapshots do EBS são essenciais para estratégias de backup incremental e disaster recovery, com durabilidade de "11 noves".

4. ** Arquitetura Serverless**: A integração entre S3, Lambda e EC2 permite criar soluções híbridas que combinam o melhor de ambos os mundos (serverless + tradicional).

5. ** Boas Práticas de Documentação**: A importância de documentar processos técnicos de forma clara facilita a colaboração e o aprendizado contínuo.

6. ** Segurança em Nuvem**: Implementação de Security Groups, IAM roles e criptografia para proteger dados e recursos.

7. ** Otimização de Custos**: Uso de diferentes modelos de precificação (On-Demand, Reserved, Spot) para otimizar gastos conforme o uso.

8. ** Automação**: Criação de scripts e uso de ferramentas como Data Lifecycle Manager para automatizar tarefas repetitivas.

---

## Ferramentas Utilizadas

### AWS Services
- **AWS Console** - Interface web da AWS
- **AWS CLI** - Linha de comando para automação
- **AWS CloudFormation** - Infrastructure as Code
- **AWS Systems Manager** - Gerenciamento de instâncias

### Desenvolvimento e Documentação
- **Draw.io** - Criação de diagramas de arquitetura
- **GitHub** - Versionamento e documentação
- **Markdown** - Formatação de documentação

### Monitoramento e Segurança
- **CloudWatch** - Monitoramento e alertas
- **CloudTrail** - Auditoria de ações
- **IAM** - Controle de acesso e permissões
- **VPC** - Rede privada virtual

---

## Autor

**Lucas Cardoso**  
Projeto desenvolvido como parte do **Bootcamp TQI** na plataforma **DIO**.

### Contato
-  Email: [lucas.danielcardoso23@gmail.com]
-  LinkedIn: [https://www.linkedin.com/in/lucasdcdsdev/]




