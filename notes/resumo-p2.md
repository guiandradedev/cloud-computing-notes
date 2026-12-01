# Conteúdo da prova: aulas 14 a 22 + seminários

Montado a partir das notas (`notes/aula-14` a `aula-22`) e dos PDFs em `materials/`, que completam os trechos `[...]` das notas. Também usa os 12 seminários em `notes/seminarios/Seminarios Cloud 2026/` (slides; os vídeos de demo não foram vistos).

---

## Aula 14: Armazenamento em nuvem
*Não tem PDF dessa aula, então esta parte veio só das notas, que estão incompletas.*
- **Três tipos de armazenamento:**
  - **File:** organizado em pastas, compartilhado entre várias máquinas, acessado por NFS. Tem permissões e integração com AD.
  - **Block:** o disco aparece como um *block device* e cada bloco é acessado direto pelo endereço. Tem alto I/O e serve para bancos de dados e SO. Criptografa em trânsito e em repouso.
  - **Object:** cada objeto tem os dados, metadados e um ID único. Não tem hierarquia, é acessado por API REST/HTTP (ex.: S3) e escala até petabytes. A latência é maior que no block e não serve para alterar pedaços de um arquivo.
- **Database storage:** SQL e NoSQL. Exemplo da aula: o SQLite não aceita acesso simultâneo.
- **Comparação:** quando usar cada tipo, em desempenho e caso de uso.

## Aula 15: Automação em nuvem
- **Frentes de automação:** orquestração, configuração, provisionamento e testes automatizados.
- **Orquestração:**
  - Objetivos: coordenar recursos, automatizar em escala, monitorar e ajustar, abstrair a complexidade.
  - Características: integração de ferramentas, escala dinâmica, automação de ponta a ponta, autocorreção.
  - Exemplo: Kubernetes integrado com OpenDaylight (SDN, CNI, OVS/OVN) e com HAProxy como Ingress Controller.
- **Ansible:**
  - Usa playbooks em YAML, não precisa de agente (usa SSH), é modular e idempotente.
  - Trabalha com **estado desejado**.
  - Módulos principais: apt, yum, template (Jinja2), user, git, docker_container.
- **Idempotência:**
  - Exemplo do professor: a trava do carro.
  - GET e PUT são idempotentes.
  - Um `UPDATE ... SET nome='Maria'` também é idempotente.
- **Terraform:**
  - O que é IaC e suas vantagens: automação, repetibilidade, versionamento.
  - Conceitos: HCL, *providers*, `terraform.tfstate` e módulos.
  - Fluxo: `init → plan → apply → destroy`.
  - Estado precisa ser bem cuidado: guardado remotamente (S3/Blob) e com bloqueio (*lock*).
  - Modelo declarativo e idempotente.
- **Ansible × Terraform:**
  - Foco: configuração × provisionamento.
  - Abordagem (segundo os slides): YAML imperativo × HCL declarativo.
  - Ciclo de vida coberto por cada um.
- **Benefícios:** menos erro manual, eficiência, escala e consistência.
- **Desafios:** gerenciar o estado, custo e complexidade.
- **Atividade da aula:** comparar Terraform × Vagrant.

## Aula 16: Mecanismos especializados (a nota está quase vazia; o PDF é o mais longo de todos)
- **Escala:**
  - Termos: scale out/in (horizontal) e scale up/down (vertical).
  - **Automated Scaling Listener:** fica perto do firewall e pode rejeitar requisições quando atinge o limite de instâncias.
  - Tipos de elasticidade: reativa, preditiva e programada.
  - Controles: mínimo e máximo de instâncias, **cooldown** e **histerese**.
  - Métricas usadas: CPU/memória, requisições por segundo, tempo de resposta, filas.
- **Load balancer:**
  - Formas de implementação: gateway, L2 (troca o MAC, *direct routing*), L7 e DNS (GeoDNS).
  - **L4 × L7**.
  - **Reverse proxy × load balancer**.
  - **TLS:** *termination*, *passthrough* e *re-encryption*.
  - **Session affinity:** por cookie, IP ou ID de sessão. Desvantagem: a carga fica desigual.
  - **Algoritmos:** Round-Robin, Weighted RR, Least Connections, Least Response Time, IP Hash.
  - Exemplos: hardware (F5, Citrix), software (HAProxy, NGINX, Envoy, LVS/keepalived) e serviços cloud (ELB).
  - Integração com auto scaling: health check antes de entrar no pool e *draining* das conexões antes de remover.
