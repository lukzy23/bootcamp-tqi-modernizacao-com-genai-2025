# EBS e Snapshots

## O que é o Amazon EBS?

**Amazon Elastic Block Store (EBS)** é um serviço de armazenamento em bloco de **alta performance** projetado para uso com o Amazon EC2. Funciona como um "disco rígido virtual" que pode ser anexado às suas instâncias EC2.

---

## Características Principais do EBS

### Persistência
- Dados permanecem mesmo após a instância ser encerrada
- Independente do ciclo de vida da instância EC2
- Ideal para dados que precisam sobreviver a restarts

### Performance
- Alta taxa de I/O
- Latência consistentemente baixa
- Vários tipos otimizados para diferentes workloads

### Disponibilidade e Durabilidade
- Replicado automaticamente dentro da Availability Zone
- Durabilidade de 99.8% a 99.9%
- Snapshots para backup em S3 (11 noves de durabilidade)

### Flexibilidade
- Redimensionamento dinâmico
- Mudança de tipo de volume
- Anexar/desanexar de instâncias

---

## Tipos de Volumes EBS

### 1. **SSD de Uso Geral (gp3 / gp2)**

| Característica | gp3 | gp2 |
|----------------|-----|-----|
| **IOPS Base** | 3,000 | 3 IOPS por GB |
| **IOPS Máximo** | 16,000 | 16,000 |
| **Throughput** | 125 MB/s a 1,000 MB/s | Até 250 MB/s |
| **Tamanho** | 1 GB - 16 TB | 1 GB - 16 TB |
| **Casos de Uso** | Boot volumes, dev/test, apps | Boot volumes, apps pequenas |
| **Custo** | Mais econômico | Padrão |

** Recomendação:** Use gp3 (mais novo e econômico)

### 2. **SSD de Alto Performance (io2 / io1)**

| Característica | io2 Block Express | io2 | io1 |
|----------------|------------------|-----|-----|
| **IOPS Máximo** | 256,000 | 64,000 | 64,000 |
| **Durabilidade** | 99.999% | 99.999% | 99.8-99.9% |
| **Casos de Uso** | Bancos de dados críticos | Bancos de dados | Bancos de dados |

** Quando usar:** Aplicações que exigem alta IOPS sustentada

### 3. **HDD Otimizado para Throughput (st1)**
- **Throughput:** Até 500 MB/s
- **IOPS:** Até 500
- **Casos de Uso:** Big Data, Data Warehouses, Log Processing
- **Não pode** ser volume de boot

### 4. **HDD Cold (sc1)**
- **Throughput:** Até 250 MB/s
- **IOPS:** Até 250
- **Casos de Uso:** Dados acessados raramente
- **Custo:** Mais barato
- **Não pode** ser volume de boot

---

## 📸 EBS Snapshots

### O que são Snapshots?

**Snapshots do EBS** são **backups point-in-time** dos seus volumes EBS armazenados no Amazon S3. É um serviço de backup **nativo da AWS** que faz backup dos volumes do EBS em um determinado momento.

```
┌─────────────────────────────────────────────────────┐
│                    Volume EBS                       │
│  ┌──────────────────────────────────────────────┐   │
│  │  Dados da Aplicação                          │   │
│  │  Sistema Operacional                         │   │
│  │  Configurações                               │   │
│  └──────────────────────────────────────────────┘   │
└──────────────────┬──────────────────────────────────┘
                   │
                   │ Criar Snapshot
                   ▼
┌─────────────────────────────────────────────────────┐
│              Amazon S3 (Regional)                   │
│  ┌──────────────────────────────────────────────┐   │
│  │     Snapshot (Backup Incremental)            │   │
│  │     Durabilidade: 99.999999999%              │   │
│  └──────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────┘
```

---

##  Características dos Snapshots

### 1. **Incrementais**
- Primeiro snapshot: Cópia completa do volume
- Snapshots subsequentes: Apenas blocos alterados
- **Economia de espaço e custo**

```
Volume Inicial: 100 GB
├─ Snapshot 1: 100 GB (primeira cópia completa)
├─ Snapshot 2: +5 GB (apenas alterações)
├─ Snapshot 3: +3 GB (apenas alterações)
└─ Snapshot 4: +2 GB (apenas alterações)

Total armazenado: 110 GB (não 400 GB!)
```

