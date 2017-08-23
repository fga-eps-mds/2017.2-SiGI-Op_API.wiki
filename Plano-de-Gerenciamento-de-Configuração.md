**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
22/08/2017 | 0.1      | Estrutura do documento e Introdução | Mateus Andrade
22/08/2017 | 0.2      | Objetivo e Ferramentas | Mateus Andrade

## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#1-introdu%C3%A7%C3%A3o)
2. [Objetivo](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#2-objetivo)
3. [Ferramentas](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#3-ferramentas)

    3.1. [Git](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#31-git)

    3.2. [GitHub](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#32-github)

    3.3. [Travis CI](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#33-travis-ci)

    3.4. [Docker](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#34-docker)

    3.5. [Chef + Chake](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#35-chef--chake)

4. [Políticas de Versionamento]()
5. [Integração e Deploy contínuo (CI/CD)]()
6. [Revisão de Código]()
7. [Referências]()


# 1. Introdução

<p align="justify">
Este documento contém a descrição detalhada da abordagem da Gerência de Configuração adotada no desenvolvimento do projeto, as ferramentas, políticas e métodos utilizados. As políticas serão descritas ao longo do documento assim como as ferramentas serão utilizadas, será descrita as fases envolvidas desde o desenvolvimento até a homologação da aplicação.
</p>

# 2. Objetivo

<p align="justify">
A Gerência de Configuração é uma área cuja sua função é fornecer apoio ao desenvolvimento, através disso, com boas práticas, ferramentas úteis e políticas bem definidas o processo envolvido garante a qualidade do processo (qualidade interna), na qualidade externa consequentemente na qualidade em uso. Este documento foi elaborado no intuito de descrever uma abordagem detalhada o qual a equipe julgou necessária para assegurar um processo coeso de desenvolvimento.
</p>

# 3. Ferramentas

**Ferramenta** | **Descrição**                         |
-------------|-----------------------------------------|
|Git         | Controlador de Versão                   |
|GitHub      | Ambiente de hospedagem do repositório   |
|Travis CI   | Ferramenta de Integração Contínua       |
|Docker      | Plataforma de containers                |
|Chef + Chake| Automatização da preparação do ambiente |

## 3.1 Git
<p align="justify">
Para o versionamento do código será adotado o Git, é uma ferramenta de controle de versão descentralizada, de forma que é possível realizar as alterações locais versionando o código sem a necessidade de acesso ao repositório remoto de forma instântanea.
</p>

## 3.2 GitHub

<p align="justify">
O GitHub será aderido para a hospedagem do repositório remoto e o ambiente de auxílio ao controle de versão, além de servir como hospedeiro do repositório também será utilizado para realizar revisão de código, marcação de releases e ambiente de documentação.
</p>

## 3.3 Travis CI

<p align="justify">
Como ferramenta de Integração Contínua será adotado o Travis CI, os testes serão executados a cada push nas branches e quando um Pull Request for criado, sendo possível apenas o merge da branch de desenvolvimento com a master se os testes passarem ou a 'build' passar a partir do estado atual da branch, os testes previstos serão detalhados mais a frente, a ferramenta também será utilizada para realizar deploy contínuo a cada fechamento de tag no ambiente Heroku, mais detalhes são descritos no tópico de Integração Contínua.
</p>

## 3.4 Docker

<p align="justify">
O Docker é um plataforma que permite que a criação, execute e faça deploy de containers. De maneira simples, um container é o empacotamento da sua aplicação mais as dependências dela. A plataforma será utilizada para executar a aplicação sem precisar instalar as dependências de forma direta em uma máquina, assim facilitando o desenvolvimento quando o deploy para o ambiente de produção.
</p>

## 3.5 Chef + Chake

<p  align="justify">
O Chef será utilizado para a automatização da preparação do ambiente e configuração da aplicação, o Chake é por sua vez é uma ferramenta que permite executar a receita em vários locais, sem a necessidade do Chef-Server cujo é um serviço pago.
</p>