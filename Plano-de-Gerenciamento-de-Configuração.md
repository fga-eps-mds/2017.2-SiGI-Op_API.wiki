**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
22/08/2017 | 0.1      | Estrutura do documento e Introdução | Mateus Andrade
22/08/2017 | 0.2      | Objetivo e Ferramentas | Mateus Andrade
22/08/2017 | 0.3      | Políticas, CI/CD, revisão de código e referências | Mateus Andrade

## Sumário

1. [Introdução](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#1-introdu%C3%A7%C3%A3o)
2. [Objetivo](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#2-objetivo)
3. [Ferramentas](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#3-ferramentas)

    3.1. [Git](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#31-git)

    3.2. [GitHub](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#32-github)

    3.3. [Travis CI](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#33-travis-ci)

    3.4. [Docker](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#34-docker)

    3.5. [Chef + Chake](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#35-chef--chake)

4. [Políticas de Versionamento](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#4-pol%C3%ADticas-de-versionamento)

   4.1[Política de Commits](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#41-pol%C3%ADtica-de-commits)

   4.2[Política de branches, tags e versões](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#42-pol%C3%ADtica-de-branches-tags-e-vers%C3%B5es)

5. [Integração e Deploy contínuo (CI/CD)](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#5-integra%C3%A7%C3%A3o-cont%C3%ADnua-e-deploy-cont%C3%ADnuocicd)
6. [Revisão de Código](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#6-revis%C3%A3o-de-c%C3%B3digo)
7. [Referências](https://github.com/fga-gpp-mds/2017.2-SiGI-Op_API/wiki/Plano-de-Gerenciamento-de-Configura%C3%A7%C3%A3o#7-refer%C3%AAncias)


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

# 4. Políticas de Versionamento

<p align="justify">
Serão mantidos 2 repositórios na organização `fga-gpp-mds` relativos a REST API e o front-end do projeto e outro na organização para manter a receita para a configuração do ambiente pelo Chef e outros arquivos de configuração relacionados. Abaixo será descrita e detalhada a política de commits e de branches que será adotada pelos integrantes:
</p>

# 4.1 Política de Commits

* <p align="justify">As mensagens do commit deverão ser em inglês iniciando com o verbo no infinitivo do que foi realizado
</p>
* <p align="justify">Commits oriundos de trabalhos em pareamento deverá ser feito por uma das pessoas que participou do pareamento indicando a outra pessoal que também trabalhou, deverá ser feito com o seguinte comando:
</p>
` $ GIT_COMMITTER_NAME='Jose Silva' GIT_COMMITTER_EMAIL='jose@dominio.com' git commit -m "..." `

* <p align="justify">Caso algum bug urgente seja necessário ser corrigido em alguma versão marcada por uma tag deverá ser realizado o `cherry-pick` do commit referenciando o hash do commit e depois disponibilizado diretamente na tag referente a última release.
</p>

E.g:

`$ git cherry-pick -x COMMITHASH`

`$ git pull origin v.x.x.x`

# 4.2 Política de branches, tags e versões

<p align="justify">
* Ao final de uma iteração será criada uma tag a partir da branch master, referenciando uma versão ou uma subversão.

* O nomeamento das tags será baseado no <a href="http://semver.org/lang/pt-BR/">Versionamento Semântico 2.0.0</a>, contendo o número da release, e o número da iteração da seguinte maneira: `v.x.x`

* A tag criada relacionada a última versão servirá como referência de baseline para o estado estável do projeto invés da branch master.

* Novas features são desenvolvidas a partir da branch master e devem ser mergidas nesta.

* As alterações referentes a bugs corrigidos devem ser mergidas na master, entrando em uma versão de produção somente ao final da iteração, quando uma tag nova será criada.
</p>

<p align = "center">
<img src="branches_tags.png" alt="Baseline graph">
</p>

# 5. Integração Contínua e Deploy Contínuo(CI/CD)

<p align="justify">
Como descrito na seção de ferramentas, o Travis CI será utilizada como ferramenta de Integração Contínua e de Deploy Contínuo para ambiente de produção hospedado no <a href="https://www.heroku.com/"> Heroku </a> .
</p>

<p align="justify">
Os testes contidos no CI no repositório da API contará com os testes unitários, verificação de folha de estilo e lint em geral. Já no repositório do front-end contará com os mesmos testes com a inclusão dos testes funcionais. A cada criação de uma nova tag referente a uma nova versão, o deploy será realizado de acordo com a tag mais recente.
</p>

# 6. Revisão de Código

<p align=justify>
Para as alterações serem mergidas, o último passo será a revisão de código por um integrante da equipe que não fez parte do desenvolvimento do que foi implementado, o GitHub será utilizado como ferramente de revisão de código o qual vai ocorrer a cada <i>pull request</i> criado por algum membro da equipe, este será reponsável por atribuir como revisor algum membro e o revisor se aprovar o que foi desenvolvido aprovará e somente depois da aprovação será habilitado a opção de mergir para a branch master, o que deverá ser feito pelo próprio revisor.
</p>

# 7. Referências

* ISO/IEC 25000 - Software engineering - Software product Quality Requirements and Evaluation (SQuaRE) - Guide to SQuaRE
* WERNER, T. P., Versionamento Semântico 2.0.0, Acessado em 23/08/2017 às 19:43 em <http://semver.org/lang/pt-BR/>
