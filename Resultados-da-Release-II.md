**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
13/12/2017 | 0.1      | Criação do documento | Guilherme Sant'Ana, Gustavo Lopes

1.[Indicadores de Qualidade do Processo](#1-indicadores-de-qualidade-do-processo)  
2.[Indicadores de Qualidade do Código](#2-indicadores-de-qualidade-do-código)  
3.[EVM](#3-evm)  
# 1. Indicadores de Qualidade do Processo

## 1.1. Burndown
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-SiGI-Op_API/R2/burndown.png)

## 1.2. Velocity
![](https://i.imgur.com/13Fq7QD.png)
 
## 1.3 Quadro de conhecimentos

### 1.3.1. Antes 
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-SiGI-Op_API/R2/ConhecimentoAntes.png)  
## 1.3.2. Depois  
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-SiGI-Op_API/R2/ConhecimentosDepois.png)

# 2. Indicadores de Qualidade do Código

Foi utilizado o Pylint como ferramenta de análise estática para gerar métricas na API, pelos motivos apresentados nos resultados das sprints anteriores não consideramos métricas para o front-end, visto que de acordo com a ferramenta utilizada não estávamos gerando ofensa.

![Pylint - API](http://i67.tinypic.com/1pcpea.png)

Em relação a cobertura de testes final, os seguintes links mostram os resultados de front-end e back-end respectivamente.

* [Front-end](https://coveralls.io/github/fga-gpp-mds/2017.2-SiGI-Op?branch=master)

* [Back-end](https://coveralls.io/github/fga-gpp-mds/2017.2-SiGI-Op_API?branch=master)

# 3. EVM
Para a utilização da EVM em metodologias ágeis, foram necessárias algumas mudanças da EVM comumente utilizada em modelos tradicionais. Como por exemplo, o cálculo de esforço é dado pelos pontos das User Stories realizadas e não das horas trabalhadas.
## 3.1. Avaliação da EVM
* É possível observar no gráfico 3.3.1 referente a **Valor planejado x Valor agregado**, que o Real Acumulado e o Planejado Acumulado possui o mesmo valor durante toda a Release, pelo motivo de que o cálculo é feito a partir do valor da sprint e não dos pontos planejados. Logo é fácil observar que a linha do valor agregado difere da linha do valor planejado, pois esse fenômeno se dá pelo fato da equipe sempre estar com pendências ao término das sprints, de forma que a linha do valor agregado nunca acompanhasse o valor planejado.

* Também é possível observar no gráfico 3.3.2 referente a **Variação de Custo x Variação de Prazo**, que os valores permanecem os mesmos entre as duas variações, pois a Variação de Custo é baseado na diferença entre o Valor Agregado e o Custo Real, e a Variação de Prazo é a diferença entre o Valor Agregado e o Valor Planejado, e como mencionado no tópico acima que o Valor Real se mantém o mesmo que o Valor Planejado, logo a Variação de Custo e de Prazo se mantém juntas. Quando o valor da Variação de Custo está acima de 1.0, isso significa que estamos em lucro no projeto, caso esteja abaixo de 1.0, significa que estamos com déficit, e quando se mantém em 0, significa que estamos de acordo com o planejado. De forma análoga, funciona para a Variação de Prazo. Sobre os resultados, percebe-se que nunca conseguimos entregar tudo o que foi planejado.

* O gráfico 3.3.3 referente a **Índice de desempenho de custo x Índice de desempenho de prazo**, temos que o valor do índice de desempenho de custo é dado pela razão entre o Valor Agregado e o Custo Real, e o índice de desempenho de prazo é dado pela razão entre o Valor Agregado e o Valor Planejado. Logo os valores dos índices são iguais, seguindo a mesma lógica da explicação acima. Sobre os resultados, infere-se que sempre ficou abaixo de 1.0, pelo motivo do valor agregado nunca ter chegado a se igualar ao valor real/planejado na Release.

Segue o link da planilha da nossa EVM. [Planilha EVM](https://docs.google.com/spreadsheets/d/1gjzykNxqi5S75q4eewDU6kRN9geKU_RvEmsApyqXnDA/edit#gid=540697333)

## 3.2. Dados das Iterações  
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-SiGI-Op_API/R2/EVM/dados1evm.png)
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-SiGI-Op_API/R2/EVM/dados2evm.png)
## 3.3. Gráficos  
### 3.3.1. Valor Planejado x Custo Real X Valor Agregado  
![](https://raw.githubusercontent.com/wiki/fga-gpp-mds/2017.2-SiGI-Op_API/R2/EVM/pvacev.png)
### 3.3.2. Variação de Custo x Variação de Prazo  
![](https://i.imgur.com/Bat3gAJ.png)
### 3.3.3. Índice de desempenho de custo x Índice de desempenho de prazo  
![](https://i.imgur.com/s6cn0Ur.png)
 