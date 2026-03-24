# Saldos
## Cálculos dos Saldos
Os cálculos de saldo são realizados pelo APP (front-end) e assim como o registro da trasação, o saldo é enviado à API para persistência.

Os saldos são calculados automaticamente sempre que uma trasação é incluída já com o campo "Consolidado" marcado ou quando uma transação é alterada, considerando os seguintes casos:

- Quando a transação é alterada e o campo "Consolidado" passou a ser marcado, é aplicado ao saldo o valor da transação, sendo somado se for uma receita ou subtraído se for uma despesa;

- Quando a transação é alterada e o campo "Consolidado" passou a ser desmarcado, é removido do saldo o valor da transação, sendo subtraido se for uma receita ou somado se for uma despesa.