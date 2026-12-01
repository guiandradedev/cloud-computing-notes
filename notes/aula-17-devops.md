## O que é DevOps?

- Atualmente a definição de DevOps é complexa pois engloba inúmeras funções e conceitos.
- Basicamente, DevOps é a interseção de "Development" e "Operations".
  - Mas que parte de Operations não é DevOps? E que parte de Development não é DevOps?
- Independente de qualquer variação de processo, o principal objetivo do desenvolvimento de uma aplicação é sempre entregar a aplicação pronta a seus usuários, para que eles possam utilizá-la (App → Application Release → Usuários).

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

Ciclo contínuo (diagrama no slide):

```
Idéia → Implementação → Testes → Packaging → Deployment → Monitoramento → (volta para Idéia)
```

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

(O slide mostra os logos das ferramentas.)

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

(O slide mostra o diagrama do ciclo CI/CD.)

## Continuous Integration, Delivery e Deployment

### Continuous Integration (CI)

- Integração frequente de alterações no código.
- Build e testes automatizados.
- Identificação antecipada de problemas.

### Continuous Delivery

- Automatiza as etapas necessárias para preparar uma versão para liberação.
- Mantém o software em condições de ser publicado.
- A liberação em produção **pode depender de aprovação manual**.

### Continuous Deployment

- Automatiza também a implantação em produção.
- Alterações que passam pelas verificações estabelecidas podem ser publicadas automaticamente.
- **Não exige aprovação manual** individual para cada publicação.

## Azure DevOps

- Plataforma da Microsoft que disponibiliza ferramentas para apoiar práticas DevOps e gerenciar o ciclo de desenvolvimento de software.
- **Modalidades**:
  - **Azure DevOps Services**: plataforma SaaS (Software as a Service).
  - **Azure DevOps Server**: instalação em infraestrutura própria (on-premises).
- **Principais componentes**:
  - **Azure Boards**: gerenciamento de tarefas e projetos.
  - **Azure Repos**: controle de versão com Git.
  - **Azure Pipelines**: automação de build, testes e deployment (CI/CD).
  - **Azure Test Plans**: gerenciamento e execução de testes.
  - **Azure Artifacts**: gerenciamento de pacotes e dependências.

### Azure Pipelines

(Slides com capturas de tela do Azure Pipelines.)

#### Azure-pipelines.yaml e Deployment Script

(Slides com capturas de tela do `azure-pipelines.yaml`, do script de deployment e da resolução de problemas.)

## Estratégia de Testes em Pipelines

1. Testes unitários: validam componentes isolados
2. Testes de integração: verificam a comunicação entre componentes
3. Testes End-to-end (E2E): simulam fluxos completos de utilização da aplicação.
    - Estratégia sugerida por branch:
      - Feature / Pull-Request: testes unitários e testes de integração relevantes;
      - Develop / Main: testes mais abrangentes, incluindo integração e E2E;
      - Deployment de Produção: verificações adicionais de segurança e qualidade.

A escolha dos testes depende do tempo de execução e dos requisitos do projeto

### Unit tests e Integration tests

Os unit tests (testes unitários) e integration tests (testes de integração) visam garantir qualidade e estabilidade contínua do software antes do deploy.

**Benefícios**:
- Detectar erros cedo no ciclo de desenvolvimento.
- Automatizar testes para garantir reprodutibilidade.
- Minimizar riscos de bugs em produção, aumentando a confiança no software.

### Criação de Unit Tests

Exemplo de um teste unitário para ser usado com pytest:

```python
from src.main import soma

def test_soma():
    assert soma(2, 3) == 5
```

Execução:

```bash
pytest tests/unit
```

Execução automática no GitHub Actions:

```yaml
- name: Executar testes unitários
  run: pytest tests/unit
```

### Implementação de Testes de Integração

Exemplo (`tests/integration/test_api.py`):

```python
import requests

def test_api_response():
    response = requests.get(
        "http://localhost:5000/api",
        timeout=5
    )
    assert response.status_code == 200
```

Execução no pipeline:

```yaml
- name: Executar testes de integração
  run: pytest tests/integration
```

## GitHub Actions - Como Funciona

Tipos de Runners:
- GitHub-Hosted: ambientes fornecidos pelo GitHub, normalmente máquinas virtuais temporárias.
- Self-Hosted: ambientes gerenciados pela própria organização, como servidores físicos ou máquinas virtuais.

Características:
- Cada job é executado em um runner.
- GitHub-hosted runners normalmente utilizam ambientes limpos para cada job.
- Self-hosted runners podem preservar arquivos e configurações entre execuções.

Jobs também podem executar seus comandos dentro de containers.
Os workflows são definidos em arquivos YAML em `.github/workflows`.

### Exemplo `tests.yml` workflow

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
            - name: Instalar dependências
              run: |
                python -m pip install --upgrade pip
                pip install -r requirements.txt

            # Etapa 4: rodar testes com pytest
            - name: Executar testes com pytest
              run: |
                pytest tests/unit

    # Etapa 5: faz deploy caso os testes tenham sucesso
    deploy:
        needs: test
        runs-on: ubuntu-latest
        steps:
            - name: Executar deployment
              run: echo "Deploy autorizado"
```

### E no caso da minha aplicação ser complexa?

E se minha aplicação precisa de outros componentes para ser testada, que não fazem parte do repositório?

Sim, você pode usar containers que não fazem parte da sua aplicação no seu workflow.

#### Build de containers usando Docker no pipeline

O comando `docker build` é executado dentro da VM. Exemplos:

```yaml
- name: Build da imagem Docker
  run: docker build -t minha-imagem .

- name: Executar container
  run: docker run --rm minha-imagem
```

#### PostgreSQL como serviço para testes

Permite rodar containers paralelos durante o workflow para auxiliar nos integration tests.
Exemplo:

```yaml
jobs:
  integration-tests:
    runs-on: ubuntu-latest
    services:
      db:
        image: postgres:17
        env:
          POSTGRES_USER: user
          POSTGRES_PASSWORD: password
          POSTGRES_DB: mydb
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U user -d mydb"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    steps:
      - name: Checkout
        uses: actions/checkout@v4
      - name: Instalar dependencias
        run: pip install -r requirements.txt
      - name: Executar testes
        run: pytest tests/integration
```

#### Usando Docker Compose para testes de integração

Configurar múltiplos serviços (API, banco de dados, etc) e testar a aplicação como um todo e E2E tests.

`docker-compose.yml`:

```yaml
version: '3.9'
services:
  app:
    build: .
  db:
    image: postgres:latest
  # ...
```

Workflow:

```yaml
name: Teste de Integração com Docker Compose
on: [push, pull_request]
jobs:
  integration-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout código
        uses: actions/checkout@v3
      - name: Instalar Docker Compose
        run: sudo apt-get update && sudo apt-get install docker-compose -y
      - name: Subir serviços com Docker Compose
        run: docker-compose up -d
      - name: Executar testes de integração
        run: docker-compose exec app pytest tests/integration
      - name: Derrubar serviços
        run: docker-compose down
```

#### Vantagens de usar containers no pipeline

- **Isolamento**: cada execução ocorre em um ambiente separado;
- **Reprodutibilidade**: garantia de que o ambiente seja o mesmo em cada execução;
- **Flexibilidade**: testes podem ser feitos em diferentes versões de serviços;
- **Monitoramento e feedback no próprio pipeline**
  - **Feedback rápido**: notificações automáticas em caso de falha;
  - **Monitoramento de execução**: histórico de builds e testes;
  - **Ajustes contínuos**: melhorias no pipeline conforme o projeto evolui.
