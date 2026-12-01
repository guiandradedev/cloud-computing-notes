# Ansible

Automatizando a configuração de várias máquinas com Vagrant + Ansible

## Materiais

- Slides: [Ansible.pdf](<./Ansible.pdf>)
- Código da demo: [Ansible Demo.zip](<./Ansible Demo.zip>)

## Problema

Configurar várias máquinas manualmente é trabalhoso e propenso a erros. Precisamos de uma forma de automatizar esse processo.

- Lento
- Sujeito a erro
- Sem registro, só na memória d ealguém
- Não acompanha a cloud

## Ansible: automação de TI open source

Ansible é uma ferramenta de automação de TI que aplica configurações em várias máquinas a partir de arquivos YAML

Caracetristicas:
- agentless: conecta por ssh, ou seja, nao precisa de um agente instalado
- push: o nó de controle envia as mudanças para os nós gerenciados, ao contrário do pull, onde os nós buscam as mudanças
- declarativo: descreve o estado desejado, e o Ansible faz as mudanças necessárias para chegar nesse estado
- idempotente: repetir a mesma operação não muda o resultado, ou seja, se a máquina já está no estado desejado, não faz nada

Onde é usado: 
- gerencia de configuracoes
- provisionamento
- deploy de aplicações
- orquestração

## Vagrant cria as máquinas, Ansible configura

Vagrant cria a infraestrutura de vms a partir de um Vagrantfile, o ansible vai instalar e configurar o software nessas vms a partir de um playbook, garantindo um ambiente reproduzivel.

## Um nó de controle, varias máquinas gerenciadas

manager: 
- tem o ansible e o python instalados
- guarda inventario e playbooks
- - inicia as conexoes no modelo push

workers: nós gerenciados com ssh.

> agentless: nada do ansible fica instalado nos nós gerenciados, apenas o ssh + python

## O inventário diz quem são as máquinas

O inventario é um arquivo que lista as máquinas gerenciadas, podendo ser estático ou dinâmico. O inventário pode ser um arquivo de texto simples, um script que gera a lista de máquinas, ou uma integração com uma ferramenta de gerenciamento de nuvem.

- Grupos: [workers reune maquinas afins]
- Variaveis

hosts.ini
[...]

## Comando ad-hoc: uma linha, várias máquinas

Quando quer executar um comando simples sem criar um playbook pode-se usar o comando ad-hoc, que é uma linha de comando que executa uma ação em várias máquinas.

## O que acontece em cada execucao

1 - le o inventario e descobre o nome das maquinas
2 - conecta via ssh
3 - copia o arquivo e manda para uma pasta temporaria
4 - realiza a execucao
5 - retorna o status da tarefa

## O playbook descreve o que fazer em YAML

[...]

## Rodar duas vezes leva ao mesmo resultado

Idempotencia: executar a mesma operação várias vezes produ o mesmo resultado que executá-la uma vez. Os módulos comparam o estado atual com o desejado e só mudam o que for diferente.

[...]

## Um playbook, a mesma configuração em todas as máquinas

- Consistencia
- Reutilizacao
- Escala
- IaC
