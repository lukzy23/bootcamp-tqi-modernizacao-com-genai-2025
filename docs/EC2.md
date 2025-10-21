# Amazon EC2 (Elastic Compute Cloud)

## O que é o Amazon EC2?

O **Amazon Elastic Compute Cloud (EC2)** é um serviço web da AWS que fornece **capacidade computacional redimensionável** na nuvem. Ele foi projetado para facilitar a computação em nuvem em escala web para desenvolvedores e empresas.

---

## Conceitos Fundamentais

### Instâncias EC2

Uma instância EC2 é um **servidor virtual** na nuvem da AWS. Você pode:

- Iniciar instâncias em minutos
- Escolher diferentes tipos de instância conforme suas necessidades
- Pagar apenas pelo que usar (pay-as-you-go)
- Escalar vertical ou horizontalmente
- Encerrar instâncias quando não precisar mais delas

### Tipos de Instância

A AWS oferece diversos tipos de instâncias otimizadas para diferentes casos de uso:

| Família | Otimização | Casos de Uso |
|---------|------------|--------------|
| **T** (t2, t3, t4g) | Uso geral com burst | Desenvolvimento, testes, sites de baixo tráfego |
| **M** (m5, m6i) | Balanceadas | Aplicações corporativas, bancos de dados médios |
| **C** (c5, c6i) | Computação | Processamento de dados, análise, machine learning |
| **R** (r5, r6i) | Memória | Bancos de dados em memória, cache |
| **I** (i3, i4i) | Armazenamento | Data warehouses, NoSQL |
| **P** (p3, p4) | GPU | IA, deep learning, renderização |

---

## Principais Características

### 1. **Elasticidade**
Capacidade de aumentar ou diminuir recursos conforme a demanda, pagando apenas pelo que usar.

### 2. **Variedade de Sistemas Operacionais**
- Amazon Linux
- Ubuntu
- Red Hat Enterprise Linux (RHEL)
- Windows Server
- macOS
- E muitos outros

### 3. **Controle Completo**
Você tem acesso root/administrador completo às suas instâncias.

### 4. **Segurança**
- Security Groups (firewall virtual)
- VPC (Virtual Private Cloud)
- IAM (controle de acesso)
- Encryption at rest e in transit

### 5. **Integração**
Integração nativa com outros serviços AWS:
- EBS (armazenamento persistente)
- S3 (armazenamento de objetos)
- RDS (bancos de dados gerenciados)
- Lambda (computação serverless)

---

## Ciclo de Vida de uma Instância EC2

```
┌─────────┐
│ Pending │ ──> Instância está sendo inicializada
└────┬────┘
     │
     ▼
┌─────────┐
│ Running │ ──> Instância está ativa e cobrada
└────┬────┘
     │
     ├──> Stopping ──> Stopped ──> (pode reiniciar)
     │
     └──> Shutting-down ──> Terminated ──> (permanente)
```

### Estados Principais:

1. **Pending**: Instância está sendo lançada
2. **Running**: Instância ativa (você é cobrado)
3. **Stopping/Stopped**: Instância parada (não é cobrado por computação)
4. **Terminated**: Instância encerrada permanentemente

---

## Modelos de Precificação

### 1. **On-Demand**
- Pague por hora ou por segundo
- Sem compromisso de longo prazo
- Ideal para: testes, desenvolvimento, cargas imprevisíveis

### 2. **Reserved Instances**
- Compromisso de 1 ou 3 anos
- Desconto de até 75%
- Ideal para: cargas de trabalho previsíveis e constantes

### 3. **Spot Instances**
- Utilize capacidade ociosa da AWS
- Desconto de até 90%
- Pode ser interrompida pela AWS
- Ideal para: processamento em batch, análise de dados

### 4. **Savings Plans**
- Compromisso de uso por 1 ou 3 anos
- Flexibilidade entre tipos de instância e regiões
- Desconto de até 72%

---

## Componentes Principais

### 1. **AMI (Amazon Machine Image)**
Template que contém a configuração de software necessária para lançar a instância.

### 2. **EBS (Elastic Block Store)**
Volumes de armazenamento persistente que podem ser anexados às instâncias.

### 3. **Security Groups**
Firewall virtual que controla o tráfego de entrada e saída.

### 4. **Key Pairs**
Par de chaves pública/privada para acesso SSH/RDP seguro.

### 5. **Elastic IP**
Endereço IPv4 estático projetado para computação em nuvem.

---

## Boas Práticas

### Segurança
- ✓ Use Security Groups restritivos
- ✓ Nunca exponha chaves SSH publicamente
- ✓ Utilize IAM Roles em vez de credenciais hardcoded
- ✓ Mantenha sistemas operacionais atualizados
- ✓ Habilite CloudTrail para auditoria

### Custo
- ✓ Use Auto Scaling para otimizar recursos
- ✓ Desligue instâncias de desenvolvimento quando não estiver usando
- ✓ Utilize Reserved Instances para cargas previsíveis
- ✓ Configure alarmes de billing

### Performance
- ✓ Escolha o tipo de instância adequado
- ✓ Utilize EBS otimizado quando necessário
- ✓ Distribua carga entre múltiplas Availability Zones
- ✓ Monitore com CloudWatch

### Disponibilidade
- ✓ Use múltiplas Availability Zones
- ✓ Implemente Auto Scaling Groups
- ✓ Configure Health Checks
- ✓ Utilize Load Balancers

---

## 🎓 Comandos Úteis (AWS CLI)

```bash
# Listar todas as instâncias
aws ec2 describe-instances

# Iniciar uma instância
aws ec2 start-instances --instance-ids i-1234567890abcdef0

# Parar uma instância
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Criar uma AMI de uma instância
aws ec2 create-image --instance-id i-1234567890abcdef0 --name "MinhaAMI"

# Listar Security Groups
aws ec2 describe-security-groups
```

---

## Casos de Uso Comuns

### 1. **Hospedagem de Aplicações Web**
- Servidores web (Apache, Nginx)
- Application servers (Tomcat, Node.js)
- APIs REST/GraphQL

### 2. **Processamento de Dados**
- ETL (Extract, Transform, Load)
- Big Data analytics
- Machine Learning training

### 3. **Ambientes de Desenvolvimento**
- Ambientes isolados para cada desenvolvedor
- CI/CD pipelines
- Testes de integração

### 4. **Bancos de Dados**
- MySQL, PostgreSQL, MongoDB
- Quando não usar RDS gerenciado
- Configurações personalizadas

---

## Recursos Adicionais

- [Documentação Oficial do EC2](https://docs.aws.amazon.com/ec2/)
- [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
- [AWS Pricing Calculator](https://calculator.aws/)
- [EC2 Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)

---

[ Voltar para o README principal](../README.md)

