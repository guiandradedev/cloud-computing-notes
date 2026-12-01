> Aula extra de técnicas de consultoria e comunicação

## Técnicas de Consultoria

**Entrevistas, coleta de dados e elicitação de requisitos**

> Entender as dores do cliente

> Arquiteto de solução: entender as dores do cliente, traduzir em requisitos e desenhar a solução.

## Objetivo: transformar necessidades em requisitos

- **O que o cliente diz**: "Queremos migrar para cloud."
- **O consultor investiga**: "Por quê? Quais cargas? Quais restrições?"
- **O projeto documenta**: Requisitos verificáveis e aprovados.

Levantamento bom evita planejar uma solução tecnicamente correta para o problema errado.

> Segurança em cloud: não resolve todos os problemas, em algun casos até piora, uma vez que continua tendo um SO, Hypervisor, rede, etc. que precisam ser gerenciados. A segurança em cloud é diferente da segurança on-premise. Qual é a necessidade do cliente? Qual é o problema que ele quer resolver? O que ele quer proteger? Quais são os riscos? etc.

## O consultor investiga antes de recomendar

- **Problema**: O que não funciona hoje? Quem é impactado?
- **Resultado desejado**: Qual mudança de negócio justifica o investimento?
- **Restrições**: Orçamento, prazo, segurança, contratos e operação.

**Evite**: "Você precisa de Kubernetes". **Prefira**: "O que sua aplicação precisa suportar?"

## O caminho do levantamento de requisitos

1. **Preparar**: Contexto e agenda
2. **Mapear**: Stakeholders
3. **Coletar**: Fatos e necessidades
4. **Analisar**: Conflitos e prioridades
5. **Validar**: Confirmar entendimento 
    - Escuta ativa -> Perguntar para confirmar entendimento
6. **Registrar**: Critérios e aceites

## Quem precisa ser ouvido? Mapeie stakeholders

- **Patrocinador / negócio**: Resultados, prazo, orçamento e apetite a risco.
- **Usuários / operação**: Processos reais, dores, horários e impactos.
- **Arquitetura / infraestrutura**: Dependências, capacidade, integração e padrões.
- **Segurança / compliance**: Acesso, classificação de dados e obrigações
- **Suporte / finanças**: Sustentação, custos recorrentes e responsabilidades
  - BOM: Build of Materials, lista de componentes e custos de cada item que precisa comprar, como hacks, servidores, etc. É papel do arquiteto de solução levantar o BOM embora não seja responsável financeiro.

## Prepare a entrevista: chegue com hipóteses

### Antes da conversa

- Leia diagramas e inventário disponíveis.
- Defina objetivo, agenda e participantes.
- Prepare perguntas abertas e pontos a confirmar.
  - Pergunta aberta: não ser direcionada, permite que o entrevistado explique o contexto e as necessidades. Exemplo: "Como você faz hoje? Quais são os problemas que você enfrenta?"
- Decida como registrará as respostas.

### Durante a conversa

- Explique escopo e tempo disponíveis.
- Peça exemplos reais e números.
- Separe fatos, opiniões e hipóteses.
- Registre pendências e responsáveis.

## Escolhendo a técnica de coleta de dados

- **Entrevista**: Profundidade e contexto individual.
- **Questionário**: Alcançar muitas pessoas; comparar respostas.
- **Workshop**: Alinhar áreas e resolver divergências.
- **Observação Passiva**: Entender processos reais sem interferir.
- **Documentos existentes**: Conhecer o ambiente e detectar lacunas.
- **Métricas / logs**: Confirmar uso, capacidade e comportamento.

## Entrevista: vá do amplo para o específico

1. **Explorar**: "Como esse processo funciona hoje?"
2. **Aprofundar** "O que ocorre nos dias de maior uso?"
3. **Quantificar**: "Quantas transações? Em qual período?"
4. **Confirmar**: "Entendi que o pico é às 18h. Correto?"

## Perguntas abertas são melhores para descobrir

| Tipo | Evite | Prefira |
|------|-------|---------|
| Induzida | "Você concorda que devemos usar Kubernetes"? | "O que dificulta a implantação hoje?" |
| Vaga | "A performance é boa?" | "Qual tempo de resposta é aceitavel no pico?" |
| Prematura | "Quantas VMs devemos criar?" | "Quais cargas, usuários e metas de capacidade?" |

## Escuta ativa: devolva o entendimento ao cliente

**Cliente**: "No fim do mês o sistema fica lento e a equipe para de trabalhar."

