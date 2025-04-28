# Configuração Back-end AWS
O Back-end está publicado no EC2 da AWS, atualmente em uma instância e instalado de forma direta.

## Gerenciamento de Orçamento e Custos
Para evitar que haja custos imprevistos é possível criar um orçamento, assim sempre que o custo total do mês chegar a um percentual determinado do orçamento, será enviado um e-mail alertando.

Para isso realize a seguinte configuração:
1. Acesse o AWS Budgets
[Entre no console da AWS](https://console.aws.amazon.com/billing/home#/budgets) (Se for a primeira vez, talvez peça para ativar o serviço).

2. Clique em "Create budget" (Criar orçamento)
3. Escolha o tipo de orçamento:

   Marque a opção "Personalizar (avançado)" e em seguida uma das opções abaixo:
   
   * Cost budget (Orçamento de custo) → Mais comum (baseado em valor de dinheiro: R$ ou US$).
   * Usage budget → Baseado em consumo de recursos (ex.: GB, horas de instância).
   * Reservation budget → Baseado em reservas.
   * Savings Plans budget → Baseado em planos de economia.

   > [!NOTE]
   > Para controlar gastos normais, escolha Cost Budget.

4. Configure os detalhes: 
   
   * **Nome do orçamento**: ex.: Orçamento Mensal SageMoney
   * **Period**: mensal, trimestral, anual
   * **Budgeted amount**: quanto você quer gastar (ex.: R$ 30,00)

   > [!NOTE]
   > Se quiser que ele renove automaticamente todo mês, escolha Recurring budget.

5. Defina as condições de alerta (optional, mas recomendado):

   * **Alerta de 80%**: ser notificado quando atingir 80% do orçamento
   * **Alerta de 100%**: ser notificado ao atingir ou ultrapassar o orçamento
  
   > [!NOTE]
   > Você pode configurar e-mail(s) para receber essas notificações.

6. Finalize e crie o orçamento. Revise as configurações e clique em "Create Budget".

> [!WARNING]
> AWS Budgets é gratuito até 2 orçamentos ativos. Se criar mais de 2, a AWS pode cobrar uma pequena taxa (centavos por orçamento adicional).


## Configuração de Conexão SSH
Configuração de chaves para acesso às instâncias por ssh.

> [!WARNING]
> Para que as chaves já existentes apareçam e para que as novas chaves sejam configuradas corretamente, a área deve estar configurada com "América do Sul (São Paulo)" (Canto superior direito, ao lado do nome do usuário).

1. Em "EC2 > Rede e segurança > [Pares de chaves](https://sa-east-1.console.aws.amazon.com/ec2/home?region=sa-east-1#KeyPairs:)", clique em "Criar par de chaves";
2. Informar os campos conforme segue:

   * **Nome**: Definir o nome para o par de chaves;
   * **Tipo de par de chaves**: RSA
   * **Formato de arquivo de chave privada**: ".pem"

3. Clicar em "Criar par de chaves".

> [!NOTE]
> Após gerar a chave será feito download automaticamente da chave gerada, essa chave deve ser armazenada na máquina local para conexões futuras.

## Geração da Primeira Instância
A instância deve ser gerada em [Instância EC2](https://sa-east-1.console.aws.amazon.com/ec2/home?region=sa-east-1#Instances:), seguindo o padrão de geração apenas alterando as seguintes propriedades:

1. Em "Par de chaves (login)", no campo "Nome do par de chaves", selecionar o par de chaves criados no item [Configuração de Conexão SSH](#configuracao-de-conexao-ssh)
2. Na área "Detalhes avançados":
   
   2.1. Em "Recuperação automática de instância" selecionar "Padrão";
   
   2.2. Em "Interromper - Comportamento de hibernação" selecionar "Desabilitado";
   
   2.3. Em "Proteção contra encerramento" selecionar "Desabilitado";
   
   2.4. Em "Interromper proteção" selecionar "Desabilitado";
   
   2.5. Em "Opção de compra", marcar "Instâncias spot", clicar no link "Personalizar opções de instância spot" e em seguida marcar a opção "Definir seu preço máximo (por instância/hora)" e no campo que é habilitado definir o valor, algo como "$ 0.006". No campo "Tipo de requisição" selecionar "Uma vez".

   > [!NOTE]
   > O restantes dos campos dessa área devem ser mantidos conforme o padrão (não alterar);

## Gerar Imagem de Instância
Para facilitar a criação de novas instâncias foi gerado uma imagem com base em uma instância existente, assim, sempre que uma nova instância for criada com base nessa imagem já irá com as configurações e dados presentes nela.
Para criar uma imagem siga os passos a seguir:
1. Selecione a instância a ter a imagem gerada;
2. Clique em "Ações" e na modal que abre clique em "Imagem e modelos", em seguida em "Criar imagem";
3. Na tela que abre, informe um nome para a imagem e clique em "Criar imagem".

Após esses passos a imagem estará criada e será possível acessá-la em "Imagens > AMIs" (menu esquerdo do portal).

## Gerar Instância a Partir de Imagem
Para gerar uma instância com base na [Imagem](#gerar-imagem-de-instancia) siga os passos abaixo:
1. Em "Imagens > AMIs" (menu esquerdo do portal), selecione a imagem a ser utilizada;
2. Clique em "Executar instância na AMI";
3. Informe um nome para a instância e verifique se todos os campos estão conforme a mesma documentação descrita em [Geração da Primeira Instância](#geracao-da-primeira-instancia).

## Conectar na Instância
1. Em "EC2 > [Instância EC2](https://sa-east-1.console.aws.amazon.com/ec2/home?region=sa-east-1#Instances:)", selecionar a instância a ser conectada e clicar em "Conectar";
2. Clicar na aba "Cliente SSH" e seguir os passos descritos na página.

> [!NOTE]
> Para que o acesso não dê "Permission denied" deve-se informar o caminho da chave ssh gerada em [Configuração de Conexão SSH](#configuracao-de-conexao-ssh).
>
> Também é possível que seja sugerido para usar o usuário "root", mas esse geralmente não tem permissão de acesso, nesse caso é só substituí-lo pelo usuário "ubuntu".