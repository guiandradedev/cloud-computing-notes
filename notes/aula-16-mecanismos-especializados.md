## Mecanismos Especializados

### Introdução aos mecanismos especializados em Cloud Computing

- Automação e otimização de recursos na nuvem.
- Abordam escalabilidade, balanceamento de carga e monitoramento de desempenho.
- Focados em garantir alta disponibilidade, desempenho e resposta rápida às demandas de tráfego.
- Integração de serviços como parte essencial de arquiteturas de nuvem.

### Automated Scaling Listener

#### Terminologia de escalabilidade

- **Scale Out (horizontal)**: adiciona novas instâncias ou servidores para aumentar a capacidade de processamento.
- **Scale In (horizontal)**: remove instâncias ou servidores para reduzir a capacidade alocada.
- **Scale Up (vertical)**: aumenta os recursos de uma instância existente, como CPU e memória.
- **Scale Down (vertical)**: reduz os recursos de uma instância existente, liberando CPU e memória.

#### Definição

- Agente de serviço que monitora a comunicação entre consumidores e serviços na nuvem.
- Responsável por ajustar automaticamente a escala de recursos de TI com base na demanda e configurações previamente definidas.
- Colocado próximo ao firewall, controlando o volume de requisições e o processamento necessário.

#### Tipos de escalabilidade/elasticidade automática

- **Elasticidade reativa**: ajusta recursos após uma métrica ultrapassar um limite definido.
- **Elasticidade preditiva**: antecipa a demanda com base em histórico e padrões de utilização.
- **Escalabilidade programada**: altera a capacidade em horários ou períodos conhecidos.

As estratégias podem ser combinadas para adaptar a capacidade às necessidades do serviço.

#### Funcionalidades

- **Escalabilidade automática**: aumenta ou reduz recursos automaticamente com base em parâmetros definidos.
- **Notificação ao consumidor**: quando a carga de trabalho excede limites predefinidos ou cai abaixo de recursos alocados.
- **Monitoramento constante**: verifica o status de trabalho para garantir que a demanda seja atendida.
- **Decisões dinâmicas**: baseadas no volume de tráfego e carga de processamento.

#### Controle de escalabilidade

- **Limites mínimo e máximo**: estabelecem a faixa permitida de instâncias de serviço.
- **Cooldown**: intervalo de estabilização que evita ações repetitivas após uma alteração.
- **Histerese**: usa limites diferentes para aumentar e reduzir capacidade.
- O objetivo é evitar oscilações de escala e provisionamento desnecessário.

#### Exemplo de uso

Três consumidores de serviço na nuvem tentam acessar simultaneamente um serviço na nuvem (1). O automated scaling listener escala e inicia a criação de três instâncias redundantes do serviço (2). Um quarto consumidor tenta usar o serviço (3). Programado para permitir apenas três instâncias, o automated scaling listener rejeita a quarta tentativa e notifica o consumidor de que o limite de carga de trabalho foi excedido (4). O administrador de recursos da nuvem do consumidor acessa o ambiente de administração remota para ajustar a configuração de provisionamento e aumentar o limite de instâncias redundantes (5).

*Fonte: "Cloud Computing Concepts, Technology & Architecture"*

#### Métricas para escalabilidade

- **CPU e memória**: indicam a utilização dos recursos computacionais disponíveis.
- **Requisições por segundo**: avaliam a intensidade da demanda por um serviço.
- **Tempo de resposta**: identifica degradação de desempenho percebida pelos clientes.
- **Filas e conexões ativas**: ajudam a dimensionar serviços assíncronos e transacionais.

#### Exemplo de Automação de Escala

Caso Prático de Escalabilidade:
- **Escalonamento vertical**: aumenta ou diminui os recursos de um servidor virtual sem interromper o serviço.
- **Escalonamento horizontal**: aumenta o número de instâncias de um serviço em resposta ao aumento de demanda.
- **Exemplo**: um servidor tem sua capacidade aumentada automaticamente quando o uso de CPU excede 80% por 60 segundos consecutivos.

#### Integração com Load Balancer

- A criação de uma nova instância não significa que ela esteja pronta para receber tráfego.
- Health checks identificam as instâncias saudáveis antes de incluí-las no balanceamento.
- Em scale-in, as instâncias devem parar de receber novas conexões antes de sua remoção.
- O balanceador e o mecanismo de escalabilidade precisam operar de forma coordenada.

### Load Balancer

