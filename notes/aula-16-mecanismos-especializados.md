## Mecanismos Especializados

[...] perdi a aula

#### Exemplo de Automação de Escala

Caso Prático de Escalabilidade:
- Escalonamento Vertical: aumenta ou diminui os recursos de um servidor virtual
[...]

#### Integração com Load Balancer

[...]

#### Formas de Implementação

- Nginx ou Linux LVS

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

[...]
> Redirecionamento nas sessões com base no endpoint acessado.
> Roteamento externo em HTTPS, interno em HTTP para facilitar a comunicação

##### Exemplo de DNS LB
> Fazer LB via DNS é a pior opcao pois caso um servidor caia, vai demorar muito pra atualizar e vai perder as requisições. Uma vez que a maioria dos servidoers estao proximos, vira praticamente um roteamento estatico
> Mas por geolocalização é bom: quando o acesso é da ásia vai pra um IP, se vai do EUA vai pra outro. Isso é bom pq vai pro servidor mais próximo, sendo uma resposta dinâmica e não sempre a mesma

##### Algoritmos de LB

1. Round-Robin
2. Weighted Round-Robin
3. Least Connections
4. Least Response Time
5. IP Hash

> RR
> WRR: Se um servidor tem mais capacidade, atribui mais peso a ele
> LC: 
> LRT:
> IPH:

### SLA Monitor

[...]

### Health Checkers

> LB para um serviço que deu crash, cada usuario que cai nele deu problema.
> Para resolver isso implementa health checkers para garantir que os servidores que estão no cluster estão funcionando.

#### Métodos de Verificação de Integridade

- **TCP**: testa se uma conexão pode ser estabelecidada na porta configurada.
- **HTTP/HTTPS**: verifica códigos de retorno e, opcionalmente, o conteúdo da resposta.
- **Verificações profundas**: testam dependências como banco de dados ou filas.

A escolha depende do serviço e do custo de cada verificação