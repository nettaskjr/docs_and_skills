# CLAUDE.md - Provisionamento de Servidor OCI com Terraform

## Estrutura do Projeto

```
terraform/
├── modules/                    # Módulos reutilizáveis
│   ├── networking/             # VCN, subnets, gateways, rotas
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   ├── compute/                # Instâncias compute, block volumes
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   ├── security/               # Security lists, NSGs, IAM policies
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── versions.tf
│   └── bastion/                # Bastion host (opcional)
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       └── versions.tf
├── environments/               # Configurações por ambiente
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars    # Valores sensíveis NUNCA comitados
│   │   ├── terraform.tfvars.example
│   │   └── provider.tf
│   ├── staging/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   ├── terraform.tfvars.example
│   │   └── provider.tf
│   └── prod/
│       ├── main.tf
│       ├── variables.tf
│       ├── terraform.tfvars
│       ├── terraform.tfvars.example
│       └── provider.tf
├── policies/                   # IAM policies como código
│   └── compartment-policies.tf
├── scripts/                    # User-data, cloud-init, bootstrap
│   └── cloud-init.yml
├── terraform.tfstate.d/        # NUNCA comitar. Usar backend remoto
├── .gitignore
├── .pre-commit-config.yaml
└── README.md
```

## Provider OCI

```hcl
# provider.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    oci = {
      source  = "oracle/oci"
      version = "~> 5.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }

  backend "s3" {                                          # Ou "http" para OCI Object Storage
    bucket   = "terraform-state-bucket"
    key      = "terraform.tfstate"
    region   = "sa-saopaulo-1"
    endpoint = "https://xxx.compat.objectstorage.sa-saopaulo-1.oraclecloud.com"
  }
}

provider "oci" {
  region           = var.region
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  private_key_path = var.private_key_path
  fingerprint      = var.fingerprint
}
```

## Principios de Segurança (NON-NEGOTIABLE)

1. **NUNCA hardcode secrets.** Use variáveis sensíveis com `sensitive = true`. Credenciais OCI devem vir de Vault/HashiCorp Vault ou variáveis de ambiente.

2. **NUNCA exponha portas desnecessárias.** Security lists e NSGs devem seguir principio do menor privilégio:
   - SSH (22): apenas do IP do bastion ou ranges corporativos
   - HTTP/HTTPS (80/443): apenas se necessário, via cloudflare tunnel
   - Aplicação: apenas das subnets necessárias

3. **SEMPRE use NSGs sobre Security Lists** quando possível. NSGs são stateful e mais granulares.

4. **SEMPRE criptografe volumes** com chaves gerenciadas (Vault/OCI KMS):
   ```hcl
   source_details {
     source_type = "image"
     source_id   = var.image_id
     kms_key_id  = var.kms_key_id   # Obrigatório
   }
   ```

5. **SEMPRE use Instance Principals ou Resource Principals** em vez de API keys em produção:
   ```hcl
   provider "oci" {
     auth = "InstancePrincipal"     # Para recursos dentro da OCI
   }
   ```

6. **SEMPRE habilite logging e monitoramento:**
   - OCI Logging para VCN Flow Logs
   - Cloud Guard para detecção de ameaças
   - Events + Notifications para alertas de segurança

7. **NUNCA permita `0.0.0.0/0` em security rules de SSH ou bancos de dados.**

8. **SEMPRE use Bucket Encryption com KMS** para Object Storage de estado do Terraform.

## Melhores Práticas de Reutilização de Código

### 1. Módulos parametrizáveis com outputs consistentes

Cada módulo DEVE expor:
```hcl
# outputs.tf
output "vcn_id" {
  value       = oci_core_vcn.this.id
  description = "OCID da VCN criada"
}

output "subnet_ids" {
  value = {
    public  = oci_core_subnet.public.id
    private = oci_core_subnet.private.id
    db      = oci_core_subnet.db.id
  }
  description = "Mapa de subnet IDs por tier"
}

output "nsg_ids" {
  value = {
    web    = oci_core_network_security_group.web.id
    app    = oci_core_network_security_group.app.id
    db     = oci_core_network_security_group.db.id
  }
  description = "Mapa de NSG IDs por tier"
}
```

### 2. Modules registry - use upstream quando possível

```hcl
# Prefira módulos oficiais
module "vcn" {
  source  = "oracle-terraform-modules/vcn/oci"
  version = "3.6.0"
  # ...
}
```

### 3. Data sources para lookup dinâmico

