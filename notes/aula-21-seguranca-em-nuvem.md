## Introdução a Segurança em Nuvem

**Segurança em nuvem**: políticas, processos e controles para proteger identidades, dados, aplicações e infraestrutura em serviços cloud.
- **Desafios específicos**: APIs públicas, automação, elasticidade, ambientes multitenant e configurações compartilhadas.
- **Objetivo**: preservar confidencialidade, integridade, disponibilidade, autenticidade e conformidade sem comprometer a operação.

## Pilares da Segurança da Informação

- **Confidencialidade**: garante que a informação estará acessível apenas para pessoas autorizadas.
- **Integridade**: visa garantir que os dados não sejam corrompidos durante o tráfego entre dois pontos na rede ou quando armazenados.
- **Disponibilidade**: os dados precisam estar seguros e disponíveis para serem acessados a qualquer momento pelos usuários autorizados.

## Autenticidade e Não Repudio

- **Autenticidade**: os dados são legítimos, tendo sua origem aquela que deveria ser, e não foram falsificados.
- **Não repúdio**: a garantia de que uma pessoa ou entidade não possa negar a autoria de ações ou informações fornecidas.

> Autenticidade: documento ser verdadeiro, origem real, não falsificado
> Integridade: documento não foi alterado, corrompido, adulterado
> Pode ser autentico e não integro, ou integro e não autentico: colar uma foto em um RG é autentico mas não integro; criar um documento falso é integro mas não autentico.

## Segurança vs. Disponibilidade

- **Ponto de partida**: restrições de acesso podem reduzir a conveniência para o usuário, mas não necessariamente a disponibilidade técnica.
- **Distinção**: facilidade de acesso é diferente de disponibilidade, que é a capacidade do serviço estar operacional quando necessário.
- **Na nuvem**: MFA pode adicionar uma etapa ao login; redundância, múltiplas zonas e proteção contra DDoS aumentam a resiliência e disponibilidade do serviço.
- **Conclusão**: Segurança e disponibilidade devem ser projetadas em conjunto, equilibrando risco, operação e experiência do usuário.

## Segurança em Nuvem

### Datacenter x Nuvem: o que muda:

- **Datacenter tradicional**: a organização administra diretamente instalação física, hardware, conectividade, virtualização e camadas de software.
- **Nuvem pública**: o provedor assume parte das camadas, a divisão depende de IaaS, PaaS ou SaaS
- **Mudança central**: recursos são criados por APIs e políticas; uma configuração incorreta pode ser replicada automaticamente.
- **Consequência**: a segurança precisa acompanhar o provisionamento, a operação e a remoção de recursos.

### Segurança de Servidores e Workloads

Independente da hospedagem, workloads exigem configuração segura, atualização e monitoramento.
- **Sistema opereacional e aplicações**: hardening, patches, privilégio mínimo, EDR e correção de vulnerabilidades.
- **Rede e acesso**: segmentação, portas estritamente necessárias, identidade de serviço e acesso administrativo restrito.
- **Automação**: imagens padronizadas, IaC e verificação contínua de configuração.