**Definição**: distribui tráfego entre múltiplos servidores para otimizar recursos, aumentando o desempenho e capacidade através de escalabilidade horizontal.
- **Objetivo**: melhorar disponibilidade, desempenho e escalabilidade.
- Evita sobrecarga em servidores individuais.
- **Alta disponibilidade**: redireciona tráfego em caso de falha de servidor.
- **Escalabilidade horizontal**: facilita a adição de novos servidores.
- **Melhoria de desempenho**: reduz o tempo de resposta.
- Agente de runtime que distribui cargas de trabalho entre dois ou mais recursos de TI.
- Implementado como software, hardware dedicado ou como um serviço na nuvem.

#### Formas de Implementação

1. **Gateway da rede**: atuação centralizada como ponto único de entrada.
   - Controle total do tráfego, aplicando políticas avançadas (SSL termination, autenticação).
   - Exemplos: HAProxy, NGINX, AWS ELB, Linux LVS (Heartbeat).
2. **Layer 2 Load Balancing**: manipulação de MAC addresses.
   - Transparência no tráfego, sem reescrita de IP.
   - Menor latência devido à eliminação de NAT e roteamento.
3. **Camada de aplicação (L7)**: regras baseadas em informações de aplicação (HTTP, HTTPS).
   - Reescrita de cabeçalhos, SSL termination, roteamento de URLs.
   - Usado para microserviços e aplicações web complexas.
   - Exemplos: HAProxy, Envoy.
4. **Balanceamento por DNS**: distribuição de tráfego com base na resolução de nome.
   - Simples, mas menos eficiente em tempo real.
   - Usado para balanceamento geográfico (GeoDNS).

#### Balanceamento L4 versus L7

- **Camada 4 (L4)**: toma decisões com base em endereços IP, protocolos e portas TCP/UDP.
- **Camada 7 (L7)**: interpreta informações da aplicação, como URL, host e cabeçalhos HTTP.
- **L4**: normalmente apresenta menor custo de processamento e menor inspeção do conteúdo.
- **L7**: oferece regras mais detalhadas, mas exige processamento adicional.

#### Balanceamento de carga por software

- **Flexibilidade**: implementação sem hardware dedicado, geralmente mais barata.
- **Exemplos**: HAProxy, NGINX, Kubernetes Ingress Controllers, Envoy.
- **Escalabilidade**: facilmente escalável horizontalmente.
- **Ideal para ambientes de nuvem**: permite orquestração com containers e microserviços.
- **Alto controle**: configurações personalizadas para diferentes tipos de tráfego (HTTP, TCP).

#### Balanceamento de carga inteligente baseado em carga

- **Monitoramento interno**: o balanceador utiliza métricas como conexões ativas, tempo de resposta e falhas para distribuir requisições.
- **Monitoramento externo**: agentes ou ferramentas como Zabbix fornecem métricas de CPU, memória e utilização dos servidores.
- **Pesos dinâmicos**: a capacidade observada pode ser utilizada para ajustar automaticamente a proporção de tráfego enviada a cada servidor.
- **Implementação**: HAProxy (agent-check e Runtime API) e NGINX (algoritmos adaptativos e integração com controladores externos).

##### Exemplo de L2 LB

> Intermedia o trafego externo, troca o mac destino para os dispositivos corretos, mas a resposta vai direto pro router

> Direct Routing: saída é roteada diretamente sem passar por ele

##### Persistência de Sessões

- Session Affinity: mantém requisições de um cliente direcionadas à mesma instância
- Pode ser implementada com cookie, **endereço IP de origem** ou **identificadores de sessão**.
- É útil para aplicações que armazenam estado localmente em uma instância.
- Pode gerar distribuição desigual e dificultar a substituição de instâncias.

> A maioria das requisicoes passam por HTTPS (encriptados). Para resolver isso, ele deve ser o endpoint da sessão SSL para abrir o tráfego da sessão encriptada. Nesse caso ele não pode ser somente um roteador.

##### Exemplo de Load Balancer L7

> Redirecionamento nas sessões com base no endpoint acessado.
> Roteamento externo em HTTPS, interno em HTTP para facilitar a comunicação

##### Reverse Proxy versus Load Balancer

- **Reverse proxy**: recebe requisições em nome dos servidores de aplicação.
- **Load balancer**: distribui requisições entre múltiplas instâncias de um serviço.
- Um mesmo produto pode realizar as duas funções, como NGINX ou HAProxy.
- Caching, terminação TLS e controle de acesso são funções adicionais possíveis.