```hcl
# Em vez de hardcodar OCIDs
data "oci_identity_availability_domains" "ads" {
  compartment_id = var.tenancy_ocid
}

data "oci_core_images" "ubuntu" {
  compartment_id           = var.compartment_ocid
  operating_system         = "Canonical Ubuntu"
  operating_system_version = "22.04"
  shape                    = var.instance_shape
  sort_by                  = "TIMECREATED"
  sort_order               = "DESC"
}
```

### 4. Convenção de nomenclatura

```
recursos:    {projeto}-{ambiente}-{tipo}-{regiao}-{indice}
tags:        { "Project": "xxx", "Environment": "prod", "ManagedBy": "Terraform" }

ex:          meuserver-prod-vcn-gru-01
ex:          meuserver-dev-subnet-pub-gru-01
```

### 5. Locals para valores derivados

```hcl
locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
    Repo        = var.repo_url
    CostCenter  = var.cost_center
  }

  availability_domains = data.oci_identity_availability_domains.ads.availability_domains

  subnet_cidrs = {
    public  = cidrsubnet(var.vcn_cidr, 8, 0)
    private = cidrsubnet(var.vcn_cidr, 8, 1)
    db      = cidrsubnet(var.vcn_cidr, 8, 2)
  }

  default_nsg_rules = {
    ingress_ssh = {
      protocol    = "6"
      port        = 22
      source      = var.bastion_cidr
      description = "SSH do bastion"
    }
    egress_all = {
      protocol    = "all"
      destination = "0.0.0.0/0"
      description = "Egress liberado"
    }
  }
}
```

## Terraform Workflow

```bash
# 1. fmt e validação
terraform fmt -recursive -check
terraform validate

# 2. Ferramentas de qualidade (pre-commit hooks)
pre-commit run --all-files        # tflint, tfsec, checkov, terraform-docs

# 3. Planejamento
terraform plan -out=tfplan -var-file="terraform.tfvars"

# 4. Aplicação com revisão manual do plan
terraform apply tfplan
# OU se CI/CD:
terraform apply -auto-approve -var-file="terraform.tfvars"
```

## .gitignore obrigatório

```gitignore
# Terraform
**/.terraform/
*.tfstate
*.tfstate.*
*.tfplan
terraform.tfvars          # Contém secrets
override.tf
override.tf.json
.terraform.lock.hcl       # Se usar módulos locais
crash.log
crash.*.log

# IDE
.idea/
.vscode/
*.swp
*.swo

# Secrets
*.pem
*.key
id_rsa*
*-key.pem
oci_api_key.pem
```

## Hooks de pre-commit recomendados

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/antonbabenko/pre-commit-terraform
    rev: v1.88.0
    hooks:
      - id: terraform_fmt
      - id: terraform_validate
      - id: terraform_tflint
      - id: terraform_tfsec
      - id: terraform_docs
      - id: terraform_checkov
```

## Checklist de Segurança para Revisão de PR

- [ ] Nenhum secret no código (OCIDs, API keys, senhas)
- [ ] Todas as variáveis sensíveis marcadas com `sensitive = true`
- [ ] Security lists/NSGs restritivos (sem `0.0.0.0/0` para SSH/DB)
- [ ] Volumes encriptados com KMS
- [ ] VCN Flow Logs habilitados
- [ ] Cloud Guard habilitado no compartment
- [ ] Bastion host como único ponto de SSH
- [ ] Implicit deny nas IAM policies (sem `any-user` wildcard)
- [ ] terraform.tfvars no .gitignore
- [ ] Remote backend encriptado com KMS
- [ ] terraform validate e tfsec passam limpos

## Comandos úteis para diagnóstico

```bash
# Listar todos os recursos gerenciados
terraform state list

# Inspecionar um recurso
terraform state show oci_core_instance.main

# Taint para recriar um recurso
terraform taint oci_core_instance.main

# Destruir um recurso específico
terraform destroy -target=module.compute.oci_core_instance.main

# Outputs formatados
terraform output -json
```

## Como usar este projeto

1. Clone e entre no ambiente desejado
2. Copie `terraform.tfvars.example` para `terraform.tfvars` e preencha
3. Configure as credenciais OCI via variáveis de ambiente ou `~/.oci/config`
4. Execute `terraform init && terraform plan`
5. Revise o plano e execute `terraform apply`

## Service Limits (importante!)

OCI tem limites padrão por tenancy. Sempre verifique:
- `service-limits` para shapes de compute
- Quota de IPs públicos reservados
- Quantidade máxima de VCNs por região
- Aumente limites via console antes do apply em produção
