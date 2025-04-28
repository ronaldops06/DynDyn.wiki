# DevOps - Back-End (API)
Configurações para implementação específicas do Back-End (API)

## Configurações no Servidor

## Deploy Direto

### Gerar Build

Na raiz do repositório executar o comando abaixo:

```
dotnet publish server_v2/src/Api.Application/Application.csproj -c Release -r linux-x64 --self-contained true -o publicacao/
```

Este comando irá gerar os arquivos que precisam ser hospedados, eles estarão na pasta "publicacao", esta pasta deve ser zipada para ser enviada ao servidor (pode ser enviado somente o arquivo principal "Application").

### Transferir para o Servidor

Copiar o arquivo para o servidor usando o comando abaixo:

```
sudo scp -i ~/.ssh/sagemoney-aws.pem publicacao.zip ubuntu@ec2-54-232-38-161.sa-east-1.compute.amazonaws.com:/home/ubuntu
```
> [!WARNING]
> Este comando realiza a cópia via SSH usando a chave pública para autenticação, dessa forma, a chave precisa ter sido gerada e precisa estar na pasta correta.

> [!WARNING]
> O host para o servidor pode ter sido alterado, pois é alterado sempre que a instância do EC2 (AWS) é reiniciada, nesse caso deve-se pegar o novo acesso nas instâncias conforme descrito em [Conectar na Instância](DevOps-‐-AWS/#conectar-na-instancia);

### Publicação no Servidor

Os arquivos transferidos devem ser colocados na pasta /home/ubuntu/sagemoney (~/sagemoney).

Após colocar os arquivos na pasta, deve-se executar os dois comando abaixo para reiniciar o serviço que roda a aplicação e o Nginx, respectivamente:

```
sudo systemctl restart sagemoney.service

sudo systemctl restart nginx
```

> [!NOTE]
> Para executar os comandos acima é necessário estar conectado no servidor via SSH, para isso use o seguinte comando:
>
> sudo ssh -i ~/.ssh/sagemoney-aws.pem ubuntu@ec2-54-232-38-161.sa-east-1.compute.amazonaws.com