**Consultor**: "Se entendi, há queda de desempenho no fechamento mensal, com impacto nas operações. Qual duração e quantas pessoas são afetadas?"

Ouça → reformule com suas palavras → peça confirmação → aprofunde.

## Escutar não é antecipar a solução

| Atitude pouco consultiva | Atitude consultiva |
|---|---|
| Interromper o cliente com uma tecnologia. | Explorar causas, impactos e dependências. |
| Tratar suposição como fato. | Distinguir opinião, evidência e premissa. |
| Discutir arquitetura sem entender impacto. | Perguntar o que caracteriza sucesso. |
| Registrar somente o que confirma a hipótese. | Validar com pessoas e dados diferentes. |

## Observação passiva: entenda o trabalho real

- **Reunião como ouvinte**: observe decisões, conflitos, linguagem e fluxo de escalonamento.
- **Shadowing / acompanhamento**: acompanhe usuário ou operação executando tarefas e exceções.
- **Telemetria e evidências**: cruze relatos com logs, relatórios, métricas e chamados.

Comunique o objetivo, obtenha autorizações e respeite privacidade e confidencialidade.

## Questionário ou workshop? Objetivos distintos

| Questionário | Workshop |
|---|---|
| Muitos participantes ou unidades geográficas. | Múltiplas áreas com pontos de vista distintos. |
| Perguntas padronizadas, simples e comparáveis. | Mapear processos, dependências e prioridades. |
| Útil para mapear frequência e preferências. | Útil para resolver conflitos com facilitador. |
| Limite: pouco espaço para explorar causas. | Limite: exige moderação e preparação. |

## Da fala vaga ao requisito verificável

| Fala vaga | Requisito verificável |
|---|---|
| "O sistema não pode parar." | Disponibilidade mensal ≥ 99,9%, com janela e exclusões definidas. |
| "O backup precisa ser bom." | RPO ≤ 15 min e teste de restauração trimestral aprovado. |
| "Tem que ser seguro." | Acesso administrativo exige MFA e contas nominativas. |

## Classifique o que foi levantado

- **Funcional**: o que o sistema deve fazer. Ex.: autenticar usuários via SSO.
- **Não funcional**: qual qualidade/limite deve cumprir. Ex.: latência p95 ≤ 300 ms no cenário X.
- **Restrição**: o que limita as alternativas. Ex.: dados restritos à região aprovada.

Além da classificação, registre a origem, prioridade, contexto e responsável por validar.

## Critério de aceite: como provar que foi atendido?

- **Requisito**: RTO ≤ 2 horas para o serviço de faturamento.
- **Cenário de teste**: simular indisponibilidade no ambiente definido.
- **Medição**: intervalo entre declaração do incidente e serviço operacional.
- **Evidência**: relatório com cronologia, registros e aprovação.
- **Validação**: responsável de negócio e de operação confirmam os critérios.

## Conflitos são normais: registre e negocie

- **Segurança**: "Os administradores só podem acessar a plataforma por um caminho corporativo controlado."
- **Operação**: "Precisamos acessar a plataforma rapidamente durante incidentes, de qualquer lugar."

Negocie riscos, exceções, responsáveis e critérios. Não decida sozinho.

## Registre origem, prioridade e rastreabilidade

| ID | Requisito | Origem | Aceite |
|---|---|---|---|
| RF-01 | Autenticação de usuários por SSO | Segurança | Login integrado |
| RNF-02 | RTO ≤ 2 h para faturamento | Operação | Teste de DR |
| RES-03 | Dados na região aprovada | Compliance | Validação de localidade |

**Matriz de rastreabilidade**: requisito → responsável → teste → evidência.

## Simulação: o cliente pede "migrar para cloud"

- **Cenário do cliente**: uma empresa quer migrar seu sistema de pedidos. Há lentidão em picos, integração com ERP legado e preocupação com indisponibilidade. O orçamento e a criticidade ainda não foram quantificados.
- **Desafio dos consultores**: em duplas, formulem 5 perguntas para esclarecer:
  - problema e valor para o negócio
  - carga e dependências
  - continuidade e segurança
  - restrições e responsáveis

## Ao terminar a coleta, o que deve existir?

- **Resumo validado**: problemas, objetivos e decisões confirmados.
- **Lista de requisitos**: IDs, descrições, critérios de aceite e prioridades.
- **Mapa de pendências**: hipóteses, dados faltantes, conflitos e donos.
- **Próximo passo**: validação formal e análise da solução.

Uma boa coleta reduz retrabalho, mas não substitui revisões e descobertas posteriores.
