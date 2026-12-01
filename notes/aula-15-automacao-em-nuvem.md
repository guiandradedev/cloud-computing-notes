## Automação em Nuvem

- O aumento da adoção de nuvem e ambientes complexos de TI gerou a necessidade de automação eficiente.
- A orchestration e ferramentas como Ansible e Terraform desempenham papéis cruciais na simplificação de operações e no gerenciamento de infraestruturas.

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
- Automação escalável: permitir a automação de processos repetitivos, reduzindo a intervenção manual e erros humanos;
- Monitoramento e ajuste: prover monitoramento continuo do sistema e realizar ajustes automáticos conforme a necessidade;
- Abstração de complexidade: simplificar a interação com múltiplos serviços, permitindo aos usuários focarem no resultado final.
    - Por exemplo o SDN, o usuário não precisa lidar diretamente com código Cisco em cada um dos dispositivos, permitindo facilitar o processo
    - No entanto, o ponto não é **se vai dar problema** e passa a ser **quando vai dar problema** e o usuário precisa saber debuggar. Abstração gera dependência no fornecedor, se houver falha depende da espera para resolver.

#### Características

- **Integração de ferramentas**: compatibilidade com várias tecnologias (rede, armazenamento, VMs, containers).
- **Escalabilidade dinâmica**: ajustes automáticos de escala de acordo com a demanda.
- **Automação de fim a fim**: desde o provisionamento até a manutenção contínua.
- **Autocorreção**: capacidade de reagir a falhas ou problemas detectados no ambiente.

#### Exemplo: Kubernetes

**Descrição**:
- Plataforma de orchestration para gerenciamento de containers.
- Foco em automatizar a implantação, escalabilidade e gerenciamento de aplicações em containers.

**Características principais**:
- Load balancing e redistribuição automática de carga entre containers.
- Monitoramento da saúde dos containers e reinício automático em caso de falha.
- Escalabilidade automática baseada em utilização de CPU/memória.

##### Integração de Kubernetes com outros produtos de automação para cloud

**Kubernetes com OpenDaylight (SDN)**:
1. **Instalação do plugin CNI**: configurar no Kubernetes um plugin CNI compatível com o OpenDaylight, como OVS/OVN (Open Virtual Network). Esse plugin gerencia a conectividade de rede entre os pods e se comunica com o controlador OpenDaylight.
2. **Integração com OpenDaylight**: o OpenDaylight pode ser configurado para monitorar o cluster Kubernetes e receber informações sobre novos pods, serviços e namespaces. Ele provisiona automaticamente os switches virtuais (via OVS) e o roteamento necessários para suportar as comunicações dos pods.
3. **Políticas de rede SDN**: o OpenDaylight pode aplicar políticas de rede com base nos requisitos da aplicação, como isolar o tráfego entre pods de diferentes namespaces ou definir prioridades de tráfego.

**Kubernetes com HAProxy (balanceamento de carga)**:
- Configurar o HAProxy como **Ingress Controller** no Kubernetes (HAProxy Ingress Controller).
- Isso permite que o Kubernetes gerencie automaticamente o balanceamento de carga usando as regras definidas no Ingress. O HAProxy Ingress Controller é um serviço que atua como ponto de entrada para tráfego HTTP e HTTPS e distribui o tráfego para os serviços Kubernetes.
- Como funciona:
  - O Ingress Controller usa HAProxy para balancear o tráfego que entra no cluster Kubernetes.
  - Ele aplica as regras definidas nos recursos Ingress do Kubernetes para rotear o tráfego com base em URLs, hosts ou outras regras.

### Configuração

#### Ansible

> Especializado em configuração, ele pode fazer provisionamento mas não é pra isso
> Especializado em configuração/gerenciamento de servidores e rede

- Simples de usar: configuração e automação com **playbooks** yaml, que são de fácil leitura e edição; 
- Sem necessidade de Agente: executa tarefas remotamente via SSH, sem exigir instalação de software adicional nos servidores;
  - Não precisa ter agente separado para windows, linux, etc. Cria a interação abstraida no Ansible e ele converte para operações nativas;
- Modularidade: oferece uma vasta bilioteca de módulos para integração com diversos sistemas (nuvem, containers, bancos de dados)
- Idempotencia: garante que um playbook sempre deixará o sistema no estado desejado, mesmo que executado varias vezes.

##### Idempotência

Refere-se a propriedade de uma operação em que executar a mesma ação várias vezes produz o mesmo resultado que executa-la uma única vez. 
Isso significa que, independente de quantas vezes a operação seja repetida, o estado final do sistema não será alterado após a primeira execução bem sucedida.
Exemplos:
- Trancar a porta de um carro com controle remoto não altera o estado após apertar varias vezes o botão se ele já estiver travado. Independente da quantidade de vezes que apertar, ele não altera o estado até pressionar o botão de abrir.
  - Se o carro estiver destrancado, pressionar o botão de travamento fará com que suas portas sejam trancadas.
  - Se pressionar novamente o mesmo botão, as portas continuarão trancadas, sem nenhuma alteração no estado do veículo.

