# Cluster Distribuído Apache HBase com Hadoop HDFS utilizando Docker

## Visão Geral

Este projeto apresenta a implementação de um ambiente distribuído utilizando **Apache HBase** sobre **Apache Hadoop HDFS**, executado através de contêineres Docker distribuídos entre dois computadores conectados em uma mesma rede local.

O principal objetivo foi demonstrar como um banco de dados NoSQL distribuído pode armazenar e consultar grandes volumes de dados utilizando os conceitos de armazenamento distribuído, processamento paralelo e escalabilidade horizontal.

Como conjunto de dados foi utilizado o **Cadastro Nacional de Pessoa Jurídica (CNPJ)** disponibilizado pelo Kaggle, contendo milhões de registros distribuídos entre diversos arquivos CSV de vários gigabytes.

---

# Objetivos

* Implementar um cluster distribuído do Apache HBase.
* Configurar um ambiente Hadoop utilizando HDFS.
* Distribuir o armazenamento dos dados entre dois computadores.
* Importar grandes volumes de dados para o banco utilizando MapReduce.
* Demonstrar consultas distribuídas sobre milhões de registros.
* Estudar o funcionamento interno dos principais componentes do Hadoop e HBase.

---

# Tecnologias Utilizadas

* Apache HBase
* Apache Hadoop
* HDFS (Hadoop Distributed File System)
* ZooKeeper
* HBase Master
* RegionServer
* NameNode
* DataNode
* YARN
* MapReduce
* ImportTsv
* Docker
* Docker Compose
* Ubuntu (WSL2)
* PowerShell
* Git
* GitHub

---

# Arquitetura do Projeto

O cluster foi dividido em dois computadores.

## PC A

Responsável pelos serviços principais do cluster.

Serviços executados:

* ZooKeeper
* NameNode
* DataNode
* ResourceManager
* NodeManager
* HistoryServer
* HBase Master
* HBase RegionServer

## PC B

Responsável por expandir o cluster.

Serviços executados:

* DataNode secundário
* HBase RegionServer secundário

Dessa forma o armazenamento e o processamento passaram a ser distribuídos entre duas máquinas.

---

# Funcionamento do Projeto

Inicialmente foi realizado o clone do repositório base utilizado para execução do ambiente distribuído.

Após isso foram realizadas diversas adaptações para permitir que o cluster funcionasse em dois computadores diferentes.

Foram criados arquivos adicionais para inicialização do segundo DataNode e do segundo RegionServer, além da configuração da comunicação entre ambos utilizando endereços IP privados na mesma rede local.

Todo o ambiente foi executado através de contêineres Docker, permitindo isolar cada componente do Hadoop e do HBase em serviços independentes.

---

# Armazenamento Distribuído

Os conjuntos de dados utilizados foram obtidos através do Kaggle.

Após o download, os arquivos CSV foram copiados para o NameNode utilizando Docker.

Posteriormente foram enviados para o HDFS.

Durante essa etapa o Hadoop dividiu automaticamente os arquivos em blocos de aproximadamente 128 MB.

Esses blocos foram distribuídos entre os DataNodes presentes no cluster.

O NameNode permaneceu responsável apenas pelos metadados, enquanto os DataNodes armazenaram fisicamente os blocos dos arquivos.

---

# Importação para o HBase

Após o armazenamento no HDFS foi criada a estrutura das tabelas no Apache HBase.

Cada tabela foi organizada utilizando:

* Row Key
* Column Family
* Colunas

A importação foi realizada utilizando a ferramenta **ImportTsv**, que executa um processo **MapReduce** responsável por:

* Ler o arquivo CSV armazenado no HDFS.
* Processar milhões de linhas em paralelo.
* Converter cada linha em registros HBase.
* Enviar os dados aos RegionServers.
* Armazenar os registros como HFiles sobre o HDFS.

---

# Componentes Utilizados

## ZooKeeper

Responsável pela coordenação do cluster, monitorando os serviços ativos e auxiliando na comunicação entre os componentes do HBase.

## NameNode

Gerencia toda a estrutura lógica do HDFS, mantendo informações sobre localização dos blocos e organização do sistema de arquivos.

## DataNode

Armazena fisicamente os blocos dos arquivos distribuídos pelo HDFS.

## HBase Master

Coordena o funcionamento do banco de dados, distribuindo regiões entre os RegionServers e monitorando o estado do cluster.

## RegionServer

Responsável pelo armazenamento e processamento das tabelas do HBase.