- **SLA Monitor:**
  - Monitoramento **sintético × RUM** (usuários reais).
  - Funções: disponibilidade, reparo automático, relatórios.
- **Health checkers:**
  - Métodos: TCP, HTTP ou checagem profunda.
  - Tipos: *listener*, integridade estática, integridade dinâmica, carga/performance.
  - Parâmetros: intervalo, *timeout*, limiares. Parâmetros agressivos geram falsos positivos.
  - Probes do Kubernetes: **liveness, readiness e startup**.
  - Exemplos com keepalived: `TCP_CHECK` e `MISC_CHECK`.
- **Pay-Per-Use Monitor:** diferença entre **metering** (medir o uso) e **billing** (cobrar).
- **Audit Monitor:**
  - Logs operacionais × logs de auditoria (quem fez, quando, em qual recurso).
  - Cuidados com os logs: integridade e retenção.
- **Failover:**
  - Modos **Active-Active × Active-Passive**.
  - **Failover × failback**.
  - **RTO × RPO**.
  - **Split-brain** e como evitar: **quorum**, **witness**, **fencing/STONITH**.

## Aula 17: DevOps e CI/CD
- **Etapas de um release:** ideia → requisitos → código → testes → empacotamento → deploy → operação e monitoramento.
- **Desafios:**
  - Comunicação entre Dev e Ops.
  - Conflito de interesses entre os dois times.
  - Segurança (CID).
  - Testes.
  - Atividades manuais.
- **DevOps:** conceitos, ferramentas e boas práticas.
- **Diferença entre os três termos (muito provável na prova):**
  - **CI:** integra o código com frequência, com build e testes automáticos.
  - **Continuous Delivery:** o código fica sempre pronto para publicar, mas a ida para produção pode depender de **aprovação manual**.
  - **Continuous Deployment:** vai para produção automaticamente, sem aprovação manual.
- **Azure DevOps:** versão Services (SaaS) × Server (on-prem). Componentes: Boards, Repos, Pipelines, Test Plans, Artifacts.
- **Testes:**
  - Tipos: unitário, integração e E2E.
  - O que roda em cada branch: feature/PR, develop/main, produção.
- **GitHub Actions:**
  - Runners *GitHub-hosted × self-hosted*.
  - Workflows em `.github/workflows`.
  - Jobs com `needs:`.
  - `services:` (ex.: Postgres) e docker-compose nos testes.
  - Vantagens de usar containers: isolamento, reprodutibilidade, flexibilidade.

## Aula 18/19: Waterfall e requisitos (`aula-18.md`)
- **Waterfall × Ágil:** quando usar cada um.
- **Análise de requisitos:** elicitação → análise e priorização → especificação → validação.
- **Artefatos:** RF, RNF, caso de uso e critério de aceite (com exemplos de rollback de migração).
- **Planejamento:**
  - **WBS** mostra *o que* entregar.
  - **Gantt** mostra o cronograma (não é exclusivo do Waterfall).
  - **Caminho crítico**.

## Aula 20: Técnicas de consultoria e de apresentação
- **Consultoria:**
  - Objetivo: transformar necessidades do cliente em requisitos verificáveis.
  - Levantamento: preparar → mapear stakeholders → coletar → analisar → validar → registrar.
  - Stakeholders: patrocinador, usuários, arquitetura, segurança, finanças (BOM).
  - Técnicas de coleta: entrevista, questionário, workshop, observação passiva, documentos, métricas e logs.
  - Entrevista: explorar → aprofundar → quantificar → confirmar.
  - Perguntas abertas. Evitar perguntas induzidas, vagas ou prematuras.
  - **Escuta ativa**.
  - Converter fala vaga em requisito verificável (ex.: "não pode parar" vira "≥ 99,9%").
  - Classificar em funcional, não funcional e restrição.
  - Critério de aceite, conflitos entre áreas, matriz de rastreabilidade.
- **Apresentação:**
  - Adaptar a fala à audiência.
  - Ensaiar com *dry run* em 3 rodadas.
  - Preparar abertura e conclusão.
  - Contato visual, postura, voz.
  - Plano para quando der branco.
  - Narrativa: problema → raciocínio → conclusão.
  - Controle do tempo.