##### Exemplo de DNS LB
> Fazer LB via DNS é a pior opcao pois caso um servidor caia, vai demorar muito pra atualizar e vai perder as requisições. Uma vez que a maioria dos servidoers estao proximos, vira praticamente um roteamento estatico
> Mas por geolocalização é bom: quando o acesso é da ásia vai pra um IP, se vai do EUA vai pra outro. Isso é bom pq vai pro servidor mais próximo, sendo uma resposta dinâmica e não sempre a mesma

##### Tratamento de TLS no Load Balancer

- **TLS termination**: o balanceador encerra a conexão criptografada do cliente.
- **TLS passthrough**: o tráfego criptografado é encaminhado ao servidor de destino.
- **Re-encryption**: o balanceador estabelece uma nova sessão TLS até o backend.
- A escolha afeta inspeção de tráfego, gestão de certificados e desempenho.

##### Algoritmos de LB

1. **Round-Robin**: distribui conexões de forma sequencial entre os servidores.
   - Simples, ideal para servidores com capacidade semelhante.
2. **Weighted Round-Robin**: atribui mais tráfego a servidores com maior capacidade.
   - Balanceamento proporcional à capacidade dos servidores.
3. **Least Connections**: direciona novas conexões para o servidor com menos conexões ativas.
   - Eficaz para cargas variáveis e tempos de processamento diferentes.
4. **Least Response Time**: envia tráfego para o servidor com o menor tempo de resposta recente.
   - Focado em melhorar a latência.
5. **IP Hash**: o roteamento é baseado no hash do endereço IP do cliente.
   - Mantém a consistência de sessão (útil para persistência de conexão).

> RR: um de cada vez, em sequência
> WRR: Se um servidor tem mais capacidade, atribui mais peso a ele
> LC: vai pro servidor com menos conexões abertas
> LRT: vai pro servidor que respondeu mais rápido recentemente
> IPH: o mesmo IP de cliente sempre cai no mesmo servidor

##### Tecnologias e produtos de balanceamento de carga

1. **Hardware load balancers**:
   - F5 Networks, Cisco, Citrix ADC (NetScaler): usados em grandes datacenters para balanceamento físico.
   - Alta performance e controle granular do tráfego.
2. **Soluções de software**:
   - HAProxy, NGINX, Traefik, Envoy: populares em ambientes de cloud e microserviços.
   - Linux Virtual Server: solução opensource de alta performance (keepalived).
   - Flexíveis e fáceis de escalar.
3. **Cloud load balancers**:
   - AWS Elastic Load Balancer (ELB), Google Cloud Load Balancer, Azure Load Balancer.
   - Serviços gerenciados para balanceamento L4/L7, integrados aos ecossistemas de nuvem.

##### Exemplo de integração: Auto Scaling e Load Balancer

- O aumento de requisições eleva a utilização dos servidores existentes.
- O mecanismo de auto scaling provisiona novas instâncias de aplicação.
- Health checks validam as instâncias antes de adicioná-las ao pool do balanceador.
- Com a redução da demanda, ocorre drenagem de conexões e remoção controlada.

### SLA Monitor

#### Definição e objetivo

- Mecanismo de monitoramento que verifica o cumprimento dos Acordos de Nível de Serviço (SLA).
- Coleta dados sobre o desempenho dos serviços e verifica se estão dentro dos parâmetros de qualidade contratados.
- **SLA Management System**: integra e analisa os dados de desempenho para gerar relatórios e métricas.

#### Monitoramento sintético versus real

- **Monitoramento sintético**: executa testes periódicos simulando acessos de usuários.
- **Real User Monitoring (RUM)**: coleta medições de sessões reais da aplicação.
- Testes sintéticos detectam falhas mesmo quando não existem usuários ativos.
- O monitoramento real permite identificar problemas de desempenho por região e dispositivo.

#### Funcionalidades

- **Monitoramento de disponibilidade**: verifica se o serviço está disponível conforme os níveis de SLA.
- **Reparos automáticos**: pode ativar processos de failover se os serviços caírem abaixo dos parâmetros do SLA.
- **Geração de relatórios**: dados sobre tempo "up" e "down" são processados e armazenados.
- **Detecção de falhas**: notifica automaticamente a equipe de administração se os parâmetros caírem abaixo do esperado.

#### Exemplo de monitoramento de SLA

- **Requisitos de SLA**: 99,95% de disponibilidade de servidores virtuais.
- **Monitoramento**: implementação de dois monitores (Polling Agent e Monitoring Agent) para detectar falhas e falhas de responsividade.
- **Eventos detectados**: timeout de servidor físico, inacessibilidade de servidores e restauração de conectividade.

