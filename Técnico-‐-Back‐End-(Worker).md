# **Worker**
O Worker é um serviço que roda em segundo plano, totalmente separado e idependente da API principal. Suas atribuições são executar verificações periódicas a fim de limpar a base, validar pendência e notificar o usuário além da própria notificação.

Inicialmente o projeto de Worker.Service está dentro da solução "Api" e compartilha dos domínios do projeto Api.Domain, no entanto, como dito anteriormente, pode ser totalmente separado em inclusive em um servidor diferente. Caso queira removê-lo totalmente da solução "Api", base retirar as referências para o projeto de domínio, duplicando todos as classes dentro do próprio Worker.

Esse projeto utiliza o pacote "Hangfire.AspNetCore" para gerenciar todo os serviços, este pacote traz algumas facilidades na implementação bem como uma maior flexibilidade quanto ao gerenciamento das tarefas, como o controle total da recorrência. Com este pacote, são geradas algumas tabelas no banco de dados onde é possível acompanhar a geração das tarefas (jobs), sendo a principal: hangfire.hash.

Para que o cada serviço do Worker sejam de fato executados, é necessário seguir a seguinte estrutura:

:open_file_folder: Data

    :open_file_folder: Repository

            ImplementacaoRepository -(implements)-> IImplementacaoRepository

    :open_file_folder: Interfaces

        IWorkerTask.cs
        IImplementacaoService.cs
        IImplementacaoRepository.cs

    :open_file_folder: Services

        ImplementacaoService.cs -(implements)-> IImplementacaoService

    :open_file_folder: Worker
        
        BaseWorker -(implements)-> IWorkerTask
            
        ImplementacaoWorker.cs -(extends)-> BaseWorker

Na classe base Program.cs, deve-se realizar a chamada do método RecurringJob.AddOrUpdate com o generics para a task (ImplementacaoWorkerTask), um nome específico para a tarefa, o método da task a ser executado e a configuração da recorrência/tempo.

> [!NOTE]
> O que é chamado de "Implementacao" é a regra de negócio do Worker, por exemplo, para o serviço de notificações o nome ficaria NotificationWorker, INotificationService e assim por diante.

## Notificações

Para as notificações é realizado a busca na entidade "Notification" de todas que tiverem o campo "Sent" igual a false, para cada uma encontrada será enviada a notificação, com a mensagem sendo a do campo "Message" e o dispositivo a receber do campo "DeviceToken".

## Transações

Serão geradas as notificações das transações que estiverem pendentes (não consolidadas) de acordo com as configurações de notificação do usuário. Para isso, serão buscados da entidade "Device" todos os ativos e que tiverem algum tipo de notificação ativa. Após isso, serão buscadas da entidade "Transaction" todos as transações com o campo "Consolidated" igual a false e com o campo "DataCriacao" condizente com as configurações de notificação. Os dados das transações encontradas serão incluído na entidade "Notification" com a devida formatação.

>[!NOTE]
> Esse serviço somente gera as notificações, mas não envia de fato. A responsabilidade de envio permanece com o serviço [Notificações](#notificações).