### 2. **Consistência**
- Recomendado: Pausar aplicações ou desanexar volume
- Para maior segurança: Parar instância antes do snapshot
- Ou use: AWS VSS para Windows (snapshot consistente)

### 3. **Armazenamento Regional**
- Snapshots são replicados dentro da região
- Disponíveis em todas as AZs da região
- Podem ser copiados entre regiões

### 4. **Configuração de Frequência**
É possível configurar a **frequência** com que os snapshots são tirados usando:
- **AWS Backup** (recomendado)
- **Data Lifecycle Manager (DLM)**
- **Scheduled via EventBridge**
- **Scripts personalizados**

---

## Criando Snapshots

### Via Console AWS:

1. Navegue para **EC2** → **Volumes**
2. Selecione o volume
3. **Actions** → **Create snapshot**
4. Preencha:
   - **Description:** Descrição do backup
   - **Tags:** Para organização
5. Clique em **Create snapshot**

### Via AWS CLI:

```bash
# Criar snapshot
aws ec2 create-snapshot \
    --volume-id vol-1234567890abcdef0 \
    --description "Backup diário - $(date +%Y-%m-%d)" \
    --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=Backup-Producao},{Key=Frequencia,Value=Diario}]'

# Listar snapshots
aws ec2 describe-snapshots --owner-ids self

# Copiar snapshot para outra região
aws ec2 copy-snapshot \
    --source-region us-east-1 \
    --source-snapshot-id snap-066877671789bd71b \
    --destination-region sa-east-1 \
    --description "Backup DR - Sao Paulo"
```

---

## Restaurando dados de Snapshots

### Criar Volume a partir de Snapshot:

```bash
# Via CLI
aws ec2 create-volume \
    --snapshot-id snap-1234567890abcdef0 \
    --availability-zone us-east-1a \
    --volume-type gp3 \
    --size 100 \
    --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=Volume-Restaurado}]'

# Anexar volume à instância
aws ec2 attach-volume \
    --volume-id vol-xxx \
    --instance-id i-xxx \
    --device /dev/sdf
```

### Via Console:
1. **EC2** → **Snapshots**
2. Selecione o snapshot
3. **Actions** → **Create volume from snapshot**
4. Configure:
   - Availability Zone
   - Volume Type
   - Size (pode aumentar, não diminuir)
5. Anexe à instância desejada

---

## Automatização com Data Lifecycle Manager

### Criar Política de Backup Automático:

```json
{
  "PolicyDetails": {
    "ResourceTypes": ["VOLUME"],
    "TargetTags": [
      {
        "Key": "Backup",
        "Value": "true"
      }
    ],
    "Schedules": [
      {
        "Name": "Backup-Diario",
        "CreateRule": {
          "Interval": 24,
          "IntervalUnit": "HOURS",
          "Times": ["03:00"]
        },
        "RetainRule": {
          "Count": 7
        }
      }
    ]
  }
}
```

### Configuração via Console:

1. **EC2** → **Lifecycle Manager**
2. **Create lifecycle policy**
3. Configure:
   - **Resource type:** Volume ou Instance
   - **Target tags:** Identifica volumes para backup
   - **Schedule:** Frequência (diária, semanal, mensal)
   - **Retention:** Quantos snapshots manter

---

## Custos

### Armazenamento de Snapshots
```
Região us-east-1:
- Snapshots EBS: $0.05 por GB/mês
- Archive Tier: $0.0125 por GB/mês (75% economia)
```

### Exemplo de Cálculo:
```
Volume de 100 GB
Snapshot 1: 100 GB
Snapshot 2: +10 GB (incremental)
Snapshot 3: +5 GB (incremental)

Total armazenado: 115 GB
Custo mensal: 115 GB × $0.05 = $5.75/mês
```

### Otimização de Custos:
-  Delete snapshots antigos desnecessários
-  Use Archive Tier para snapshots raramente acessados
-  Configure políticas de retenção adequadas
-  Monitore crescimento com CloudWatch

---

##  Estratégias de Backup