#### Importância dos SLA Monitors

- **Garantia de qualidade de serviço**: cumprimento dos contratos de SLA.
- **Ação proativa**: resolução de problemas antes que afetem os usuários.
- **Confiabilidade**: ferramentas críticas para garantir alta disponibilidade e resposta rápida a falhas.

#### Liveness, Readiness e Startup Probes

- **Liveness**: verifica se a aplicação continua operando e se precisa ser reiniciada.
- **Readiness**: determina se a instância está pronta para receber novas requisições.
- **Startup**: concede tempo de inicialização antes da aplicação das demais verificações.
- No Kubernetes, essas verificações permitem respostas diferentes a falhas de aplicação.

### Health Checkers

> LB para um serviço que deu crash, cada usuario que cai nele deu problema.
> Para resolver isso implementa health checkers para garantir que os servidores que estão no cluster estão funcionando.

#### Métodos de Verificação de Integridade

- **TCP**: testa se uma conexão pode ser estabelecidada na porta configurada.
- **HTTP/HTTPS**: verifica códigos de retorno e, opcionalmente, o conteúdo da resposta.
- **Verificações profundas**: testam dependências como banco de dados ou filas.

A escolha depende do serviço e do custo de cada verificação

#### Definição e importância

- **Definição**: sistemas específicos para testar a disponibilidade e integridade de um componente de um cluster horizontal para determinar quais recursos fazem parte do balanceamento de carga.
- **Importância**: são necessários em sistemas de balanceamento de carga cujo algoritmo leva em conta dados de performance, utilização ou capacidade do ambiente.

#### Configuração de health checks

- **Intervalo**: define a frequência das verificações de integridade.
- **Timeout**: limita quanto tempo o monitor aguarda a resposta da instância.
- **Limiares de sucesso e falha**: reduzem alterações indevidas de estado.
- Parâmetros agressivos detectam falhas rapidamente, mas podem gerar falsos positivos.

#### Tipos de health checkers

- **Verificação de listener**: verifica se o serviço (porta) no nó de serviço está ativo.
- **Verificação de integridade estática**: verifica se o serviço está ativo e se o conteúdo retornado (um acesso estático) é o conteúdo esperado.
- **Verificação de integridade dinâmica**: verifica se o serviço está ativo e se o conteúdo retornado (dinâmico) é o conteúdo esperado.
- **Verificação de carga/performance**: ao invés de retornar um conteúdo cuja finalidade é testar a integridade do serviço, o retorno é de dados de performance/utilização do ambiente, e será utilizado como parâmetro para balanceamento.

#### Falhas na detecção de integridade

- Um processo pode responder na porta TCP e, ainda assim, estar incapaz de atender usuários.
- Falhas transitórias de rede podem fazer uma instância saudável parecer indisponível.
- Health checks superficiais não identificam todas as dependências da aplicação.
- Verificações em excesso podem aumentar a carga do próprio serviço monitorado.

#### Health Checker: Listener TCP

Keepalived verifica se o Web Server aceita conexões na porta TCP 80 (VIP `192.168.1.100`, servidor real `192.168.1.20:80`).

```
# /etc/keepalived/keepalived.conf
virtual_server 192.168.1.100 80 {
    delay_loop 5
    lvs_sched rr
    lvs_method NAT
    protocol TCP
    real_server 192.168.1.20 80 {
        weight 1
        TCP_CHECK {
            connect_port 80
            connect_timeout 3
        }
    }
}
```

- Teste a cada 5 s.
- Verifica conexão TCP, não o conteúdo HTTP.
- Em falha, o LVS pode retirar o servidor do pool.

#### Health Checker: Integridade estática

O script faz HTTP GET em `/teste.html` e compara o conteúdo recebido.

Arquivo no servidor (`/teste.html`):

```html
<html><body>SERVIDOR_OK</body></html>
```

Script `/usr/local/bin/check_static.sh`:

```bash
#!/bin/bash
URL=http://192.168.1.20/teste.html
curl -fsS --max-time 3 "$URL" | \
  grep -Fq 'SERVIDOR_OK'
```

Bloco no `real_server` do Keepalived:

```
MISC_CHECK {
    misc_path "/usr/local/bin/check_static.sh"
    misc_timeout 5
}
```

