# AMI - Amazon Machine Image

## O que é uma AMI?

Uma **Amazon Machine Image (AMI)** é um **template pré-configurado** que contém todas as informações necessárias para lançar uma instância EC2. Funciona como uma "fotografia" completa de um servidor, incluindo sistema operacional, aplicações instaladas, configurações e dados.

---

## Importância das AMIs

As AMIs são **cruciais** para gerenciar e implantar instâncias no EC2 de forma eficiente, pois fornecem uma base para a criação de **ambientes consistentes e reproduzíveis** na nuvem.

### Benefícios Principais:

- **Consistência**: Garante que todas as instâncias tenham a mesma configuração
- **Velocidade**: Lançamento rápido de novas instâncias
- **Reprodutibilidade**: Cria ambientes idênticos em diferentes regiões
- **Backup**: Serve como ponto de restauração
- **Escalabilidade**: Base para Auto Scaling Groups
- **Padronização**: Ambientes homogêneos em toda a organização

---

## Componentes de uma AMI

Uma AMI completa consiste em:

### 1. **Root Volume Template**
- Sistema operacional base
- Aplicações instaladas
- Configurações do sistema
- Dados iniciais

### 2. **Launch Permissions**
- Define quem pode usar a AMI
- Pode ser: privada, pública ou compartilhada com contas específicas

### 3. **Block Device Mapping**
- Especifica os volumes EBS a serem anexados
- Define o tipo de volume (gp2, gp3, io1, etc.)
- Configuração de tamanho e performance

---

## Tipos de AMI

### 1. **AMIs da AWS (Amazon-provided)**
```
✓ Amazon Linux 2023
✓ Amazon Linux 2
✓ Ubuntu Server
✓ Red Hat Enterprise Linux (RHEL)
✓ Windows Server
✓ macOS
```
- Mantidas pela AWS ou parceiros
- Atualizadas regularmente
- Otimizadas para AWS

### 2. **AMIs do Marketplace**
- Oferecidas por vendors terceiros
- Podem incluir software licenciado
- Cobradas por hora de uso
- Exemplos: WordPress pré-configurado, SAP, Oracle

### 3. **AMIs Personalizadas (Custom)**
- Criadas por você
- Baseadas em suas necessidades específicas
- Podem incluir suas aplicações e configurações
- Totalmente customizáveis

### 4. **AMIs da Community**
- Compartilhadas pela comunidade AWS
- Gratuitas
- Use com cautela (validar segurança)

---

## Ciclo de Criação e Uso de AMIs

```
┌──────────────────────────────────────────────────────┐
│  1. Lançar instância base (ex: Amazon Linux 2)       │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│  2. Configurar e instalar aplicações                 │
│     - Instalar pacotes                               │
│     - Configurar serviços                            │
│     - Aplicar patches de segurança                   │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│  3. Criar AMI da instância configurada               │
│     (AWS cria snapshot dos volumes EBS)              │
└─────────────────┬────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────┐
│  4. Usar AMI para lançar múltiplas instâncias        │
│     - Mesmo SO e configurações                       │
│     - Consistência garantida                         │
└──────────────────────────────────────────────────────┘
```

---

## Como Criar uma AMI

### Via Console AWS:

1. **Selecione a instância** que deseja usar como base
2. **Actions** → **Image and templates** → **Create image**
3. Preencha:
   - **Image name**: Nome descritivo
   - **Image description**: Descrição do propósito
   - **No reboot**: Marque se não quiser reiniciar (recomendado desmarcar)
4. Clique em **Create image**

### Via AWS CLI:

```bash
# Criar AMI de uma instância
aws ec2 create-image \
    --instance-id i-1234567890abcdef0 \
    --name "MinhaAMI-WebServer-v1.0" \
    --description "Servidor web com Apache e PHP configurado" \
    --no-reboot

# Listar suas AMIs
aws ec2 describe-images --owners self

# Copiar AMI para outra região
aws ec2 copy-image \
    --source-region us-east-1 \
    --source-image-id ami-12345678 \
    --region sa-east-1 \
    --name "MinhaAMI-Copiada"
```

---

## Diagrama: De AMI para Múltiplas Instâncias

```
                    ┌─────────────────────┐
                    │                     │
                    │   Amazon Machine    │
                    │      Image (AMI)    │
                    │                     │
                    │   Template Base     │
                    │                     │
                    └──────────┬──────────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
                ▼              ▼              ▼
         ┌───────────┐  ┌───────────┐  ┌───────────┐
         │           │  │           │  │           │
         │  EC2      │  │  EC2      │  │  EC2      │
         │ Instance  │  │ Instance  │  │ Instance  │
         │    #1     │  │    #2     │  │    #3     │
         │           │  │           │  │           │
         └───────────┘  └───────────┘  └───────────┘
```

**Conceito:** Uma única AMI pode lançar infinitas instâncias idênticas!

---

## Boas Práticas com AMIs

