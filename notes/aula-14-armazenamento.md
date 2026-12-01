## Armazenamento de Dados

### Introdução ao Armazenamento em Nuvem

- **Definição**: armazenamento em nuvem é a entrega de capacidade de armazenamento sob demanda por meio da internet, gerenciado por um provedor de cloud.
- **Modelos de Ofertas**: principais categorias incluem File Storage, Block Storage e Object Storage.
- **Importância na decisão**: a escolha da oferta depende de fatores como desempenho, escalabilidade, custo, segurança e tipo de dados a serem armazenados.

### Tipos de Ofertas de Armazenamento em Nuvem

- **File storage**: Armazenamento baseado em arquivos, comumente usado para documentos e compartilhamento de arquivos.
> hierarquia de pastas de arquivos, usado quando precisa de acesso ao ambiente de forma compartilhada -> varias maquinas e usuarios acessando simultaneamente. hierarquia de diretorios nativas. Usa o protocolo NFS para acessar discos remotamente
- **Block storage**: Armazenamento no nível de blocos, altamente eficiente para bancos de dados e sistemas operacionais.
> acesso a disco como um block device, da endereço e acessa diretamente o bloco, sem precisar buscar indexação pois ja tem o indice. Usado quando precisa de performance, nível de I/O alto
- **Object storage**: Armazenamento de grandes volumes de dados não estruturados, como mídia, backups e dados de sensores.
> Não precisa de hierarquia na hora de fornecer os dados. Alto volume de armazenamento sem precisar estar amarrado em uma estrutura

**Especialidade de Block Storage**:
- Database Storage: Inclui armazenamento relacional (SQL) e não relacional (NoSQL) para dados estruturados e semi-estruturados.

> SQLite não permite acesso simultaneo pois ele é um arquivo. Para acesso simultaneo, até mesmo em threads, é necessário implementar na mão formas de sincronização para evitar condição de corrida.

*Fonte do slide: thecloudgirl.dev/storage2/types-of-storage*

#### Object Storage

##### Características

- **Definição**: organiza dados como objetos que incluem os próprios dados, metadados, e um identificador único.
- **Casos de uso**: excelente para armazenar grandes volumes de dados não estruturados como fotos, vídeos, backups e logs de aplicações. Exemplo: Youtube
- **Escalabilidade**: altamente escalável com suporte a petabytes de dados, e adequado para grandes volumes de dados e objetos que normalmente são manipulados como unidades completas.
- **Interfaces**: acessado via APIs RESTful e protocolos HTTP, sendo amplamente utilizado por serviços como Amazon S3

##### Segurança e Performance

- **Segurança**: oferece controle de acesso granular a objetos, criptografia e suporte a versionamento para recuperação de dados.
- **Performance**: excelente para grandes volumes de dados e alto throughput, porém geralmente possui maior latência que Block Storage e não é adequado a aplicações que precisam modificar pequenos blocos de um arquivo de forma aleatória.
- **Recomendações**: ideal para backups, arquivamento e armazenamento de mídia, onde a escalabilidade e o custo-benefício são mais importantes do que o desempenho de transações.

#### Block Storage

##### Características

- **Definição**: o armazenamento é apresentado ao sistema operacional como um dispositivo de blocos. Os dados são lidos e gravados utilizando endereços de bloco.
- **Casos de uso**: ideal para bancos de dados, servidores virtuais e aplicações empresariais de alto desempenho.
- **Desempenho**: normalmente oferece menor latência e alto IOPS para workloads de acesso aleatório, sendo muito utilizado em bancos de dados e discos de VMs.
- **Tecnologias comuns**: iSCSI e Fibre Channel são populares para fornecer conectividade de alta velocidade.

> Acesso a disco puro baseado em endereçamento de disco, onde pode formatar e criar uma estrutura de filesystem direto

##### Segurança e performance

- **Segurança**: suporta criptografia em trânsito e em repouso, além de controles de acesso baseados em identidade.
- **Performance**: adequado para workloads que exigem baixa latência e operações frequentes de leitura/escrita aleatória, como bancos de dados transacionais.
- **Recomendações**: ideal para cenários de alta performance, onde a baixa latência e alta confiabilidade são essenciais, como em bancos de dados ou aplicativos de missão crítica.

#### File Storage

##### Características

- **Definição**: armazena dados como arquivos organizados em hierarquias de pastas.
- **Casos de uso**: ideal para compartilhamento de arquivos, documentos corporativos, imagens e mídia.
- **Interfaces de acesso**: protocolos como NFS (Network File System) e SMB (Server Message Block).
- **Desempenho**: adequado para compartilhamento e acesso simultâneo por múltiplos clientes. O desempenho depende da implementação, protocolo, rede e workload; normalmente apresenta maior overhead que o acesso direto a blocos.