- Exit 0: texto esperado encontrado.
- Exit ≠ 0: acesso falhou ou conteúdo incorreto.
- Usa o mesmo `virtual_server` do exemplo anterior. O script deve ser executável; a verificação `MISC_CHECK` substitui `TCP_CHECK`.

#### Integridade dinâmica: API

A API `/health` verifica se a aplicação consegue consultar seu banco de dados (Python + Flask + SQLite):

```python
from flask import Flask
import sqlite3

app = Flask(__name__)

@app.get('/health')
def health():
    try:
        db = sqlite3.connect(
            'file:/var/lib/app/loja.db?mode=rw', uri=True)
        db.execute('SELECT 1')
        db.close()
        return 'DB_OK', 200
    except Exception:
        return 'DB_ERROR', 503
```

- Resposta HTTP 200 + `DB_OK`: sucesso.
- Resposta HTTP 503: falha na consulta.
- Testa a aplicação e a dependência SQL.

#### Integridade dinâmica: Keepalived

Keepalived consulta a API e valida seu resultado por meio de script Shell (`/usr/local/bin/check_dynamic.sh`):

```bash
#!/bin/bash
RESPOSTA=$(curl -fsS --max-time 3 \
  http://192.168.1.20/health) || exit 1
[ "$RESPOSTA" = "DB_OK" ]
```

Substituir `TCP_CHECK` por:

```
MISC_CHECK {
    misc_path "/usr/local/bin/check_dynamic.sh"
    misc_timeout 5
}
```

- A chamada HTTP aciona uma consulta SQL.
- Exit 0: aplicação e consulta OK.
- Exit ≠ 0: servidor é considerado indisponível pelo check.
- Periodicidade: `delay_loop 5`.
- Em laboratório: `chmod +x /usr/local/bin/check_*.sh; keepalived -t; systemctl restart keepalived`.

### Pay-Per-Use Monitor

#### Definição e objetivo

- Mede o uso de recursos (CPU, rede, armazenamento) e gera registros para faturamento dinâmico com base no consumo real.
- Comum em modelos de pagamento sob demanda, como nuvens públicas (AWS, Azure).
- **Exemplos de métricas**: uso de CPU por hora; armazenamento consumido em GB por mês; tráfego de rede por GB transferido.

#### Metering versus Billing

- **Metering**: mede e registra o consumo de recursos por usuário ou serviço.
- **Billing**: aplica preços, contratos e regras comerciais aos dados de consumo.
- Métricas usuais: tempo de CPU, armazenamento, volume de dados e número de requisições.
- O faturamento depende de registros consistentes, auditáveis e associados ao consumidor.

#### Implementação técnica

- **Linguagens**: Python ou Go são comuns para monitoramento e manipulação de APIs de cloud. SQL/NoSQL para armazenar logs e dados de uso.
- **Sequência de execução**:
  1. **Início da sessão**: um serviço na nuvem é iniciado (ex.: uma instância EC2 ou VM).
  2. **Interceptação de eventos**: o monitor captura eventos de start e stop.
  3. **Registro de métricas**: a cada intervalo (ex.: 1 minuto), são registradas métricas como CPU e I/O.
  4. **Armazenamento dos dados**: os dados são salvos em um banco de dados (ex.: Amazon RDS).
  5. **Cálculo do faturamento**: scripts periodicamente somam o uso e geram um relatório final.

#### Exemplos de contabilização de recursos

- **Computação**: cobrança por tempo de execução e capacidade de instância utilizada.
- **Armazenamento**: cobrança por capacidade provisionada ou consumida ao longo do tempo.
- **Rede**: contabilização por volume de dados transferidos, conforme a política adotada.
- **Serviços gerenciados**: cobrança por operações, mensagens ou requisições processadas.

### Audit Monitor

#### Definição e importância

- Registra eventos e acessos ao sistema para fins de auditoria e segurança.
- Verifica logs de login, alteração de recursos e ações administrativas.
- **Importância**: essencial para compliance (ex.: ISO 27001); permite a rastreabilidade em casos de incidentes de segurança; detecta ações suspeitas e falhas de login.

#### Logs operacionais versus logs de auditoria

- **Logs operacionais**: registram erros, desempenho e comportamento dos componentes.
- **Logs de auditoria**: registram ações, acessos e alterações relevantes para rastreabilidade.
- Um evento de auditoria costuma identificar **quem** executou a ação, **quando** e sobre **qual recurso**.
- Os dois tipos podem coexistir, mas atendem a objetivos e requisitos diferentes.

#### Implementação técnica