## Aula 21: Segurança em nuvem
- **Pilares:** confidencialidade, integridade e disponibilidade, mais **autenticidade e não repúdio**.
  - Exemplo do professor: uma foto colada no RG torna o documento autêntico mas não íntegro.
- **Segurança × disponibilidade** (exemplo: MFA).
- **Datacenter × nuvem:** na nuvem, uma configuração errada feita por API se replica automaticamente.
- **Workloads:**
  - Hardening (inclui kernel monolítico × modular, comentado em aula), patches, privilégio mínimo, EDR.
  - Zero-day, Zero-trust e SSO.
  - Toda automação deve ter uma identidade própria, não a do usuário que a criou.
- **Responsabilidade compartilhada** em IaaS, PaaS e SaaS.
- **Isolamento:** hypervisor, containers (namespaces e cgroups, imagens, uso de privilégios) e multitenancy.
- **Kubernetes gerenciado:** RBAC, service accounts, Pod Security (*Baseline/Restricted*), NetworkPolicies.
- **SaaS:** um link público mal configurado pode vazar dados.
- **Identidades e IAM:**
  - Identidades de pessoas e de workloads.
  - Preferir identidades gerenciadas e credenciais temporárias.
  - **Least privilege**.
- **Rede:** VPC/VNet, security groups, ACLs, evitar IP público.
- **Dados:** TLS e criptografia em repouso, Key Vault.
- **Plano de controle × plano de dados**.
- **Riscos típicos:**
  - Bucket público, regras de rede amplas demais, roles com permissão excessiva, IaC com erro.
  - *Noisy neighbor*.
  - **SSRF + metadata service** (proteção: IMDSv2).
- **Controles:**
  - CSPM.
  - Tipos: preventivo, detectivo, corretivo.
  - Monitoramento, contenção e recuperação (RPO/RTO).
- **Estudo de caso do bucket público.**

## Aula 22: Governança em nuvem
- **Relação com o CMM:** níveis 3 e 4.
- **Governança × gerenciamento:** a governança "define as regras do jogo" e o gerenciamento "joga o jogo".
- **O que controlar:** segurança, custos, dados e compliance, arquitetura, operações.
- **Papéis:** negócio, segurança/compliance, finanças, plataforma, times de aplicação.
- **Frameworks:** COBIT, ITIL, NIST CSF/RMF, ISO 27001/27017/27018, CAF.
- **Política → processo → guardrail.**
  - Exemplo: impedir banco de dados com endpoint público.
- **Tipos de controle:** preventivo, detectivo, corretivo. Nem toda correção deve ser automática.
  - Ferramentas: Azure Policy, AWS Config, SCPs, OPA.
- **Landing zones.**
- **IaC × Policy as Code.**
- **Configuration drift:** detectar com `terraform plan`.
- **FinOps:**
  - Tags, orçamentos e alertas, rightsizing.
  - Exemplo de cálculo: 20 VMs custam US$ 2.880 ligadas direto e US$ 704 só em horário útil, economia de ~76%.
- **Dados:** classificação, ciclo de vida, residência, soberania, LGPD/GDPR.
- **Indicadores:** cobertura de tags, % de conformidade, tempo médio para correção, custo por unidade.
- **Processo de exceção:** autorização explícita, escopo e prazo limitados, revisão depois.

---

## Seminários