###### Idempotência em sistemas de computação

Em sistemas de computação, idempotência é uma característica desejada em várias operações, especialmente em sistemas distribuídos e automação, pois ajuda a evitar efeitos indesejados se uma operação for executada várias vezes devido a falhas ou reenvios.

###### Exemplos de idempotência

- **APIs REST**:
  1. O método HTTP **GET** é idempotente: solicitar o mesmo recurso várias vezes não altera o estado do recurso.
  2. O método HTTP **PUT** é idempotente: você pode enviar a mesma atualização várias vezes para modificar um recurso, e o resultado será sempre o mesmo.
- **Banco de dados**:
  - Executar uma query UPDATE que define um valor específico (`UPDATE usuarios SET nome='Maria' WHERE id=1`) é idempotente, pois o valor será o mesmo independentemente de quantas vezes a query seja executada.

###### Idempotência no Ansible

**Automação com Ansible**: quando você define um playbook no ansible, ele executa tarefas de maneira idempotente. Por exemplo, ao usar o Ansible para instalar um pacote:
- se o pacote ja tiver instalado, ele não tentará instalar novamente;
- se o pacote não estiver instalado, ele o instalará. Repetir a execução do mesmo playbook não terá efeito adicional após a primeira execução bem-sucedida, garantindo que o estado final seja o mesmo.

###### Conceito de "estado desejado"

O conceito de estado desejado no Ansible significa que você descreve o estado final que deseja para seu sistema, e o Ansible faz tudo o que for necessário para garantir que o sistema atinja esse estado. Em vez de dizer ao Ansible **como** executar uma tarefa passo a passo, você diz **o que** quer no final. O Ansible então verifica o estado atual e só faz as mudanças necessárias para alinhar o sistema com o estado desejado.

##### Exemplo de playbook

> Instalação de apache
>
> become: yes -> preciso virar root? sim
> instância o módulo apt para instalação de pacote. Ele usa o state para ver se o pacote apache ta instalado, se não, instala

O slide mostra um playbook de configuração de servidor com a pergunta **"Esta configuração contém um erro. Qual?"** (o código está só como imagem no slide).

##### Outros módulos muito utilizados

- **Yum**: gerencia pacotes em sistemas baseados em Red Hat e CentOS (ou qualquer distribuição que use o gerenciador de pacotes YUM).
- **Template**: copia arquivos que contêm variáveis Jinja2, substituindo as variáveis pelo valor real antes de enviar o arquivo para o host de destino.
- **User**: gerencia contas de usuários nos hosts, permitindo a criação, modificação e remoção de usuários.
- **Git**: permite clonar ou atualizar repositórios git nos hosts de destino
- **docker_container**: permite gerenciar containers Docker diretamente a partir de um playbook

##### Provisionamento de infraestrutura com Ansible

Ansible também pode ser utilizado em integração com provedores de nuvem como AWS, Azure e GCP para provisionar e configurar VMs automaticamente (o slide mostra um exemplo de provisionamento na AWS).

### Provisionamento

#### Terraform

> Provisionamento de nuvem

- Terraform é uma ferramente opensource de IaC (Infraestrutura como código) desenvovida pela HashiCorp (mesmo dono do Vagrant);
- Objetivo: automatizar o provisionamento e gerenciamento de infraestrutura usando um modelo declarativo;
- Multi-Cloud: funciona com provedores como AWS, Azure, GCP além de soluções locais (VMWare, OpenStack).
  - Não da pra pegar o mesmo arquivo e usar em todos por particularidades, mas as modificações não são complexas como recriar em outra cloud.

##### Infraestrutura como Código (IaC)

IaC é o processo de gerenciar e provisionar a infraestrutura por meio de código declarativo, em vez de interfaces manuais.

**Vantagens do IaC**:
- **Automação**: elimina processos manuais repetitivos.
- **Repetibilidade**: garante consistência em todas as execuções.
- **Versionamento**: facilita rastrear mudanças e reverter se necessário.

**Terraform se destaca no IaC por**:
- Suporte a multi-cloud.
- Controle de estado para acompanhar o ciclo de vida dos recursos.

##### Características

- **Configuração (`.tf`)**: descreve recursos e infraestrutura usando HCL (HashiCorp Configuration Language).
- **Provedores**: plugins que interagem com APIs de serviços como AWS, Azure, etc.
- **Estado (`terraform.tfstate`)**: mantém o estado atual dos recursos, garantindo que futuras execuções sincronizem o estado desejado com o real.
- **Módulos**: blocos de código reutilizáveis para padronizar configurações.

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