- **Ferramentas**: Python e Bash para coleta e agregação de logs; Elastic Stack (ELK) para análise e visualização; banco de dados (SQL ou NoSQL) para persistir eventos.
- **Sequência de execução**:
  1. **Interceptação de eventos**: o monitor intercepta tentativas de login e mudanças de configuração.
  2. **Registro no banco de dados**: cada evento é salvo com timestamp, ID do usuário e resultado.
  3. **Análise em tempo real**: ferramentas como Logstash processam os logs em tempo real.
  4. **Alertas automatizados**: se uma condição específica for detectada (ex.: 3 falhas de login consecutivas), um alerta é enviado.
  5. **Relatórios de auditoria**: relatórios automáticos são gerados para análise e conformidade.

#### Integridade e retenção dos logs

- **Controle de acesso**: restringe quem pode consultar, modificar ou excluir registros.
- **Integridade**: mecanismos como hashes e assinaturas ajudam a evidenciar alterações.
- **Retenção**: define por quanto tempo os registros devem permanecer armazenados.
- Centralização e sincronização de horário facilitam correlação e investigação de eventos.

### Failover System

#### Definição e objetivo

- Garante alta disponibilidade ao transferir automaticamente a carga para uma instância redundante em caso de falha.
- Usado em sistemas críticos (bancos de dados, serviços web).
- **Tipos**:
  - **Active-Active**: todos os sistemas estão ativos e compartilham a carga.
  - **Active-Passive**: uma instância principal opera, enquanto uma secundária fica em espera e assume quando necessário.

#### Failover versus Failback

- **Failover**: transferência da operação para um recurso redundante após uma falha.
- **Failback**: retorno da operação ao recurso original após sua recuperação.
- **Automatic failover**: executado automaticamente após a identificação de uma condição de falha.
- **Manual failback**: retorno controlado pelo administrador para reduzir riscos operacionais.

#### RTO e RPO

- **RTO (Recovery Time Objective)**: tempo máximo estabelecido para restaurar um serviço após uma interrupção.
- **RPO (Recovery Point Objective)**: quantidade máxima tolerável de perda de dados, expressa em tempo.
- RTO: relacionado à velocidade de recuperação e retomada do serviço.
- RPO: relacionado à frequência de replicação, sincronização ou realização de backups.

#### Implementação técnica

- **Ferramentas**: Python, Go ou Bash para automação e scripts de failover; HAProxy ou NGINX para balanceamento de carga; Zabbix ou Prometheus para monitoramento de falhas.
- **Sequência de execução**:
  - **Monitoramento contínuo**: ferramentas como Prometheus monitoram as instâncias ativas.
  - **Detecção de falha**: se uma instância principal falhar, o sistema envia um alerta.
  - **Acionamento do failover**: um script automatizado ativa a instância secundária.
  - **Reconfiguração dos recursos**: o balanceador de carga (ex.: HAProxy) direciona o tráfego para a nova instância.
  - **Restauração**: após a recuperação, o sistema pode reverter para a instância original.

#### Exemplo prático: failover com NGINX e Bash

```bash
#!/bin/bash
# failover.sh
ping -c 1 primary-server > /dev/null
if [ $? -ne 0 ]; then
    echo "Primary server down! Switching to backup..."
    sed -i 's/primary-server/backup-server/' /etc/nginx/nginx.conf
    systemctl reload nginx
fi
```

**Limitação**: o exemplo é simplificado e não contempla verificações de aplicação, quorum ou prevenção de split-brain.

#### Dificuldades na detecção de falhas em clusters

- **Split-brain**: situação em que duas instâncias assumem simultaneamente o papel de primária.
- **Quorum**: mecanismo de votação utilizado para determinar quais nós podem continuar operando.
- **Fencing**: isolamento de uma instância para impedir operações conflitantes.
- **Aplicação**: essenciais em arquiteturas de alta disponibilidade com recursos ou dados compartilhados.

#### Como lidar com essas limitações

- **Quorum**: exige que um nó ou grupo tenha a quantidade necessária de votos para assumir ou manter o controle.
- **Witness (testemunha)**: terceiro elemento que participa da decisão de quorum, particularmente útil em clusters de dois nós.
- **Fencing**: mecanismo que isola um nó considerado inadequado para continuar operando. Pode incluir desligá-lo remotamente (**STONITH** – Shoot The Other Node In The Head) ou bloquear seu acesso ao storage.

Quorum e fencing são mecanismos complementares: o quorum decide quem tem autorização para operar; o fencing garante que o outro nó deixe efetivamente de acessar os recursos protegidos.