> se preocupar com hardening
>
> hardening em TI: fortaceler algo, fortaceler por exemplo a infraestrutura elétrica, como nobreak, geradores, bateria etc
> hardening em SO: aumentar o nivel de segurança (remover o que nao precisa como bibliotecas desnecessarias, desabilitar serviços, configurar firewall, etc); não usar kernel modular (atacante pode adicionar novos modulos facilmente) e sim monolitico (mais seguro, mas menos flexivel); desabilitar serviços desnecessarios; desabilitar portas desnecessarias; desabilitar contas de usuario desnecessarias; desabilitar protocolos inseguros; usar criptografia; usar autenticação forte; usar logs e monitoramento; usar backup e recuperação; usar atualizações automáticas; usar controle de acesso baseado em função (RBAC); usar políticas de segurança; usar auditoria e conformidade.
> ataques zero-day: ataques que exploram vulnerabilidades desconhecidas, sem patch disponível; mitigação: monitoramento, detecção de anomalias, segmentação de rede, defesa em profundidade, resposta a incidentes. Ao identificar uma vulnerabilidade, o fornecedor deve liberar um patch de segurança; o administrador deve aplicar o patch o mais rápido possível, testando antes em ambiente de homologação.
> Zero-trust: não confiar no acesso só pq ta vindo de uma fonte segura, não é pq o outro microsserviço ja validou a autenticação e autorização que eu devo confiar também. Cada etapa deve validar a identidade novamente
> SSO (Single Sign-On): autenticação única, permite que o usuário acesse múltiplos serviços com uma única autenticação; vantagem: conveniência e redução de senhas; desvantagem: se comprometido, acesso a todos os serviços; mitigação: MFA, monitoramento, políticas de sessão. Permite barrar o tokem de acesso se houver suspeita de comprometimento, sem precisar invalidar a sessão do usuário em todos os serviços.
>
> Ao criar uma automação, deve criar um ID para a automação com as permissões estritas, e não usar o ID do usuário que criou a automação.
>

### Responsabilidade Compartilhada

- **IaaS**: o provedor protege instalações, hardware e hypervisor; o cliente administra SO convidado, apps, dados e rede lógica.
- **PaaS**: o provedor gerencia também componentes da plataforma; o cliente protege código, dados, acessos e configurações.
- **SaaS**: o provedor opera a aplicação; o cliente continua responsável por usuários, dados e configurações disponíveis.
- **Regra**: a divisão exata varia conforme o serviço e deve ser verificada na documentação do provedor.

### Segurança em Hypervisors

- **Camada de isolamento**: o hypervisor separa VMs que podem compartilhar o mesmo hardware físico.
- **Nuvem pública**: a segurança e a atualização do hypervisor são, normalmente, responsabilidades do provedor.
- **Cliente IaaS**: continua responsável pelo SO convidado, pelos dados, pelas permissões e pela configuração da VM.
- **Ponto arquitetural**: uma falha no isolamento da camada de virtualização pode afetar múltiplos clientes.

### Containers: Isolamento e Responsabilidades

- **Arquitetura**: containers compartilham o kernel do host; namespaces e cgroups fornecem mecanismos de isolamento e limitação.
- **Imagem**: usar bases confiáveis, versões controladas, varredura de vulnerabilidades e evitar segredos embutidos.
- **Execução**: reduzir privilégios, evitar containers privilegiados e aplicar limites de recursos.
- **Em cloud**: o provedor pode administrar os nós ou o plano de controle; a imagem e a configuração do workload continuam exigindo atenção do cliente.

### Multitenancy: Isolamento de clientes

- **Conceito**: tenants distintos utilizam recursos físicos ou lógicos compartilhados do mesmo provedor.
- **Isolamento**: o provedor implementa separação entre clientes em computação, rede, armazenamento e plano de controle.
- **Configuração do cliente**: permissões, segregação de ambientes e controles de compartilhamento continuam necessários
- **Ponto de atenção**: isolamento entre tenants e contenção de desempenho são preocupações diferentes.

> Ao acessar o outlook da PUC não pode aparecer dados do outlook da USP, mesmo que ambos estejam na mesma nuvem. O provedor deve garantir o isolamento entre tenants, mas o cliente deve configurar corretamente as permissões e controles de acesso para evitar vazamento de dados.
> 
> Security By Design: segurança incorporada desde o início do projeto, não como um complemento posterior. Inclui práticas como criptografia, autenticação forte, controle de acesso, monitoramento e auditoria.

### Segurança no Kubernetes Gerenciado

