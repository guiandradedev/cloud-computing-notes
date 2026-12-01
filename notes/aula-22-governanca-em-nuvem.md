## Governança em Nuvem

## A liberdade da nuvem tem um preço

- Uma equipe cria 30 VMs para um teste e esquece de desligá-las.
- Outra libera o acesso público a um banco de dados.
- Ninguém sabe quem é responsável por parte dos recursos.
- Como evitar esses problemas sem exigir aprovação para tudo?

## Relembrando o CMM

- **Nível 3 – Defined**: processos documentados e padronizados.
- **Nível 4 – Quantitatively Managed**: desempenho medido e controlado quantitativamente.

Na nuvem: primeiro definimos padrões; depois medimos sua eficácia. Maturidade não depende de usar uma tecnologia específica.

## Governança não é gerenciamento

**Governança**:
- Avalia as necessidades e os objetivos da organização.
- Estabelece diretrizes, prioridades, políticas e limites de risco.
- Define quem possui autoridade para tomar decisões.
- Supervisiona os resultados e o cumprimento das diretrizes.

**Gerenciamento**:
- Planeja, implementa e opera os recursos e serviços.
- Toma decisões dentro dos limites estabelecidos pela governança.
- Monitora o desempenho e realiza ajustes operacionais.
- Reporta resultados e propõe melhorias.

**A governança estabelece as regras do jogo, define os resultados esperados e avalia se eles estão sendo atingidos. O gerenciamento joga o jogo, tomando decisões e utilizando os recursos disponíveis para atingir esses resultados.**

## O que precisamos controlar?

- **Segurança**: quem pode acessar e modificar recursos?
  - Muito mais ponto de vulnerabilidade
- **Custos**: quem consome, quanto gasta e por quê?
  - Se não houver parâmetros bem definidos, o custo pode sair do controle
- **Dados e conformidade**: onde estão e como são protegidos?
  - LGPD e marco civil da internet
- **Arquitetura**: quais serviços, regiões e padrões são permitidos?
  - Arquitetura de solução: até onde pode abrir
- **Operações**: como detectar e corrigir desvios (drift)?

## Quem decide e quem executa?

- **Negócio**: define prioridades e aceita riscos dentro de sua autoridade
  - Linha de negócio, decisões voltadas ao core business da empresa, de onde ela tira dinheiro
  - É ele quem vai lidar se houver problemas de segurança, compliance ou financeiros
- **Segurança e compliance**: definem requisitos e verificam controles
  - como garantir que não vai ter vazamento de dados
- **Finanças**: acompanha orçamento e custos
- **Plataforma e arquitetura**: implementam padrões e guardrails
  - guardrails: limites de segurança, custos e arquitetura; mesmo que alguem cometa algum desvio, não vai conseguir ultrapassar esses limites
- **Equipes de aplicação**: operam recursos e respondem por seu uso

## Frameworks de apoio

- **COBIT**: governança e gerenciamento de TI
- **ITIL**: gerenciamento de serviços (bem importante)
- **NIST CSF / RMF** (cybersecurity framework e risk management framework): segurança e gestão de risco
- **ISO / IEC 27017 e 27018**: controles cloud e proteção de dados pessoais em nuvem publica, respectivamente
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

## Landing zones: liberdade com controle

- Ambiente-base padronizado para receber aplicações e equipes.
- Separa produção, desenvolvimento e serviços compartilhados.
- Estabelece identidade, rede, logs, políticas e orçamento.
- Permite provisionar contas ou assinaturas com padrões já aplicados.
- Em multi-cloud, os objetivos são comuns; os mecanismos podem variar.

## Governança como código

- **IaC**: descreve a infraestrutura desejada em código versionado.
- **Policy as Code**: descreve regras verificáveis automaticamente.
- **Pipeline CI/CD**: verifica políticas antes de aplicar o Terraform.

**Exemplo**: rejeitar uma regra de firewall que permite SSH de qualquer origem.

Controles na plataforma continuam necessários para mudanças fora do pipeline.

## Configuration drift: quando o real muda

- Terraform define uma regra de firewall restrita à rede interna
- Um administrador altera a regra diretamente no portal da cloud
- A configuração real não está mais de acordo com a configuração desejada

**Detectar**: comparar configuração real com a configuração desejada (ex: Terraform plan)
**Corrigir**: restaurar o padrão ou aprovar e versionar a mudança

> Security Health Checking: ferramenta que verifica se a configuração real está de acordo com a configuração desejada. Se houver divergência, é chamado de drift.

## FinOps: quem paga pela nuvem?

- **FinOps**: maximizar o valor agregado do consumo com responsabilidade compartilhada.
- **Visibilidade**: tags de projeto, ambiente e responsável.
- **Controle**: orçamentos, alertas e previsão de gastos.
- **Otimização**: rightsizing, desligamento de ociosos e compromissos de uso.
- A meta não é gastar o mínimo, mas gastar de forma eficiente.

### FinOps na prática: VMs de laboratório

- **Cenário**: 20 VMs a US$ 0,20 por hora, ligadas continuamente.
- 24 h × 30 dias × 20 VMs: **US$ 2.880 por mês**.
- 8 h × 22 dias úteis × 20 VMs: **US$ 704 por mês**.
- Economia de computação: **US$ 2.176/mês (aprox. 76%)**.
- Hipótese: cobrança por hora; discos e outros custos não incluídos.

## Dados e conformidade

- **Classificação**: quais dados são públicos, internos ou sensíveis?
- **Ciclo de vida**: retenção, backup e descarte seguro.
- **Residência**: onde os dados são armazenados e processados?
- **Soberania**: quais jurisdições e leis incidem sobre os dados?
- **LGPD e GDPR**: mapear fluxos, riscos, responsabilidades e evidências.

## Responsabilidade compartilhada

- **Provedor**: segurança da infraestrutura física e dos serviços sob sua gestão.
- **Cliente**: dados, identidades, permissões e configurações sob seu controle.
- **IaaS**: o cliente normalmente administra também o sistema operacional.
- **PaaS / SaaS**: mais responsabilidades operacionais passam ao provedor.
- Ter um provedor certificado não torna a aplicação automaticamente conforme.

## Como saber se a governança funciona?

- **Cobertura de tags**: recursos corretamente identificados / total.
- **Conformidade**: recursos aderentes às políticas / avaliados.
- **Tempo médio** para corrigir violações detectadas.
- **Custo** por aplicação, transação ou unidade de negócio.
- Definir responsável, meta e ação para cada indicador.

## Quando a governança atrapalha?

- Produção está indisponível e o pipeline bloqueia uma correção urgente.
- Desabilitar todos os controles não é uma boa solução.
- **Exceção**: autorização explícita, escopo e prazo limitados.
- Registrar o risco, monitorar a mudança e revisar após o incidente.
- Boa governança torna o caminho correto o mais fácil de seguir.

## Revisão

- Qual é a diferença entre governança e gerenciamento?
- Como uma landing zone ajuda a reduzir riscos?
- Qual é a diferença entre IaC e Policy as Code?
- Um alerta de orçamento impede novos gastos?
- Como tratar uma exceção de segurança em produção?

## Estudo de caso – atividade complementar

- Uma empresa possui três equipes e ambientes de dev e produção.
- Há VMs ociosas, acessos excessivos e recursos sem tags.
- Defina uma estrutura de contas, três políticas e seus guardrails.
- Proponha dois indicadores e um processo de exceção.
- Justifique como manter autonomia sem comprometer segurança e custos.
