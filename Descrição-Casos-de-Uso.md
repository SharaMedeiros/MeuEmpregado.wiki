![](https://github.com/SharaMedeiros/MeuEmpregado/blob/master/MeuEmpregado/img/DER.png)

![](https://github.com/SharaMedeiros/MeuEmpregado/blob/master/MeuEmpregado/img/DC.png)

![](https://github.com/SharaMedeiros/MeuEmpregado/blob/master/MeuEmpregado/img/Diagrama%20de%20Casos%20de%20Uso.jpg)

## Especificação: Listar Salário Mínimo.
### Atores: Empreendedor.
### Pré-Condições: Ter o salário cadastrado no sistema.
### Fluxo Principal:
#### 1 – O usuário seleciona a opção listar salário.
#### 2 – O sistema apresenta a lista com os salários que foram cadastrados.
#### 3 – O usuário consulta a listagem com as informações.
#### Fluxo Alternativo: Salário atual não cadastrado.
#### a)	O usuário seleciona a opção de cadastrar um novo salário mínimo.
#### b)	O sistema apresenta a tela com os campos que devem ser preenchidos, salário e data de início da vigência.
#### c)	O usuário clica em salvar.
#### d)	O sistema preenche a data final da vigência do penúltimo salário cadastrado, deixando somente o último salário sem a data final da vigência preenchida.
#### e)	O sistema salva as informações preenchidas pelo usuário.
#### Validações e Restrições: Deve ser observado o período de vigência dos salários cadastrados para que não haja problema no momento da emissão do DAS para o cálculo do INSS. É necessário que o governo tenha divulgado o novo salário mínimo vigente para que o mesmo possa ser cadastrado no sistema. O valor em si do salário mínimo não poderá ser editado após ser cadastrado para evitar problemas no cálculo do valor do INSS que será apresentado no DAS.

![](https://github.com/SharaMedeiros/MeuEmpregado/blob/master/MeuEmpregado/img/Tela%20Listar%20Sal%C3%A1rios.png)

![](https://github.com/SharaMedeiros/MeuEmpregado/blob/master/MeuEmpregado/img/Tela%20Cadastrar%20Sal%C3%A1rio.png)

## Especificação: Listar Guia de Imposto.
### Atores: Empreendedor.
### Pré-Condições: A guia que se deseja visualizar deverá já estar emitida.
### Fluxo Principal: 
#### 1 – O usuário seleciona a opção visualizar guias emitidas.
#### 2 – O sistema apresenta a tela com os períodos em que houve emissão de guia.
#### 3 – O usuário visualiza o valor da guia assim como os valores de multa e juros caso existam.
### Fluxo Alternativo: Guia não emitida, após fechada a apuração do mês.
#### a)	O usuário seleciona a opção emitir guia de imposto.
#### b)	O sistema apresenta a tela com os períodos para emissão da guia.
#### c)	O usuário seleciona a opção “Prestador de Serviço” ou “Venda de Mercadorias”, para que seja calculado o valor do ISS ou do ICMS no DAS que será emitida.
#### d)	O usuário clica em emitir.
#### e)	O sistema emite a guia para pagamento do DAS.
#### Validações e Restrições: O usuário deve selecionar uma das opções “Prestador de Serviço” ou “Venda de Mercadorias” para que o DAS possa ser emitido, caso não seja selecionada uma das opções o sistema deverá apresentar uma mensagem de aviso que é necessário selecionar uma das opções. Para os meses em que não houver guia emitida os campos de valor apareceram em branco.

![](https://github.com/SharaMedeiros/MeuEmpregado/blob/master/MeuEmpregado/img/Tela%20Listar%20Guias%20de%20Impostos.png)

![](https://github.com/SharaMedeiros/MeuEmpregado/blob/master/MeuEmpregado/img/DAS.png)
