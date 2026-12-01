## Introdução a Segurança em Nuvem

[...]

## Autenticidade e Não Repudio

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

[...]

- **Datacenter tradicional**: a organização administra diretamente instalação física, hardware, conectividade, virtualização e camadas de software.
- **Nuvem pública**: o provedor assume parte das camadas, a divisão depende de IaaS, PaaS ou SaaS
- **Mudança central**
- **Consequências**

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

###
[...]

### Multitenancy: Isolamento de clientes

- **Conceito**: tenants distintos utilizam recursos físicos ou lógicos compartilhados do mesmo provedor.
- **Isolamento**: o provedor implementa separação entre clientes em computa;cão, rede, armazenamento e plano de controle.
- **Configuração do cliente**: permissões, segregação de ambientes e controles de compartilhamento continuam necessários
- **Ponto de atenção**: isolamento entre tenants e contenção de desempenho são preocupações diferentes.

> Ao acessar o outlook da PUC não pode aparecer dados do outlook da USP, mesmo que ambos estejam na mesma nuvem. O provedor deve garantir o isolamento entre tenants, mas o cliente deve configurar corretamente as permissões e controles de acesso para evitar vazamento de dados.
> 
> Security By Design: segurança incorporada desde o início do projeto, não como um complemento posterior. Inclui práticas como criptografia, autenticação forte, controle de acesso, monitoramento e auditoria.

### Segurança no Kubernetes Gerenciado

- **Serviço gerenciado**: conforme a oferta, o provedor administra o plano de controle, atualizações e/ou dos nós.
- **Acesso à API**: RBAC e service accounts devem ter permissões restritas.
- **Pods**: aplicar políticas de segurança (baseline/restricted) e evitar execução privilegiada desnecessária
- **Rede e imagens**: Network Policies, quando suportada pelo CNI, e controle de origem/versão das imagens
- **Mensagem**
[...]
> No Minikube não precisa se preocupar tanto pois é um ambiente de estudo, mas em produção é importante entender como lidar com o cluster a nível de permissão dos containeres, namespaces, RBAC, network policies, secrets e configuração de pods. O provedor gerenciado oferece abstração e simplificação, mas a responsabilidade de segurança ainda recai sobre o cliente. Root ou rootless

### Segurança em aplicações SaaS

- **Provedor**: opera a aplicação, infraestrutura e os componentes sob sua gestão contratual.
- **Cliente**: configura usuários, grupos, compartilhamento, permissões e políticas de renteção disponíveis.
- **Integrações**: conectores e aplicações de terceiros podem receber acesso aos dados; revisar autorizações
[...]

## Identidades na Nuvem

- **Pessoas**: administradores e usuários acessam controles, portais e aplicações; o acesso depende de identidade e política.
- **Workloads**
- **Prática cloud**:
- **Ponto crítico**: proteger a identidade é tão importante quanto proteger a rede.

[...]

> IAM: Identity and Access Management, gerenciamento de identidades e acessos; controle de quem pode acessar o que, quando e como. Quem implementa o RBAC

## IAM


[...]

## Isolamento de rede em cloud
da pra fazer deploy por etapas em multitenant?
