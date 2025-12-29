# Help

O Help do aplicativo é escrito no formato markdown e é implementado no componente "Help" (em "src/components/Help"). Esse componente tem a prop "helpType" que é fundamental para que tudo funcione corretamente, nessa prop deve ser passado o nome do help, que na verdade é o nome do arquivo ".md" que será descrito a diante (sem extenção).

## Arquivo de help

Cada página, ou funcionalidade poderá ter um help, basta que seja gerado um arquivo com um nome adequado. Por exemplo, para o help das transações o arquivo irá se chamar "transaction.md".

Todos os arquivos de help deverão ser armazenados no diretório: "android/app/src/main/assets/help".