> A principal diferença entre file e block é o acesso a compartilhado. Ambos permitem acessar e escrever parte dos arquivos, tenta controlar acesso compartilhado

##### Segurança e performance

- **Segurança**: suporta controle de permissões de acesso, integração com Active Directory e criptografia de arquivos.
    > Não é tão especializado/granular como o Object Storage, mas tem o suficiente.
- **Performance**: depende da rede, protocolo, implementação e workload; soluções modernas podem oferecer alto desempenho.
- **Recomendações**: indicado quando múltiplos clientes precisam acessar uma estrutura compartilhada de arquivos e diretórios

> Exemplo de uso: uma única máquina com /home exportado para a rede, de forma que ao acessar qualquer outra máquina vai tentar montar o que ta disponível no usuário da máquina principal. Isso vai funcionar até mesmo se o usuário entrar em mais de um dispositivo.

#### Database Storage - Relacional e Não-Relacional

- **SQL**: geralmente utilizado quando há modelo relacional, consultas estruturadas e necessidade de transações complexas.
- **NoSQL**: oferece diferentes modelos de dados, como documento, chave-valor, colunar e grafo, sendo frequentemente utilizado em arquiteturas distribuídas e aplicações que exigem grande escalabilidade.
- **Recomendações**: a escolha entre SQL e NoSQL depende do modelo de dados, padrões de consulta, requisitos transacionais, consistência, disponibilidade e escalabilidade da aplicação.

#### Comparação de Performance entre Tipos de Armazenamento

- **Object Storage**: otimizado para armazenamento massivo de dados com baixa necessidade de alteração.
- **Block Storage**: melhor performance para leitura e gravação frequente, com baixa latência.
- **File Storage**: desempenho limitado para grandes volumes de dados ou transações de alta velocidade.
- **Database Services**: o desempenho e a escalabilidade dependem da arquitetura do banco, mecanismo de armazenamento, modelo de consistência, índices, replicação e distribuição dos dados.

### Considerações sobre Segurança

- **Criptografia de dados**: essencial para proteger dados em repouso e em trânsito. Verificar se o provedor oferece suporte a criptografia nativa.
- **Gerenciamento de acessos**: implementação de políticas de acesso baseadas em identidade e controle granular sobre quem pode ler, escrever ou modificar dados.
- **Conformidade**: garantir que o serviço atenda a regulamentações como LGPD, GDPR e outras exigências de proteção de dados.

### Custos Associados

- **Object Storage**: normalmente oferece baixo custo por GB para grandes volumes, mas requests e transferência de dados podem impactar o custo.
- **Block Storage**: custo depende de capacidade, IOPS e throughput provisionados.
- **File Storage**: custo depende de capacidade, performance, tier e serviço utilizado.
- **Fatores que impactam o custo**: capacidade de armazenamento, número de transações, replicação de dados e necessidade de segurança adicional.

### Fatores a Considerar na Escolha do Tipo de Armazenamento

- **Natureza dos dados**: dados estruturados (bancos de dados), não estruturados (mídia, backups) ou semi-estruturados (logs, sensores).
- **Frequência de acesso**: armazenamento de alto desempenho (block storage) é indicado para dados frequentemente acessados e modificados.
- **Escalabilidade**: Object Storage é ideal para dados que precisam ser armazenados em larga escala com poucos limites.
- **Latência e desempenho**: aplicações sensíveis ao tempo exigem block storage, enquanto arquivos e objetos podem tolerar maior latência.

### Resumo das diferenças

(Tabela-resumo no slide, só como imagem.)

| | Object | Block | File |
|---|---|---|---|
| Organização | Objetos (dados + metadados + ID), sem hierarquia | Blocos endereçados | Hierarquia de pastas |
| Acesso | API REST/HTTP (ex.: S3) | iSCSI, Fibre Channel (como disco local) | NFS, SMB |
| Desempenho | Alto throughput, maior latência | Menor latência, alto IOPS | Depende da rede/protocolo; mais overhead |
| Uso típico | Backup, mídia, arquivamento, logs | Banco de dados, disco de VM | Compartilhamento entre múltiplos clientes |
| Custo | Baixo por GB (requests e transferência pesam) | Capacidade + IOPS + throughput | Capacidade + performance + tier |

### Atividade

- Pesquise qual tipo de storage é comumente utilizado como disco persistente de VMs. Para containers, explique quais tipos de storage podem ser utilizados para persistência e por que a escolha depende da aplicação.
- Do ponto de vista do usuário, qual modelo de armazenamento o Google Drive mais se aproxima? Esse modelo de acesso revela necessariamente como os dados são armazenados internamente pelo provedor? Justifique.