### Nomenclatura
```
Padrão recomendado:
[Aplicação]-[Versão]-[Data]-[Ambiente]

Exemplos:
webserver-v1.2.3-20250121-prod
app-backend-v2.0.0-20250121-staging
database-v1.0.0-20250121-dev
```

### Versionamento
- Mantenha versões anteriores para rollback
- Use tags para identificar versões
- Documente mudanças entre versões

### Segurança
```
✓ Remova credenciais hardcoded
✓ Remova chaves SSH temporárias
✓ Limpe histórico de comandos
✓ Remova arquivos de log sensíveis
✓ Use encryption em volumes EBS
✓ Defina permissões apropriadas
```

### Otimização
```
✓ Remova pacotes desnecessários
✓ Limpe cache do sistema
✓ Minimize o tamanho da AMI
✓ Use AMIs específicas por função
```

### Gestão
```
✓ Estabeleça política de retenção
✓ Delete AMIs antigas/não utilizadas
✓ Delete snapshots órfãos
✓ Monitore custos de armazenamento
✓ Use tags para organização
```

---

## Custos Associados

### Armazenamento de AMI
- Você **paga** pelo armazenamento dos **snapshots EBS** associados
- Custo baseado no tamanho total dos snapshots
- Região: us-east-1 ~ $0.05 por GB/mês

### Transferência
- Copiar AMI entre regiões gera custo de transferência de dados
- Uso dentro da mesma região: sem custo adicional

### Dica de Economia:
```
🔹 Delete AMIs antigas que não são mais necessárias
🔹 Delete snapshots órfãos (sem AMI associada)
🔹 Use lifecycle policies para automação
```

---

## AMI vs Snapshot

| Característica | AMI | Snapshot |
|----------------|-----|----------|
| **Propósito** | Lançar instâncias EC2 | Backup de volume EBS |
| **Conteúdo** | SO + Apps + Configurações | Dados do volume apenas |
| **Uso** | Template de instância | Restauração de dados |
| **Bootável** | Sim | Não diretamente |
| **Metadados** | Inclui configurações de launch | Apenas dados do volume |

---

## Casos de Uso

### 1. **Auto Scaling**
```
AMI padronizada → Auto Scaling Group → Novas instâncias automáticas
```

### 2. **Disaster Recovery**
```
AMI em outra região → Recuperação rápida em caso de falha regional
```

### 3. **Ambientes de Desenvolvimento**
```
AMI de dev → Desenvolvedores lançam ambiente idêntico rapidamente
```

### 4. **Deploy de Aplicações**
```
AMI com app pré-instalada → Deploy rápido e consistente
```

### 5. **Testes**
```
AMI base → Múltiplos ambientes de teste isolados
```

---

## Exemplo Prático: Criando AMI de Servidor Web

### Passo 1: Preparar Instância Base
```bash
# Conectar via SSH
ssh -i "minha-chave.pem" ec2-user@ip-da-instancia

# Atualizar sistema
sudo yum update -y

# Instalar Apache
sudo yum install httpd -y

# Configurar para iniciar automaticamente
sudo systemctl enable httpd
sudo systemctl start httpd

# Instalar aplicação
sudo cp /path/to/app/* /var/www/html/

# Limpar histórico (segurança)
history -c
```

### Passo 2: Criar AMI
```bash
aws ec2 create-image \
    --instance-id i-xxx \
    --name "WebServer-Production-v1.0-$(date +%Y%m%d)" \
    --description "Apache web server com aplicação XYZ" \
    --tag-specifications 'ResourceType=image,Tags=[{Key=Environment,Value=Production},{Key=Version,Value=1.0}]'
```

### Passo 3: Usar AMI para Lançar Novas Instâncias
```bash
aws ec2 run-instances \
    --image-id ami-xxx \
    --instance-type t3.micro \
    --key-name minha-chave \
    --security-group-ids sg-xxx \
    --subnet-id subnet-xxx \
    --count 3
```

---

## Comandos Úteis

```bash
# Listar AMIs próprias
aws ec2 describe-images --owners self

# Listar AMIs públicas da AWS (Amazon Linux)
aws ec2 describe-images --owners amazon --filters "Name=name,Values=amzn2-ami-hvm-*"

# Deregistrar (deletar) AMI
aws ec2 deregister-image --image-id ami-xxx

# Compartilhar AMI com outra conta
aws ec2 modify-image-attribute \
    --image-id ami-xxx \
    --launch-permission "Add=[{UserId=123456789012}]"

# Tornar AMI pública
aws ec2 modify-image-attribute \
    --image-id ami-xxx \
    --launch-permission "Add=[{Group=all}]"
```

---

## Recursos Adicionais

- [Documentação Oficial de AMI](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html)
- [AWS AMI Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html#ami-best-practices)
- [EC2 Image Builder](https://aws.amazon.com/image-builder/) - Automatize criação de AMIs

---

[ Voltar para o README principal](../README.md)

