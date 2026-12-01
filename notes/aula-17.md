## Passos do Application Release

> DevSecOps

> Requisitos funcionais
> Requisitos não funcionais

> Quebrar a aplicação em componentes/módulos para fazer entregas
> HLD (High Level Design), Use Cases, Artifacts (WBS -> quebra)s

- Desenvolvimento de uma idéia
- Definição de requerimentos
- Desenvolvimento do código
- Testes
- Packaging
- Entrega (deployment)
- Operação e Monitoramento

Após release inicial: 
- Novas funcionalidades
- Correção de bugs

## Continuos Delivery

[...] Adicionar imagens

## Desafios do CI/CD rápido de alta qualidade

- Falha de comunicação e e colaboração entre times de desenvolvimento e operações
  - Falta de informação
  - Falta de documentação
  - Bugs detectados pelo time de Operações
- Conflito de interesses
  - Desenvolvedores buscam implementar e liberar releases rapidamente - alguns casos podem alterar
  - OperaçÕes não querer fazer deploy de código que possa causar problemas por bugs ou testes insuficientes e consequentemente atrasar o deploy de novos releases.
- Segurança
  - O novo código está livre de bugs que possam comprometer a segurança do ambiente? Os dados estão sendo preservados? Há vazamento?
  - O ambiente está estavel?
    - Confidencialidade
    - Integridade
    - Disponibilidade
- Testes
  - Testes de funcionalidade
  - Testes "end to end"
  - Testes em ambientes diferentes
  - Testes de performance
  - Automação dos testes?
- Atividades Manuais
  - Deployment manual
  - Reconfiguração
  - Criando rotinas de packaging (build)
  - Configuração de permissões de acesso
  - Documentação das atividades

## DevOps visa responder aos desafios de forma consistente com automação e processos

- Conceitos
- Ferramentas
- Boas Práticas

> Replicação e repetitibilidade: desenvolver soluções replicáveis com alta qualidade

## Ferramentas

[...] adicionar imagem

- Linux
- Git
- Jenkins
- Aws
- Docker
- Kubernetes
- Python
- Ansible
- Terraform
- Prometheus

## Boas Práticas

- Boas práticas de desenvolvimento, específicas à cada linguagem ou tipo de aplicação.
- Boas práticas internas da empresa.
- Boas práticas para o mercado foco do desenvolvimento.
- Boas práticas de segurança de aplicação.

## Continuous Integration / Continuous Deployment

[...] adicionar imagem

## Continuous Integration, Delivery e Deployment

[...]

## Azure DevOps

[...]

### Azure Pipelines

[...]

#### Azure-pipelines.yaml e Deployment Script

[...]

## Estratégia de Testes em Pipelines

1. Testes unitários: validam componentes isolados
2. Testes de integração: verificam a comunicação entre componentes
3. Testes End-to-end (E2E): simulam fluxos completos de utilização da aplicação.
    - Estratégia sugerida por branch:
      - Feature / Pull-Request: testes unitários e testes de integração relevantes;
      - Develop / Main: testes mais abrangentes, incluindo integração e E2E;
      - Deployment de Produção: verificações adicionais de segurança e qualidade.

A escolha dos testes depende do tempo de execução e dos requisitos do projeto

### Criação de Unit Tests

[...]

### Implementação de Testes de Integração

[...]

## GitHub Actions - Como Funciona

Tipos de Runners:
- GitHub-Hosted: ambientes fornecidos pelo GitHub, normalmente máquinas virtuais temporárias.
- Self-Hosted: ambientes gerenciados pela própria organização, como servidores físicos ou máquinas virtuais.

Características:
- Cada job é executado em um runner.
- GitHub-hosted runners normalmente utilizam ambientes limops para cada job.
- Self-hosted runners podem preservar arquivos e configurações entre execuções.

Jobs também podem executar seus comandos dentro de containers.
Os workflows são definidos em arquivos YAML em `.github/workflows`.

### Exemplo `tests.yml` workflow

[...] terminar codigo

```yaml
name: Testes unitários com pytest

# Quando o workflow será executado
on:
    push:
        branches:
            - main
    pull_request:

# Define o job
jobs:
    test:
        name: Executar testes com pytest
        runs-on: ubuntu-latest
        steps:
            # Etapa 1: clonar o repo
            - name: Checkout do código
              uses: actions/checkout@v3
            
            # Etapa 2: instalar versao do python
            - name: Configurar python
              uses: actions/setup-python@v4
              with:
                python-version: '3.11'

            # Etapa 3: instalar dependências
```

### E no caso da minha aplicação ser complexa?

E se minha aplicação precisa de outros componentes para ser testada, que não fazem parte do repositório?

#### PostgreSQL como. serviço para testes

Permite rodar containers paralelos durante o workflow para auxiliar nos integration tests.
Exemplo:

[...]

```yaml
```

#### Usando Docker Compose para testes de integração

Configurar múltiplos serviços (API, banco de dados, etc) e testar 
[...]

#### Vantagens de usar containers no pipeline

- **Isolamento**: cada execução ocorre em um ambiente separado;
- **Reprodutibilidade**: garantia de que o ambiente seja o mesmo em cada execução;
- **Flexibilidade**: testes podem ser feitos em diferentes versões de serviços;
- **Monitoramento e feedback no próprio pipeline**
  - **Feedback rápido**: notificações automáticas em caso de falha;
  - **Monitoramento de execução**: histórico de builds e testes;
  - **Ajustes contínuos**: melhorias no pipeline conforme o projeto evolui.