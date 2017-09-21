# Especificação dos Casos de Teste

## Histórico de Revisões
|Data|Versão|Descrição|Autor|
|:-:|:-:|:-:|:-:|
|21/09/2017|0.1|Criação do documento|Andrew Lucas|
|21/09/2017|0.2|Casos de Teste do UC01|Andrew Lucas|


# UC 01 - Manter IPa
## TC 01 - Cadastrar IPa com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a IPa foi cadastrada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção IPas, selecionar a opção cadastrar nova IPa, e prencher os campos requeridos de forma válida.|
|**Pós-Condição**|A IPa cadastrada deve ser mostrada na lista de IPa's cadastradas.|
|**Dados Necessários**|Nome da IPa, Tipo, Data de Inclusão, Data de Saída|
|||
## TC 02 -Falha ao cadastrar IPa
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível cadastrar IPa.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção IPas, selecionar a opção cadastrar nova IPa, e prencher os campos requeridos de forma inválida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de cadastro de IPa.|
|**Dados Necessários**|Nome da IPa, Tipo, Data de Inclusão, Data de Saída|
|||
## TC 03 - Editar IPa com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a IPa foi editada corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção IPas, selecionar a opção editar IPa, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|A IPa editada deve ser mostrada na lista de IPa's cadastradas com os novos dados atualizados.|
|**Dados Necessários**|Nome da IPa, Tipo, Data de Inclusão, Data de Saída|
|||
## TC 04 -Falha ao editar IPa
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível editar IPa.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção IPas, selecionar a opção editar IPa, e alterar os campos requeridos de forma válida.|
|**Pós-Condição**|O sistema indicará o(s) campo(s) inválido(s), mantendo o técnico na tela de edição de IPa.|
|**Dados Necessários**|Nome da IPa, Tipo, Data de Inclusão, Data de Saída|
|||
## TC 05 - Excluir IPa com sucesso  
|||
|:-|:-|
|**Descrição**|Este caso verificará se a IPa foi excluída corretamente.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção IPas, selecionar a opção excluir IPa, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a exclusão, e a IPa excluída, não será exibida na lista de IPa's|
|**Dados Necessários**|ID|
|||
## TC 06 -Falha ao excluir IPa
|||
|:-|:-|
|**Descrição**|Este caso verificará se não foi possível excluir IPa.|
|**Pré-Condição**|O técnico deve estar logado no sistema, selecionar a opção IPas, selecionar a opção excluir IPa, e confirmar a exclusão.|
|**Pós-Condição**|O sistema informará a falha ao exluir, e a IPa, será exibida na lista de IPa's|
|**Dados Necessários**|ID|
|||