## YARN

Gerencia os recursos computacionais do cluster durante a execução dos processos distribuídos.

## MapReduce

Executa o processamento paralelo dos arquivos durante a importação realizada pelo ImportTsv.

---

# Consultas

Após a conclusão da importação, as consultas passaram a ser realizadas diretamente através do HBase Shell.

Foram utilizados comandos como:

* scan
* get
* count

Essas consultas demonstraram o funcionamento do armazenamento distribuído e do processamento realizado pelos RegionServers.

---

# Desafios Encontrados

Durante o desenvolvimento foram encontrados diversos desafios técnicos.

Entre eles destacam-se:

* Configuração da comunicação entre os dois computadores.
* Ajustes dos arquivos Docker Compose.
* Configuração dos DataNodes e RegionServers.
* Problemas de comunicação entre os nós.
* Recuperação de regiões do HBase.
* Configuração correta do ImportTsv.
* Ajustes de firewall e rede local.
* Configuração do HDFS distribuído.
* Sincronização entre os componentes do Hadoop e HBase.

Todos esses problemas foram resolvidos através da análise dos logs, reconfiguração dos serviços e ajustes na infraestrutura distribuída.

---

# Estrutura do Projeto

```text
PC A
│
├── docker-compose-distributed-local.yml
├── hadoop.env
├── hbase-distributed-local.env
├── transferencia/
└── demais arquivos do cluster

PC B
│
├── datanode.yml
├── hbase-region-b.yml
├── hadoop.env
├── hbase-distributed-local.env
└── demais arquivos do cluster
```

---

# Dataset

O projeto utiliza os conjuntos de dados públicos do Cadastro Nacional de Pessoa Jurídica (CNPJ), disponibilizados através da plataforma Kaggle.

Por serem arquivos muito grandes, os datasets não acompanham este repositório.

---

# Resultados Obtidos

Ao final do projeto foi possível:

* Construir um cluster distribuído utilizando dois computadores.
* Armazenar arquivos de vários gigabytes no HDFS.
* Importar milhões de registros para o Apache HBase.
* Realizar consultas distribuídas utilizando HBase Shell.
* Demonstrar o funcionamento prático de um banco NoSQL distribuído.
* Validar a comunicação entre os componentes do Hadoop e do HBase.

---

## Créditos e projeto de referência

Este projeto foi desenvolvido para fins acadêmicos, utilizando
como base o repositório:

- [Big Data Europe — docker-hbase](https://github.com/big-data-europe/docker-hbase)

Os créditos pela implementação original pertencem à organização
Big Data Europe e aos respectivos desenvolvedores e mantenedores
do projeto.

## Adaptações e contribuições

As contribuições realizadas neste projeto concentram-se em:

- Adaptação da infraestrutura para execução distribuída entre
  dois computadores físicos conectados à mesma rede local.
- Personalização dos arquivos Docker Compose.
- Configuração da comunicação entre os nós do cluster.
- Configuração e integração de DataNodes e RegionServers.
- Distribuição do armazenamento através do Hadoop HDFS.
- Importação de grandes volumes de dados utilizando MapReduce
  e ImportTsv.
- Modelagem e consultas distribuídas utilizando Apache HBase.
- Diagnóstico e resolução de problemas de infraestrutura,
  conectividade e comunicação entre serviços.
- Documentação da arquitetura e dos experimentos realizados.

## Segurança e finalidade acadêmica

Este repositório possui finalidade exclusivamente educacional
e experimental, com foco no estudo de sistemas distribuídos,
engenharia de infraestrutura, bancos de dados NoSQL e Big Data.

As configurações foram utilizadas em um ambiente controlado
de rede local e não são recomendadas para produção sem as
devidas adaptações de segurança.

Os endereços IP reais foram substituídos por identificadores
genéricos, e os conjuntos de dados utilizados nos experimentos
não estão incluídos neste repositório.

Este projeto permitiu compreender, de forma prática, o funcionamento interno de um ambiente distribuído baseado em Apache Hadoop e Apache HBase, abordando desde a configuração da infraestrutura até o armazenamento, processamento e consulta de grandes volumes de dados.

Além da implementação do cluster, o projeto proporcionou experiência com tecnologias amplamente utilizadas em ambientes de Big Data, demonstrando conceitos de escalabilidade horizontal, armazenamento distribuído, processamento paralelo e gerenciamento de grandes conjuntos de dados utilizando contêineres Docker.