- **Estado declarativo**: você descreve o que quer (estado desejado), e o Terraform executa apenas as ações necessárias para alcançar esse estado.
- **Idempotência**: executar o mesmo código várias vezes não gera efeitos colaterais desnecessários. Se o recurso já está no estado desejado, nada é alterado.
- **Exemplo**: se uma instância EC2 já existe, o Terraform não a recriará. Se apenas o tipo da instância mudar, ele fará a atualização específica.

##### Exemplo prático: rede, instância EC2 e storage com Terraform

Este exemplo cria:
1. Uma VPC e uma sub-rede pública.
2. Uma instância EC2 conectada à sub-rede.
3. Um volume EBS e o anexa à instância EC2.

```hcl
# Provedor AWS
provider "aws" {
  region = "us-west-2"
}

# Criando a VPC
resource "aws_vpc" "main_vpc" {
  cidr_block = "10.0.0.0/16"
  tags = { Name = "MainVPC" }
}

# Criando uma Sub-rede
resource "aws_subnet" "public_subnet" {
  vpc_id     = aws_vpc.main_vpc.id
  cidr_block = "10.0.1.0/24"
  tags = { Name = "PublicSubnet" }
}

# Criando um Security Group para SSH e HTTP
resource "aws_security_group" "instance_sg" {
  vpc_id = aws_vpc.main_vpc.id
  ingress = [
    {
      from_port   = 22
      to_port     = 22
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    },
    {
      from_port   = 80
      to_port     = 80
      protocol    = "tcp"
      cidr_blocks = ["0.0.0.0/0"]
    }
  ]
  tags = { Name = "InstanceSecurityGroup" }
}

# Criando uma Instância EC2
resource "aws_instance" "example_instance" {
  ami                    = "ami-0c55b159cbfafe1f0"
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.public_subnet.id
  vpc_security_group_ids = [aws_security_group.instance_sg.id]
  tags = { Name = "ExampleInstance" }
}

# Criando um Volume EBS
resource "aws_ebs_volume" "example_volume" {
  availability_zone = "us-west-2a"
  size              = 10
  tags = { Name = "ExampleVolume" }
}

# Anexando o Volume à Instância
resource "aws_volume_attachment" "attach_volume" {
  device_name = "/dev/sdh"
  volume_id   = aws_ebs_volume.example_volume.id
  instance_id = aws_instance.example_instance.id
}
```

##### Vantagens e cuidados no Terraform

- **Vantagens**:
  - Automação completa: configuração e provisionamento automáticos.
  - Multi-Cloud: suporte para diferentes provedores em um único código.
  - Idempotência: evita alterações desnecessárias.
- **Cuidados**:
  - Gerenciamento de estado: o estado (`terraform.tfstate`) precisa ser bem controlado em equipes colaborativas.
  - Custo: recursos mal gerenciados podem gerar custos elevados.
  - Dependências: defina corretamente a ordem dos recursos.

##### Gerenciamento de estado no Terraform

- **Arquivo de estado (`terraform.tfstate`)**: mantém informações sobre os recursos provisionados. Essencial para sincronizar o estado da infraestrutura real com as configurações do Terraform.
- **Armazenamento remoto**: armazenar o estado remotamente (S3, Azure Blob, etc.) para ambientes colaborativos.
- **Bloqueio de estado**: evita que múltiplos usuários modifiquem o estado simultaneamente, prevenindo conflitos.

### Ansible vs Terraform

- **Foco**:
  - Ansible é mais voltado para automação de configuração e gerenciamento de servidores.
  - Terraform se concentra no provisionamento de infraestrutura como código (IaC).
- **Abordagem**:
  - Ansible usa arquivos YAML e opera de maneira imperativa (segundo o slide).
  - Terraform utiliza HCL e segue um modelo declarativo.
- **Ciclo de vida**:
  - Terraform tem foco em todo o ciclo de vida de recursos, enquanto Ansible se especializa em configuração e operações pós-provisionamento.

### Benefícios da automação em nuvem

- **Redução de erros manuais**: ao automatizar processos repetitivos, diminui a chance de falhas humanas.
- **Eficiência operacional**: automatiza o provisionamento e manutenção de ambientes complexos, economizando tempo.
- **Escalabilidade**: facilita a adaptação a novos requisitos de negócios, permitindo o provisionamento dinâmico de recursos.
- **Consistência**: garante que todos os ambientes sigam as mesmas práticas e configurações.

### Desafios na automação em nuvem

- **Gerenciamento de estado e conflitos**: manter o estado sincronizado entre múltiplas equipes pode ser desafiador.
- **Custo**: dependendo do nível de automação e uso de nuvem, os custos podem aumentar rapidamente.
- **Complexidade de orquestração**: em grandes infraestruturas, a orquestração pode se tornar complexa e exigir ferramentas adicionais para gerenciamento eficaz.

### Atividade

- Compare o Terraform em suas capacidades com o Vagrant, que temos usado em nossas atividades no laboratório.