- **Serviço gerenciado**: conforme a oferta, o provedor administra partes do plano de controle e/ou dos nós.
- **Acesso à API**: RBAC e service accounts devem ter permissões restritas.
- **Pods**: aplicar políticas de segurança (baseline/restricted) e evitar execução privilegiada desnecessária
- **Rede e imagens**: Network Policies, quando suportada pelo CNI, e controle de origem/versão das imagens
- **Mensagem**: ter Kubernetes gerenciado não torna automaticamente seguros os workloads implantados.

> No Minikube não precisa se preocupar tanto pois é um ambiente de estudo, mas em produção é importante entender como lidar com o cluster a nível de permissão dos containeres, namespaces, RBAC, network policies, secrets e configuração de pods. O provedor gerenciado oferece abstração e simplificação, mas a responsabilidade de segurança ainda recai sobre o cliente. Root ou rootless

### Segurança em aplicações SaaS

- **Provedor**: opera a aplicação, infraestrutura e os componentes sob sua gestão contratual.
- **Cliente**: configura usuários, grupos, compartilhamento, permissões e políticas de retenção disponíveis.
- **Integrações**: conectores e aplicações de terceiros podem receber acesso aos dados; revisar autorizações
- **Exemplo**: mesmo em um SaaS seguro, um link de compartilhamento configurado como público pode expor dados.

## Identidades na Nuvem

- **Pessoas**: administradores e usuários acessam consoles, portais e aplicações; o acesso depende de identidade e política.
- **Workloads**: VMs, funções serverless e Pods também precisam se autenticar para chamar APIs e acessar dados.
- **Prática cloud**: preferir identidades gerenciadas ou credenciais temporárias em vez de chaves permanentes no código.
- **Ponto crítico**: proteger a identidade é tão importante quanto proteger a rede.

> IAM: Identity and Access Management, gerenciamento de identidades e acessos; controle de quem pode acessar o que, quando e como. Quem implementa o RBAC

## IAM: Quem pode fazer o quê?

- **Identidade**: pode representar uma pessoa, aplicação, VM ou serviço automatizado.
- **Autorização**: policies e roles determinam ações permitidas em recursos específicos.
- **Princípio do menor privilégio (Least Privilege)**: conceder somente as permissões necessárias, pelo período necessário.
- **Exemplo cloud**: uma aplicação que lê objetos de um bucket não precisa criar usuários nem alterar políticas do ambiente.

## Isolamento de rede em cloud

- **Redes virtuais**: VPC/VNet, sub-redes e rotas criam domínios lógicos de conectividade.
- **Controles**: security groups, ACLs e firewalls restringem portas, origens e destinos conforme a arquitetura.
- **Exposição externa**: evitar IP público e administração aberta à Internet quando não forem necessários.
- **Tráfego interno**: segmentar componentes da aplicação e restringir comunicações entre workloads.

> dúvida: da pra fazer deploy por etapas em multitenant?

## Dados, Chaves e Segredos

- **Dados**: criptografia em trânsito (TLS) e em repouso em volumes, bancos e armazenamento de objetos.
- **Chaves e segredos**: usar Key Vault para gestão de chaves ou credenciais, com políticas e auditoria.
- **Acesso à credencial**: autorizar por identidade da aplicação ou workload, não apenas pelo endereço IP da VM.
- **Limitação**: criptografia não compensa permissões excessivas para leitura dos próprios dados.

## APIs e Plano de Controle da Nuvem

- **Plano de controle**: consoles e APIs criam, removem e alteram recursos de computação, rede, armazenamento e IAM.
- **Plano de dados**: é por onde passam as solicitações de uso e os dados das aplicações.
- **Risco cloud**: uma credencial administrativa pode modificar rapidamente muitos recursos via automação.
- **Controles**: IAM, credenciais temporárias, trilhas de auditoria e políticas que impeçam configurações indevidas.

## Riscos na Nuvem: Conceitos Básicos

