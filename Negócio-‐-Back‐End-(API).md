# Configurações
# Notificações
Será possível fazer as seguintes configurações de notificações:
- **Transações para o Dia**: Indica se irá receber notificações de transações com vencimento para o dia;

# Transações
## Geração de Recorrência
Será necessário que seja passada uma data base que será utilizada para saber o mês de referência, para onde as trasações recorrentes serão geradas.

Para geração das transações recorrentes são buscadas todas as operações que tiverem o campo "Recorrente" marcado e que tiverem ativas. Para cada operação e buscada a transação do mês anterior ao mês de referência com ela e sendo encontrada, é copiada para o mês referência.

No entanto, para que a transação seja copiada, não pode haver uma transação com a mesma operação no mês referência, se já houver apenas não será copiada.

As transações serão geradas com o campo "Consolidado" desmarcado, sendo necessário que o usuário altere para consolidado quando julgar necessário. Nesse caso, os saldos não sofrerão alteração.

> [!NOTE]
> Como são buscadas as trasações do mês anterior para serem usadas como base (copia) para geração das recorrências, é necessário que existam transações no mês
> anterior, caso contrário, nada será gerado. Outra questão é que mesmo que uma determinada operação seja recorrente, se não houver uma transação no mẽs anterior
> com ela, não será gerada a recorrência, isso porque são necessárias algumas informações para geração de uma transação como data e, principalmente, a conta.

## Geração de Parcelas
Será necessário que seja passada uma data base que será utilizada para saber o mês de referência, para onde as trasações recorrentes serão geradas.

Para a geração das transações de parcelas serão buscadas as transações do mês anterior ao mês de referência que tiverem parcelas em aberto, considerando os campos "Parcela" < "Total Parcelas". Se tiver, a transação será copiada para o mês referência incrementando a parcela.

Todas as transações de parcelas ficarão vinculadas a primeira transação ("Parcela" = 1).

As transações serão geradas com o campo "Consolidado" desmarcado, sendo necessário que o usuário altere para consolidado quando julgar necessário. Nesse caso, os saldos não sofrerão alteração.
