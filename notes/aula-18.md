##

## Para refletir...

[...] imagem é boa

## Waterfall

- Organiza o projeto em fases predominantemente sequenciais, com planejamento e critérios de aprovação definidos.
- É mais indicado quando requisitos e entregáveis são relativamente estáveis, os riscos são conhecidos e há necessidade de documentação e rastreabilidade.
- O trabalho começa com a análise de requisitos e a definição do escopo; a WBS decompõe os entregáveis, e o cronograma (por exemplo, um Gantt) organiza atividades, dependências e prazos.
- Mudanças continuam possíveis, mas exigem análise de impacto e controle formal.

> Waterfall x Agile
> Ambas são boas e tem suas vantagens, mas acreditam que tudo se encaixa em metologia ágil
> Waterfall sao projetos de claro planejamento, analise de requisitos, stakeholders, objetivos etc. É definido no inicio e não muda. 
> Waterfall = planeja, desenvolve e entrega. Cenários que precisa de muita interação com o cliente (requerimentos mudam) se enquadra no agil.

## Antes de projetar a solução

### Análise de Requisitos

[...]

1. **Elicitação**: entrevistas, workshops, observação, normas, sistemas existentes e identificação dos stakeholders.
2. **Análise e priorização**: resolver ambiguidades, conflitos, viabilidade, riscos, dependências e limites de escopo.
3. **Especificação**: documentar requisitos funcionais, não funcionais, restrições e interfaces.
4. **Validação e aprovação**: definir. critérios de aceite, verificar constiência com stakeholders e aprovar a baseline.

**Exemplo (migração para cloud): disponibilidade >= 99.9%; RPO <= 15 min; autenticação SSO; dados armazenados na região aprovada.**

### Requisitos, casos de uso e critérios de aceite

1. **Requisitos Funcionais** (RF): funcionalidades
    - RF-01: o operador deve consultar o status da migração e iniciar o rollback autorizado.
2. **Requisitos Não Funcionais** (RNF): SLA, performance
3. **Caso de uso** (UC): cenários
    - UC-01: Reverter migração
      Ator: operador autorizado
      Pré-condição: backup válido
      Fluxo: solicita -> valida -> reverte -> registra resultado
4. **Critério de aceite**
    - AC-01: apenas perfis aprovados podem executar rollback.
    - AC-02: logs registram solicitante, horário e resultado.
    - AC-03: serviço retorna a versão anterior.

### Exemplo de WBS: migração para cloud

[...] adicionar fluxo

**A WBS mostra "o que entregar". A ordem de execução, a duração e as dependências serão detalhadas no cronograma.**

> Foco do WBS é quebrar o projeto em fases para permitir o planejamento temporal das atividades.

### Do WBS ao gráfico de Gantt

[...] fluxo

O Gantt é uma visualização do cronograma, não uma característica exclusiva de Waterfall. O caminho crítico é a cadeia de atividades que determina a duração mínima planejada do projeto.

### O que é um gráfico de Gantt?

[...] adicionar imagem

## Fases da Metodologia Waterfall

[...]

