## 
[...]

## O que precisamos controlar?

- **Segurança**: quem pode acessar e modificar recursos
  - Muito mais ponto de vulnerabilidade
- **Custos**: onde estão e como são protegidos
  - Se não houver parâmetros bem definidos, o custo pode sair do controle
- **Dados e conformidade**: onde estão e como são protegidos
  - LGPD e marco civil da internet
- **Arquitetura**: quais serviços, regiões e padrões são permitidos
  - Arquitetura de solução: até onde pode abrir
- **Operações**: como detectar e corrigir desvios (drift)

## Quem decide e quem executa?

- **Negócio**: define prioridades e aceita riscos dentro de sua autoridade
  - Linha de negócio, decisões voltadas ao core business da empresa, de onde ela tira dinheiro
  - É ele quem vai lidar se houver problemas de segurança, compliance ou financeiros
- **Segurança e compliance**: definem requisitos e verificam controler
  - como garantir que não vai ter vazamento de dados
- **Finanças**: acompanha orçamento e custos
- **Plataforma e arquitetura**: implementam padrões e guardrails
  - guardrails: limites de segurança, custos e arquitetura; mesmo que alguem cometa algum desvio, não vai conseguir ultrapassar esses limites
- **Equipes de aplicação**: operam recursos e respondem por seu uso

## Frameworks de apoio

- **COBIT**: governança e gerenciamento de TI
- **ITIL**: gerenciamento de serviços (bem importante)
- **NIST CSF / RMF** (cibersecurity foundation e risk management framework): segurança e gestão de risco
- **ISO / IEC 27001 e 27018**: controles cloud e proteção de dados pessoais em nuvem publica, respectivamente
  - familia ISO 27000, que trata de segurança da informação
    - 27001: como implementar um sistema de gestão de segurança da informação (SGSI)
    - 27005: analise de risco
    - 27017: controles de segurança para serviços em nuvem
    - 27018: proteção de dados pessoais em nuvem publica
- **Cloud Adoption Framework (CAF)**: orientacao pratica para adoção e governança

## Politicas, Processos e Guardrails

- **Política**: bancos de produção Não podem ter acesso público
- **Processo**: definir como provisionar, verificar e aprovar exceções
- **Guardrail**: controle técnico que aplica ou verifica a política, como um firewall ou uma regra de IAM

**Exemplo**: impedir a criação de um banco com endpoint público
> Endpoint público: acessar o endpoint fora da rede privada, sem VPN ou proxy reverso
> Não é interessante deixaar um banco com endpoint público, pois ele pode ser acessado de qualquer lugar, aumentando o risco de ataques e vazamento de dados. O ideal é que o banco seja acessado apenas por aplicações que estão dentro da rede privada, ou seja, que não tenham acesso público.
> Para resolver isso utilizam políticas, processos e guardrails.

**O objetivo é evitar o erro, não apenas documenta-lo.**

## Previnir, detectar ou corrigir

- **Preventivo**: bloquear a criação de um recurso fora do padrão
- **Detectivo**: alertar quando um recurso viola uma política
- **Corretivo**: remover uma regra indevida após validação
- **Nem toda correção deve ser automática**: pode afetar a disponibilidade
- **Exemplos**: Azure Policy, AWS Config, GCP Organization Policy, Terraform Sentinel, Open Policy Agent (OPA), Service Control Policies (SCPs)

> Tentar fazer tudo.
> A LGPD diz que se tem posse de dados pessoais, vc tem obrigacao legal (a nivel de processo legal) de proteger esses dados, mesmo que vc nao seja o dono deles. Se houver vazamento, a responsabilidade é sua.
> Não diz que não pode ter vazamento, mas que se houver, vc é responsável. Você tem que, no mínimo, ter processos e controles para ao menos tentar evitar o vazamento. Se acontecer, você tem que ter processos e controles para mitigar o impacto e notificar os envolvidos.

## Configuration drift: quando o real muda

- Terraform define uma regra de firewall restrita à rede interna
- Um administrador altera a regra diretamente no portal da cloud
- A configuração real não está mais de acordo com a configuração desejada

**Detectar**: comparar configuração real com a configuração desejada (ex: Terraform plan)
**Corrigir**: restaurar o padrão ou aprovar e versionar a mudança

> Security Health Checking: ferramenta que verifica se a configuração real está de acordo com a configuração desejada. Se houver divergência, é chamado de drift. 