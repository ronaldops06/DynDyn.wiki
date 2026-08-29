# DevOps - Back-End (API)
Configurações para implementação específicas do Back-End (API)

## Configuração de Domínio (DNS)

[Registro.Br](https://registro.br/)

Para ter um subdomínio para a API foi feito o registro desse em [Registro.Br](https://registro.br/), abaixo do domínio já existente sagemoney.com.br.

> [!WARNING]
> Antes das configurações a seguir já deverão ter sido feitas as configurações [Configuração de Domínio (DNS)](DevOps---Site#configuracao-de-dominio-dns) do site.

Como não é utilizado um provedor para o domínio, o DNS é configurado no próprio Registro.BR, sendo realizado da seguinte forma:

1. No menu principal (ao lado do nome do usuário), clicar em "Painel";
2. Em "Domínios", clicar no domínio criado para o site;
3. Na página que abre, acessar a área "DNS"
4. Em "CONFIGURA ZONA DNS", adicionar os dados conforme abaixo

TIPO|NOME|DADOS
-|----------------|---------------
A|api.sagemoney.com.br|<IP Público da instância EC2 (AWS)>

> [!NOTE]
> Substituir "IP Público da instância EC2 (AWS)" pelo IP da instância.

> [!WARNING]
> Após a configuração acima pode demorar alguns minutos ou até horas para que o domínio esteja disponível (geralmente é rápido).

## Serviço de E-mail

Para o envio de email doi utilizado a plataforma [Brevo](https://app.brevo.com/).

É configurado uma API na plataforma que deverá ser chamada para o envio do e-mail. Isso é feito seguindo os passos abaixo.

1. Acessar área de configurações: Na engrenhagem de configurações (no lado superior direito da tela);

2. Gerar chave da API: Em "SMTP & API" (menu esquerdo), aba "Chaves API e MCP" e no botão "Gere uma nova chave SMTP".

3. Configurar um rementente: Em "Remetentes, Domínios e IPs dedicados", aba "Domínio", clicar no botão "Adicionar um domínio". Essa etapa vai solicitar para registrar os domínios no RegistroBR, foi utilizado a opção para que ele faça automaticamente.

Após a configuração base utilizar a chave gerada no passo 2 e chamar a API do Brevo para envio do e-mail.

## Configurações no Servidor
Para publicar a aplicação será necessário instalar o "dotnet" para rodar a aplicação internamente através do Kestrel e o "Nginx" para realizar o proxy reverso, disponibilizando-a externamente.

### Dotnet
1. Realizar o download do sdk.
   ```
   wget https://download.visualstudio.microsoft.com/download/pr/6f4d628c-903a-4c54-8e78-584ac3fad3e9/35c386c099e48775ba50df7bb3dfd93a/aspnetcore-runtime-6.0.36-linux-x64.tar.gz
   ```

   > [!NOTE]
   > A versão deverá ser de acordo com a que foi utilizada com base para desenvolvimento da aplicação.

2. Descompactar e transferir para o diretório de instalação.
   ```
   tar -vzxf aspnetcore-runtime-6.0.36-linux-x64.tar.gz
   ```
   ```
   sudo mkdir /usr/lib/dotnet
   sudo mv dotnet /usr/lib/dotnet/dotnet
   sudo mv host /usr/lib/dotnet/host
   sudo mv shared /usr/lib/dotnet/shared
   ```
   
3. Instalar biblioteca.

   ```
   sudo apt update
   sudo apt install libicu-dev
   ```

### Serviço para a aplicação (dotnet)
Para rodar sua aplicação de forma automática no Linux (iniciar com o sistema, reiniciar se cair, etc.), você cria um serviço systemd.

1. Gerar o arquivo de configuração para o serviço.
   ```
   sudo nano /etc/systemd/system/sagemoney.service
   ```
   Colar o conteúdo:
   ~~~Bash
   [Unit]
   Description=Aplicação .NET
   After=network.target

   [Service]
   WorkingDirectory=/home/ubuntu/sagemoney
   ExecStart=/home/ubuntu/sagemoney/Application
   Restart=always
   RestartSec=10
   SyslogIdentifier=dotnet-sagemoney
   User=www-data
   Environment=ASPNETCORE_ENVIRONMENT=Production
   Environment=DATABASE=POSTGRES
   Environment=ASPNETCORE_URLS=http://localhost:5000
   Environment=DB_CONNECTION=Host=<host>;Username=<usuário banco>;Password=<senha banco>;D>Environment=Seconds=28800
   Environment=Issuer=ExemploIssuer
   Environment=Audience=ExemploAudience
   Environment=SMTP_USER=<Usuário SMTP>
   Environment=SMTP_PASS=<Senha SMTP>

   [Install]
   WantedBy=multi-user.target
   ~~~
   > [!NOTE]
   > Substituir as informações de acesso ao banco pelas informações reais de acesso.   

2. Executar os comandos para rodar a aplicação
   ```
   sudo systemctl daemon-reload
   sudo systemctl start sagemoney
   sudo systemctl enable sagemoney
   ```
   > [!NOTE]
   > Use logs para monitorar erros `journalctl -u sagemoney.service`.

### Nginx
1. Instalar usando o comando:
   ```
   sudo apt install nginx
   ```
2. Iniciar o serviço
   ```
   sudo systemctl start nginx
   ```
3. Liberar no firewall
   ```
   sudo ufw allow 'Nginx Full'
   ```

### Criar configuração do site para a aplicação .NET (Nginx)
1. Gerar arquivo de configuração
  ```
  sudo nano /etc/nginx/sites-available/sagemoney
  ```
  Incluir o conteúdo:
  ~~~Bash
   server {
      listen 80;
      listen [::]:80;
      server_name api.sagemoney.com.br;

      # Redireciona tudo no HTTP para HTTPS
      location / {
         return 301 https://$host$request_uri;
      }
   }

   server {
      listen 443 ssl http2;
      listen [::]:443 ssl http2;
      server_name api.sagemoney.com.br;

      # Certificados que o Certbot vai gerar:
      ssl_certificate /etc/letsencrypt/live/api.sagemoney.com.br/fullchain.pem;
      ssl_certificate_key /etc/letsencrypt/live/api.sagemoney.com.br/privkey.pem;

      # Configurações de segurança recomendadas
      include /etc/letsencrypt/options-ssl-nginx.conf;
      ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

      # Reverse Proxy para a API .NET rodando internamente
      location / {
         proxy_pass         http://127.0.0.1:5000;
         proxy_http_version 1.1;

         proxy_set_header   Host $host;
         proxy_set_header   X-Real-IP $remote_addr;
         proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
         proxy_set_header   X-Forwarded-Proto $scheme;
      }
   }
   ~~~

2. Crie o link simbólico
  ```
  sudo ln -s /etc/nginx/sites-available/sagemoney /etc/nginx/sites-enabled/
  ```
3. Teste se o Nginx está configurado corretamente
  ```
  sudo nginx -t
  ```
4. Se estiver tudo OK
  ```
  sudo systemctl reload nginx
  ```
### Configurar HTTPS (Let's Encrypt)
1. Instalar o programa Certbot para usar HTTPS
   ```
   sudo apt install certbot python3-certbot-nginx
   ```
2. Gerar e configurar certificado com o Nginx
   ```
   sudo certbot --nginx -d api.sagemoney.com.br
   ```
## Deploy Direto Manual (Obsoleto)
Um deploy direto é a publicação direto no servidor, sem a utilização de docker, docker swarm, kubernets, etc.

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
> O host para o servidor pode ter sido alterado, pois é alterado sempre que a instância do EC2 (AWS) é reiniciada, nesse caso deve-se pegar o novo acesso nas instâncias conforme descrito em [Conectar na Instância](DevOps-‐-AWS#conectar-na-instancia);

### Publicação no Servidor

Os arquivos transferidos devem ser colocados na pasta /home/ubuntu/sagemoney (~/sagemoney).

Após colocar os arquivos na pasta, deve-se executar os dois comando abaixo para reiniciar o serviço que roda a aplicação e o Nginx, respectivamente:

```
sudo systemctl daemon-reload

sudo systemctl restart sagemoney.service

sudo systemctl restart nginx
```

> [!NOTE]
> Para executar os comandos acima é necessário estar conectado no servidor via SSH, para isso use o seguinte comando:
>
> sudo ssh -i ~/.ssh/sagemoney-aws.pem ubuntu@ec2-54-232-38-161.sa-east-1.compute.amazonaws.com

## Deploy Direto Automatizado
A partir do dia 28/04/2025 todas os commits na pasta "./server_v2" do repositório irão disparar a pipeline que irá publicar as alterações na instância EC2 (AWS).

A configurações da pipeline podem ser encontradas no arquivo "./.github/workflows/deploy.yml".

Para acompanhar a execução da pipeline, erros e status, deve-se acessar a aba "Actions" do repositório no GitHub.

## Configuração do Servidor SMTP

É necessário um servidor SMTP para o envio de e-mails pelo back-end, estes são usados para configuração de cadastro de usuário ou recuperação de senha.
Para isso foi utilizao o [Brevo](https://account-app.brevo.com/).
~~Para isso foi utilizado o [Amazon SES Console](https://console.aws.amazon.com/ses).~~



# DevOps - Back-End (Worker)

## Configurações no Servidor

Para publicar a aplicação será necessário instalar o "dotnet" para rodar a aplicação internamente através do Kestrel.

### Dotnet
1. Realizar o download do sdk.
   ```
   wget https://builds.dotnet.microsoft.com/dotnet/aspnetcore/Runtime/8.0.20/aspnetcore-runtime-8.0.20-linux-x64.tar.gz
   ```

   > [!NOTE]
   > A versão deverá ser de acordo com a que foi utilizada com base para desenvolvimento da aplicação.

2. Descompactar e transferir para o diretório de instalação.
   ```
   tar -vzxf aspnetcore-runtime-8.0.20-linux-x64.tar.gz
   ```
   
   > [!WARNING]
   > Todos os caminhos abaixo são relativos, avalie cada caminho pois pode ser que não sejam necessários ou deverão sofrer uma leve alteração, a depenter, inclusive, da instalação feita em [Dotnet (API)](#dotnet).

   ```
   sudo mkdir /usr/lib/dotnet
   sudo mv dotnet /usr/lib/dotnet/dotnet
   sudo mv host /usr/lib/dotnet/host
   sudo mv shared /usr/lib/dotnet/shared
   ```

### Serviço para a aplicação (dotnet)
Para rodar sua aplicação de forma automática no Linux (iniciar com o sistema, reiniciar se cair, etc.), você cria um serviço systemd.

1. Gerar o arquivo de configuração para o serviço.
   ```
   sudo nano /etc/systemd/system/worker.service
   ```
   Colar o conteúdo:
   ~~~Bash
   [Unit]
   Description=Aplicação .NET
   After=network.target

   [Service]
   WorkingDirectory=/home/ubuntu/worker
   ExecStart=/home/ubuntu/worker/Worker.Service
   Restart=always
   RestartSec=10
   SyslogIdentifier=dotnet-worker
   User=www-data
   Environment=DOTNET_ENVIRONMENT=Production
   Environment=DB_CONNECTION=Host=<host>;Username=<usuário banco>;Password=<senha banco>;D>Environment=Seconds=28800
   Environment=GOOGLE_APPLICATION_CREDENTIALS="<Caminho para o arquivo de configuração da autenticação>"

   [Install]
   WantedBy=multi-user.target
   ~~~
   > [!NOTE]
   > Substituir as informações de acesso ao banco pelas informações reais de acesso.   

2. Executar os comandos para rodar a aplicação
   ```
   sudo systemctl daemon-reload
   sudo systemctl start worker
   sudo systemctl enable worker
   ```
   > [!NOTE]
   > Use logs para monitorar erros `journalctl -u worker.service`.
