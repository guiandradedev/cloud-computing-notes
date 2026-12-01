##

### Introdução ao Armazenamento em Nuvem

- **Definição** [...]
- **Modelos de Ofertas** [...]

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

#### Object Storage

##### Características

- **Definição**: organiza dados como objetos que incluem os próprios dados, metadados, e um identificador único.
- **Casos de uso**: excelente para armazenar grandes volumes de dados não estruturados como fotos, vídeos, backups e logs de aplicações. Exemplo: Youtube
- **Escalabilidade**: altamente escalável com suporte a petabytes de dados, e adequado para grandes volumes de dados e objetos que normalmente são manipulados como unidades completas.
- **Interfaces**: acessado via APIs RESTful e protocolos HTTP, sendo amplamente utilizado por serviços como Amazon S3

##### Segurança e Performance

- **Segurança**: oferec econtrole de acesso granular a objetos, criptografia e suporte a versionamento para recuperaeção de dados.
- **Performance**: excelente para grandes volumes de dados e alto throughput, porém geralmente possui maior latência que Block Storage e não é adequado a aplicações que precisam modificar [...]
- **[...]**

#### Block Storage

##### Características

[...]
- **Definição**: o armazenamento é apresentado ao sistema operacional como um dispositivo de blocos. Os dados são lidos e gravados utilizando endereços de bloco.
- **Casos de uso**:
- **Desempenho**:
- **Tecnologias comuns**
Acesso a disco puro baseado em endereçamento de disco, onde pode formatar e criar uma estrutura de filesystem direto

##### Segurança e performance

Criptografia em trânsito e em repouso
[...]

#### File Storage

##### Características

[...]
A principal diferença entre file e block é o acesso a compartilhado. Ambos permitem acessar e escrever parte dos arquivos, tenta controlar acesso compartilhado

##### Segurança e performance

- **Segurança**: suporta controle de permissões de acesso, integraácão com Active Directory e criptografia de arquivos.
    > Não é tão especializado/granular como o Object Storage, mas tem o suficiente.
- **Performance**: depende da rede, protocolo, implementação e workload; soluções modernas podem oferecer alto desempenho.
- **Recomendações**: indicado quando múltiplos clientes precisam acessar uma estrutura compartilhada de arquivos e diretórios

> Exemplo de uso: uma única máquina com /home exportado para a rede, de forma que ao acessar qualquer outra máquina vai tentar montar o que ta disponível no usuário da máquina principal. Isso vai funcionar até mesmo se o usuário entrar em mais de um dispositivo.

#### Database Storage - Relacional e Não-Relacional

[...]

#### Comparação de Performance entre Tipos de Armazenamento

- **Object Storage**: otimizado para armazenamento massivo de dados

#### Pulou muitos slides [...]