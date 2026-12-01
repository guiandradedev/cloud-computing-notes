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

[...]

## O caminho do levantamento de requisitos

1. **Preparar**: Contexto e agenda
2. **Mapear**: Stakeholders
3. **Coletar**: Fatos e necessidades
4. **Analisar**: Conflitos e prioridades
5. **Validar**: Confirmar entendimento 
    - Escuta ativa -> Perguntar para confirmar entendimento
6. **Registrar**: Critérios e aceites

## Quem precisa ser ouvido? Mapeie stakeholders

[...]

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
- Decida como registrará as perguntas.

### Durante a conversa

- Explique escopo e tempo disponíveis.
- Peça exemplos reais e números.
- Separe fatos, opiniões e hipóteses.
- Registre pendências e responsabilidades.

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
3. **Quantificar**: "Quantas transações são processadas no pico?"
4. **Confirmar**: "Entendi que o pico é às 18h. Correto?"

## Perguntas abertas são melhores para descobrir

| Tipo | Evite | Prefira |
|------|-------|---------|
| Induzida | "Você concorda que devemos usar Kubernetes"? | "O que dificulta a implantação hoje?" |
| Vaga | "A performance é boa?" | "Qual tempo médio de resposta é aceitavel no pico? |
| Prematura | "Quantas VMs devemos criar?" | "Quais cargas, usuários e metas de capacidade?" |

## Escuta ativa: devolva o entendimento ao cliente

[...]
**Cliente**: 

## Escutar não é antecipar a solução

[...] #preguica