### 1. **3-2-1 Rule**
```
3 cópias dos dados
2 tipos de mídia diferentes
1 cópia offsite (outra região)
```

### 2. **Frequências Recomendadas**

| Criticidade | Frequência | Retenção |
|-------------|-----------|----------|
| **Crítico** | A cada 4-6 horas | 30 dias |
| **Importante** | Diária | 14 dias |
| **Normal** | Semanal | 30 dias |
| **Desenvolvimento** | Sob demanda | 7 dias |

### 3. **Backup Multi-Região**
```
Região Principal (us-east-1)
    │
    ├─> Snapshot local (RTO: minutos)
    │
    └─> Cópia para Região DR (sa-east-1)
        └─> RTO: horas, RPO: conforme frequência
```

---

##  Boas Práticas

###  Organização
```
✓ Use tags descritivas:
  - Name: "Backup-Producao-WebServer"
  - Environment: "Production"
  - Application: "WebApp"
  - BackupSchedule: "Daily"
  - RetentionDays: "30"

✓ Convenção de nomenclatura:
  [Ambiente]-[Aplicacao]-[Frequencia]-[Data]
  Exemplo: Prod-Database-Daily-20250121
```

###  Segurança
```
✓ Criptografe snapshots (herda do volume)
✓ Compartilhe snapshots com cuidado
✓ Use IAM policies restritivas
✓ Habilite MFA Delete para snapshots críticos
✓ Monitore acessos com CloudTrail
```

###  Testes de Restauração
```
✓ Teste restaurações regularmente
✓ Documente procedimentos de recovery
✓ Mensure RTO (Recovery Time Objective)
✓ Mensure RPO (Recovery Point Objective)
✓ Simule cenários de disaster recovery
```

###  Monitoramento
```
✓ Configure alarmes CloudWatch
✓ Monitore falhas de snapshot
✓ Acompanhe crescimento de custos
✓ Valide completude dos backups
```

---

##  Casos de Uso

### 1. **Disaster Recovery**
```
Falha de volume → Criar volume de snapshot → Anexar à instância
RTO: ~15 minutos
```

### 2. **Migração entre AZs**
```
Snapshot em AZ-A → Criar volume em AZ-B → Dados migrados
```

### 3. **Clonagem de Ambientes**
```
Produção → Snapshot → Criar volumes → Ambiente de Teste idêntico
```

### 4. **Auditoria e Compliance**
```
Snapshots mensais retidos por 7 anos para compliance
```

### 5. **Desenvolvimento**
```
Snapshot de produção → Volume de dev → Dados reais para testes
```

---

##  Comandos Úteis

```bash
# Criar snapshot com criptografia
aws ec2 create-snapshot \
    --volume-id vol-xxx \
    --description "Snapshot criptografado" \
    --encrypted

# Listar snapshots com filtros
aws ec2 describe-snapshots \
    --owner-ids self \
    --filters "Name=status,Values=completed" \
              "Name=tag:Environment,Values=Production"

# Deletar snapshot
aws ec2 delete-snapshot --snapshot-id snap-xxx

# Compartilhar snapshot com outra conta
aws ec2 modify-snapshot-attribute \
    --snapshot-id snap-xxx \
    --attribute createVolumePermission \
    --operation-type add \
    --user-ids 123456789012

# Mover snapshot para Archive Tier
aws ec2 modify-snapshot-tier \
    --snapshot-id snap-xxx \
    --storage-tier archive
```

---

##  Comparação: EBS Snapshot vs AMI

| Aspecto | EBS Snapshot | AMI |
|---------|--------------|-----|
| **Escopo** | Volume individual | Instância completa |
| **Conteúdo** | Dados do volume | SO + Apps + Config |
| **Uso** | Backup e restauração | Lançar novas instâncias |
| **Bootável** | Não diretamente | Sim |
| **Metadados** | Mínimos | Configurações de launch |

---

##  Recursos Adicionais

- [Documentação EBS](https://docs.aws.amazon.com/ebs/)
- [Documentação Snapshots](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EBSSnapshots.html)
- [AWS Backup](https://aws.amazon.com/backup/) - Serviço centralizado de backup
- [Data Lifecycle Manager](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/snapshot-lifecycle.html)

---

[ Voltar para o README principal](../README.md)

