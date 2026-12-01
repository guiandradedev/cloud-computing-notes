## Automação em Nuvem

> Gerenciamento de instâncias em execução; gerenciamento de rede (e.g. SDN)
> Perigoso quebrar sistemas em produção, deve tomar cuidado

> Três frentes de automação em nuvem:
> - orquestração: usar automação para gerenciamento e coordenacao de recursos para dinamicamente gerenciar o ambiente (Kubernetes define o ambiente desejado e ele cria com base nisso)
> - configuração: considerando um ambiente instalado e executando, usar modalidades de configuração para garantir que os ambientes estão com as configurações adequadas. Permite automatizar manutenção, gerenciamento e configuração de múltiplos ambientes, deixando as máquinas "no mesmo nível"
> > Em ambos os casos acima parte da premissa que o ambiente ja ta instalado e executando
> - provisionamento: considerando ambiente fisico pronto, criar a infraestrutura virtual de forma automatizada (e.g. Terraform e Ansible)
> - testes automatizados, por exemplo RobotFramework

### Orchestration

- Processo de coordenação e automação de múltiplas tarefas inter-relacionadas em sistemas complexos;
- Vai além da automação simples, organizando fluxos de trabalho para provisionamento, configuração e gerenciamento;
- Essencial para operações em larga escala e para automação de infraestrutura em nuvem.
  
#### Objetivos

- Coordenação de recursos: gerenciar e sincronizar a interação entre diversos componentes distribuidos;
- Automação escalável: permitir a automa;cão d eprocesoss repeititvos, reduzindo a intervenção manual e erros humanos;
- Monitoramento e ajuste: prover monitoramento continuo do sistema e realizar ajustes automáticos conforme a necessidade;
- Abstração de complexidade: simplificar a interação com múltiplos serviços, permitindo aos usuários focarem no resultado final.
    - Por exemplo o SDN, o usuário não precisa lidar diretamente com código Cisco em cada um dos dispositivos, permitindo facilitar o processo
    - No entanto, o ponto não é **se vai dar problema** e passa a ser **quando vai dar problema** e o usuário precisa saber debuggar. Abstração gera dependência no fornecedor, se houver falha depende da espera para resolver.

#### Características

[...]

#### Exemplo: Kubernetes

[...]

##### Integração de Kubernetes com outros produtos de automação para cloud

### Configuração

#### Ansible

> Especializado em configuração, ele pode fazer provisionamento mas não é pra isso
> Especializado em configuração/gerenciamento de servidores e rede

- Simples de usar: configuração e automação com **playbooks** yaml, que são de fácil leitura e edição; 
- Sem necessidade de Agente: executa tarefas remotamente via SSH, sem exigir instalação de software adicional nos servidores;
  - Não precisa ter agente separado para windows, linux, etc. Cria a interação abstraida no Ansible e ele converte para operações nativas;
- Modularidade: oferece uma vasta bilioteca de módulos para integração com diversos sistemas (nuvem, containers, )
- Idempotencia: garante que um playbook sempre deixará o sistema no estado desejado, mesmo que executado varias vezes.

##### Idempotência

Refere-se a propriedade de uma operação em que executar a mesma ação várias vezes produz o mesmo resultado que executa-la uma única vez. 
Isso significa que, independente de quantas vezes a operação seja repetida, o estado final do sistema não será alterado após a primeira execução bem sucedida.
Exemplos:
- Trancar a porta de um carro com controle remoto não altera o estado após apertar varias vezes o botão se ele já estiver travado. Independente da quantidade de vezes que apertar, ele não altera o estado até pressionar o botão de abrir.

###### Exemplos de idempotência

[...]

###### Idempotência no Ansible

**Automação com Ansible**: quando você define um playbook no ansible, ele executa tarefas de maneira idempotente. Por exemplo, ao usar o Ansible para instalar um pacote:
- se o pacote ja tiver instalado, ele não tentará instalar

[...]

##### Exemplo de playbook

> Instalação de apache
>
> become: yes -> preciso virar root? sim
> instância o módulo apt para instalação de pacote. Ele usa o state para ver se o pacote apache ta instalado, se não, instala
[...]

##### Outros módulos muito utilizados

- **Yum**
- **Template**
- **User**
- **Git**: permite clonar ou atualizar repositórios git nos hosts de destino
- **docker_container**: permite gerenciar containers Docker diretamente a partir de um playbook

[...]

#### Terraform

> Provisionamento de nuvem

- Terraform é uma ferramente opensource de IaC (Infraestrutura como código) desenvovida pela HashiCorp (mesmo dono do Vagrant);
- Objetivo: automatizar o provisionamento e gerenciamento de infraestrutura usando um modelo declarativo;
- Multi-Cloud: funciona com provedores como AWS, Azure, GCP além de soluções locais (VMWare, OpenStack).
  - Não da pra pegar o mesmo arquivo e usar em todos por particularidades, mas as modificações não são complexas como recriar em outra cloud.

##### Perdi aqui

[...]

##### Características

- Configuração (.tf)

[...]

##### Fluxo de trabalho

- Escrever configuração em arquivos `.tf`
- `terraform init`
  - inicializar o diretório de trabalho e baixa os provedores necessários
- `terraform plan`
  - gera um plano mostrando o que será criado, modificado ou destruido;
- `terraform apply`
  - aplica as mudanças e provisiona os recursos
- `terraform destroy`
  - remove os recursos provisionados, se necessário

##### Estado declarativo e idempotência