- **Recurso**: uma VM, bucket, banco gerenciado, cluster, API ou identidade com permissões na plataforma.
- **Exposição**: regras públicas, privilégios excessivos, dados compartilhados ou dependências entre serviços.
- **Risco**: possibilidade de prejuízo considerando probabilidade, impacto e controles existentes.
- **Exemplo**: um bucket contendo dados internos e configurado para acesso público gera risco de exposição de informações.

## Configurações Críticas na Nuvem

- **Storage**: objetos ou buckets tornados públicos por política incorreta de compartilhamento.
- **Rede**: security groups e regras de entrada permitindo acesso mais amplo do que o necessário.
- **Identidade**: roles com ações ou recursos liberados em excesso, inclusive para serviços automatizados.
- **Automação**: templates IaC com erros que se propagam por vários ambientes em poucos minutos.

## Riscos Característicos da Nuvem

- **Resource exhaustion / noisy neighbor**: em ambientes compartilhados, um workload pode disputar CPU, memória ou I/O com outros; cotas e autoscaling também afetam desempenho e custo.
- **SSRF e Metadata Service**: uma aplicação vulnerável pode ser induzida a consultar metadados internos da VM, eventualmente expondo credenciais temporárias. Proteções incluem IMDSv2 (AWS) e privilégio mínimo.

## Governança e Segurança como Código

- **Infrastructure as Code**: revisar templates e aplicar regras antes da criação dos recursos.
- **Guardrails**: usar políticas organizacionais para restringir regiões, recursos e configurações permitidas.
- **CSPM** (Cloud Security Posture Management): detectar desvios de configuração e exposições em diferentes contas e serviços.
- **Governança**: inventário de recursos, classificação de dados, audit trails e revisão periódica.

## Controles de Segurança na Nuvem

- **Preventivos**: policies IAM, bloqueio de acesso público, limites organizacionais e templates aprovados.
- **Detectivos**: logs de APIs, mudanças de configuração, alertas e postura de segurança (CSPM).
- **Corretivos**: revogar credenciais, desfazer uma configuração inadequada e restaurar dados quando necessário.

**Atenção**: o provedor oferece os mecanismos, mas boa parte deles precisa ser configurada pelo cliente.

## Monitoramento e Recuperação

- **Visibilidade**: centralizar logs de identidade, APIs administrativas, rede e serviços de dados.
- **Detecção**: alertar para mudanças inesperadas de permissões, criação de acessos públicos e atividades anômalas.
- **Contenção**: revogar credenciais, isolar recursos comprometidos e preservar registros para investigação.
- **Recuperação**: backups testados, replicação e planos com RPO/RTO coerentes com o negócio.

## Checklist de Segurança em Cloud

- **Quem acessa?** IAM mínimo para usuários, aplicações e pipelines de automação.
- **O que está público?** Revisar IPs, portas, objetos, bancos e APIs expostos.
- **Como os dados são protegidos?** Criptografia, segredos e políticas de compartilhamento.
- **Como detectar erros?** Auditoria de APIs, inventário, alertas e verificação de configuração.
- **Como recuperar?** Backups, testes de restauração e definição de RPO/RTO.

## Caso Prático: Bucket Público

- **Cenário**: uma equipe cria armazenamento de objetos para publicar imagens de um site.
- **Erro**: a mesma política permite leitura pública de todo o bucket, que também contém relatórios internos.
- **Questão 1**: quais decisões de arquitetura e configuração geraram a exposição?
- **Questão 2**: qual é a responsabilidade do provedor e qual é a responsabilidade do cliente?
- **Questão 3**: que políticas e verificações automáticas impediriam a repetição desse erro?
- **Questão 4**: o que fazer sobre o vazamento de dados?

## Revisão

1. O que muda na responsabilidade de segurança entre IaaS, PaaS e SaaS?
2. Por que multitenancy e hypervisors tornam o isolamento um tema central na nuvem?
3. Qual é a relação entre APIs, IAM e configurações incorretas em cloud?
4. Quais controles evitariam a exposição acidental de um bucket com dados internos?
