# Help

O Help do aplicativo é escrito no formato markdown e é implementado no componente "Help" (em "src/components/Help"). Esse componente tem a prop "helpType" que é fundamental para que tudo funcione corretamente, nessa prop deve ser passado o nome do help, que na verdade é o nome do arquivo ".md" que será descrito a diante (sem extenção).

## Arquivo de help

Cada página, ou funcionalidade poderá ter um help, basta que seja gerado um arquivo com um nome adequado. Por exemplo, para o help das transações o arquivo irá se chamar "transaction.md".

Todos os arquivos de help deverão ser armazenados no diretório: "android/app/src/main/assets/help".

# Balance

## Campos de balance (saldo)

- **Credit**: Tudo que entra desconsiderando transferência e salário
- **Debit**: Tudo que sai desconsiderando transferência e salário 
- **SalaryCredit**: Tudo que entra referente a salário
- **SalaryDebit**: Tudo que sai referente a salário
- **Inflow**: Tudo que entra, considerando salário, transferência e todo o resto
- **Outflow**: Tudo que sai, considerando salário, transferência e todo o resto
- **Value**: Quanto sobra, resultado do cálculo "Inflow - Outflow".

    Os saldos são calculados e armazenados por mês, nesse caso, pode ocorrer de meses ficarem negativos, por exemplo: conta Caixa, mês Abril, entrou 12000 e saiu 2000, acumulou um saldo de 10000; conta Caixa, mês Maio, acumulou entrou 1000 e saiu 3000, acumulou um saldo de -2000. Ao somar todos os meses restará um saldo de 8000, pois contará a soma de todos os meses.
    Cada conta tem somente seu respectivo saldo, não é somado o valor das contas filhas dela. A soma é feita somente no momento da consulta.