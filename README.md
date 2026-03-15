
# Desafio Docker – Microserviços, Cluster e Docker Swarm

## Visão Geral

Este repositório apresenta um laboratório prático utilizando **Docker** para demonstrar conceitos fundamentais de **microserviços**, **clusterização de aplicações** e **balanceamento de carga**.

O objetivo do projeto é simular um ambiente moderno de infraestrutura distribuída, semelhante ao utilizado em aplicações que rodam em nuvens públicas. Durante o desafio são criados containers de aplicação e banco de dados, configurado um cluster utilizando **Docker Swarm** e implementado um **proxy reverso com NGINX** para balanceamento de carga.

Além disso, o ambiente é submetido a testes de estresse para observar o comportamento do sistema quando múltiplas requisições são enviadas simultaneamente.

---

# Contexto: Computação em Nuvem e Microserviços

## Problemas da Nuvem Privada

Muitas empresas iniciaram suas infraestruturas utilizando **nuvens privadas**, onde todos os servidores são mantidos internamente. Embora isso ofereça controle total do ambiente, alguns problemas comuns surgem com o crescimento das aplicações:

* Alto custo de manutenção de servidores
* Escalabilidade limitada
* Necessidade constante de gerenciamento de hardware
* Baixa flexibilidade para expansão rápida

Essas limitações levaram muitas organizações a migrarem para **nuvens públicas**, que oferecem maior elasticidade e facilidade de gerenciamento.

---

## Vantagens da Nuvem Pública

A migração para nuvem pública trouxe diversos benefícios:

* Escalabilidade sob demanda
* Redução de custos com infraestrutura física
* Alta disponibilidade
* Facilidade de automação e orquestração

Nesse contexto surgiram arquiteturas baseadas em **microserviços**, que permitem dividir sistemas complexos em pequenos serviços independentes.

---

# Microserviços

A arquitetura de **microserviços** consiste em dividir uma aplicação em vários serviços menores, cada um responsável por uma função específica.

Características principais:

* Serviços independentes
* Escalabilidade individual
* Comunicação via rede
* Implantação isolada

Para executar esses serviços de forma eficiente, ferramentas de containerização como **Docker** são amplamente utilizadas.

---

# O que é Docker

Docker é uma plataforma de containerização que permite empacotar aplicações e suas dependências dentro de **containers**, garantindo que o software funcione da mesma forma em qualquer ambiente.

Os containers são leves, rápidos e isolados, tornando-os ideais para ambientes baseados em microserviços.

---

# O que é um Cluster

Um **cluster** é um conjunto de máquinas ou nós que trabalham juntos para executar uma aplicação de forma distribuída.

Benefícios do uso de clusters:

* Alta disponibilidade
* Distribuição de carga
* Escalabilidade horizontal
* Maior tolerância a falhas

Para gerenciar clusters de containers, existem ferramentas de orquestração.

---

# O que é Docker Swarm

O **Docker Swarm** é uma ferramenta de orquestração nativa do Docker que permite criar e gerenciar clusters de containers.

Com ele é possível:

* agrupar múltiplos servidores em um cluster
* distribuir containers entre os nós
* replicar serviços automaticamente
* realizar balanceamento de carga interno

---

# Etapas do Projeto

## 1. Entendendo o Primeiro Container

O projeto começa com a criação de um container simples para entender como funciona a execução de aplicações dentro do Docker.

Nesse momento são explorados conceitos como:

* imagens Docker
* execução de containers
* mapeamento de portas
* persistência de dados

---

## 2. Criando o Container MySQL

Após compreender o funcionamento básico dos containers, é criado um container executando **MySQL**, responsável por armazenar os dados gerados pela aplicação.

O banco de dados será utilizado por múltiplos containers da aplicação, simulando um ambiente compartilhado típico de sistemas distribuídos.

---

## 3. Estressando o Container

Para observar o comportamento da aplicação sob carga, são realizadas diversas requisições simultâneas.

Esse processo permite analisar:

* desempenho do container
* limites de processamento
* necessidade de escalabilidade

---

## 4. Iniciando o Cluster com Docker Swarm

Em seguida, o ambiente é transformado em um cluster utilizando **Docker Swarm**.

Com isso, múltiplos nós passam a trabalhar juntos, permitindo a distribuição de containers entre diferentes máquinas.

---

## 5. Criando Serviços no Cluster

Dentro do cluster são criados **serviços Docker**, que representam containers gerenciados pelo Swarm.

Esses serviços podem ser replicados automaticamente para aumentar a capacidade de atendimento da aplicação.

---

## 6. Replicação de Containers

O Swarm permite criar múltiplas instâncias de um serviço.

Isso significa que várias cópias da aplicação podem rodar simultaneamente em diferentes nós do cluster, aumentando a capacidade de processamento e a tolerância a falhas.

---

## 7. Replicação de Volume no Cluster

Como os containers podem ser recriados a qualquer momento, é necessário garantir que os dados persistam.

Para isso são utilizados **volumes**, que permitem armazenar dados fora do ciclo de vida dos containers.

---

## 8. Criando o Proxy Reverso

Para que os usuários possam acessar o sistema de forma transparente, é criado um **proxy reverso** responsável por encaminhar as requisições para os containers disponíveis.

---

## 9. Utilizando NGINX como Load Balancer

O proxy reverso é implementado utilizando **NGINX**, que atua como **balanceador de carga**.

Ele recebe as requisições dos usuários e as distribui entre os containers da aplicação.

Esse processo permite que múltiplos serviços atendam simultaneamente às requisições dos clientes.

---

## 10. Estressando o Cluster

Por fim, o cluster completo é submetido a testes de estresse.

Durante esses testes é possível observar:

* distribuição de requisições entre containers
* comportamento do balanceador de carga
* capacidade de escalabilidade do cluster

---

# Tecnologias Utilizadas

* Docker
* Docker Swarm
* MySQL
* NGINX
* PHP

---

# Conclusão

Este projeto demonstra, de forma prática, como tecnologias modernas de containerização e orquestração podem ser utilizadas para construir sistemas escaláveis e distribuídos.

A utilização de Docker e Docker Swarm permite criar ambientes semelhantes aos encontrados em infraestruturas reais de nuvem, onde aplicações são executadas em clusters de containers com balanceamento de carga e alta disponibilidade.

Docker: Utilização prática no cenário de Microsserviços
Denilson Bonatti, Instrutor - Digital Innovation One