| Seminário | O que mais deve cair |
|---|---|
| **Ansible** | Agentless (SSH + Python), modelo push, nó de controle × nós gerenciados. Inventário (`hosts.ini`, grupos, grupo `all`). Comando ad-hoc (`-m`, `-a`, `-b`). Playbook (`hosts`, `become`, `tasks`). Status ok/changed/failed. Paralelismo de 5 forks. Vagrant cria as VMs e o Ansible configura. |
| **Terraform** | Imperativo × declarativo. Resource e provider. **State**: código × state × infraestrutura real. Símbolos do plan (`+ ~ - -/+`). Grafo de dependências (`terraform graph`). Licença mudou para BSL e surgiu o OpenTofu. Comparação com Ansible, CloudFormation/Bicep e Pulumi. |
| **AWS Lambda** | FaaS orientado a eventos. Handler(event, context). Ciclo INIT/INVOKE/SHUTDOWN e **cold start** (Provisioned Concurrency, SnapStart). Firecracker. Concorrência (1.000 por região, Reserved × Provisioned). Cobrança por requisição + GB-s. Limites: 15 min, 10 GB de memória. É stateless. Comparação com ECS e EC2. |
| **Azure Functions** | Evento → **trigger** (exatamente 1 por função) → função → **binding** → serviço. Function App. Triggers HTTP (limite de 230 s), Timer (CRON), Blob e fila. Planos: Flex Consumption, Consumption (10 min), Premium, Dedicated. Quando usar Functions × container × VM. |
| **Azure Key Vault** | O problema dos segredos no código: histórico do git, `.env`, *secret sprawl*. Secrets, keys e certificates. Managed identity + Entra ID. RBAC (Secrets User). Firewall e Private Endpoint. Soft delete, versionamento e um cofre por ambiente. |
| **HashiCorp Vault** | Segredos estáticos (KV) × **dinâmicos**. Lease: renovação e revogação. Criptografia como serviço (Transit). **Seal/unseal com Shamir**. Barreira AES-256-GCM. "Tudo é path". Tokens service × batch. **Secret Zero** e AppRole (Role ID + Secret ID). Políticas em HCL com deny-by-default. Audit device. |
| **Azure Resource Manager** | Escopos: management group → subscription → resource group → resource. **RBAC** (principal + role + scope, modelo aditivo), **Policy** (avalia o estado do recurso, não quem age, e seus *effects*), **Lock** (CanNotDelete/ReadOnly, só no plano de controle) e **Tag** (a única que **não é herdada**). Plano de controle × de dados. Bicep e templates ARM. What-if. Modo incremental × completo. Comparação com GCP, AWS e OCI. Resource manager de nuvem × gerenciador de cluster (YARN, Mesos, Borg, K8s). |
| **Jenkins** | Controller × agents (SSH, JNLP, WebSocket). Agentes Docker e pods efêmeros no Kubernetes. Pipeline as code (Jenkinsfile). Pipeline declarativo × scriptado. Plugins. Polling × webhook. Desvantagens: *plugin hell*, consumo alto, interface datada. |
| **Prometheus** | Modelo **pull** (scrape por HTTP) × push. Exporters (node_exporter na porta 9100, `/metrics`). Tipos de métrica: counter, gauge, histogram, summary. PromQL. Service discovery. Alertmanager e Grafana. Recording rules × alert rules. **Não serve para faturamento nem para logs.** |
| **OpenStack** | Nuvem privada open source. Componentes: **Nova** (compute), **Neutron** (rede), **Keystone** (identidade), **Glance** (imagens), **Cinder** (block), **Swift** (objetos), **Horizon** (painel), **Placement**. Fluxo de criação de uma VM. OpenStack × AWS. Quando usar. |
| **VMware NSX** | Virtualização de rede. Três planos: gerenciamento, controle e dados. **Overlay × underlay** (MTU ≥ 1600). **Geneve** (UDP 6081, VNI, TEP). Gateways **Tier-0** (norte-sul, BGP) × **Tier-1** (leste-oeste). **Microsegmentação com DFW** (zero trust, regras por tag). NSX VPC. *(O próprio grupo deixou um slide "Para a prova: seis ideias".)* |
| **Robot Framework** | Testes *keyword-driven*. Arquivo `.robot` com seções Settings e Test Cases. Usa bibliotecas Python. Gera relatórios HTML/XML. Usado para testar IaC e em CI/CD. Vantagens: legibilidade. Desvantagens: lógica complexa fica verbosa, desempenho menor. |

---

## Onde focar

- **Aula 16:** quase não está nas notas e é a que tem mais conteúdo no PDF.
- **Aula 14:** não tem PDF. Se tiver os slides, vale conferir.
- **Slides de "Revisão":** o professor colocou perguntas de revisão no fim das aulas 21 e 22, fortes candidatas a questão:
  - O que muda na responsabilidade entre IaaS, PaaS e SaaS?
  - Por que o isolamento é central na nuvem?
  - Governança × gerenciamento.
  - Para que serve uma landing zone?
  - IaC × Policy as Code.
  - Um alerta de orçamento impede novos gastos?
  - Como tratar uma exceção de segurança em produção?
- **Temas que se repetem entre aulas e seminários:** idempotência e estado declarativo (Ansible e Terraform), gestão de segredos (Key Vault e Vault), CI/CD (aula 17 e Jenkins) e governança (aula 22 e ARM).
