# Ciclo de Codificação
A implementação de cada domínio segue o ciclo descrito a seguir, tendo como base o conceito DDD para implementação.

## Ciclo 01: Camada Data
### Api.Data.Test
Incluir a pasta do domínio, caso não exista, e as classes "DominioCrudComplete" e "DominioExecuteGetAll".

> [!Atenção]
> Nesse momento o código não irá compilar pois não há implementação para as classes instanciadas.

### Api.Domain
#### Entities
Incluir a classe "DominioEntity" com os respectivos campos para esse domínio.

#### Repository
Incluir a interface "IDominioRepository", com os método específicos (que não existem na base).

### Api.Data
#### Mapping
Incluir a classe "DominioMap" com os respectivos campos para esse domínio.

#### Context
Na classe já existente "SomniaContext", incluir os mapeamentos criados anteriormente.

#### Repository
Incluir a classe "DominioRepository" estendendo a classe "BaseRepository" e implementando a interface "IAccountRepository".

### Api.CrossCutting
#### DependencyInjection
Na classe já existente "ConfigureRepository" incluir a injeção de dependência para a interface e classe criada anteriormente.

## Ciclo 02: Camada Service
### Api.Service.Test
#### AutoMapper
Incluir a classe para teste de mapeamento dos objetos do respectivo domínio, estendendo "BaseTestService". Nessa etapa terá os mapeamentos da camada de services (Model) para data (Entity) e vice-versa.

#### Pasta do Domínio
Incluir a pasta para o domínio a ser implementado.

Na pasta criada, incluir a classe base "DominioTest" estendendo "BaseTestService" e estendendo ela nas demais classes: "WhenExecuteCreate", "WhenExecuteUpdate", "WhenExecuteGet" e "WhenExecuteDelete".

> [!Atenção]
> Nesse momento o código não irá compilar pois não há implementação para as classes instanciadas.

### Api.Domain
#### Models
Incluir a classe de modelo para o domínio com o padrão "DominioModel", estendendo "BaseModel".

#### Interfaces.Services
Criar a interface com os métodos específicos do domínio em questão, com o nome "IDominioService", estendendo a interface base "IService" (se utilizar os mesmo métodos).

### Api.CrossCutting
#### Mappings
Na classe já existente "EntityToModelProfile", incluir o mapeamento do Model para Entity para o respectivo domínio.

### Api.Service
#### Services
Incluir a classe para o domínio "DominioService" implementando a interface "IDominioService", criada anteriormente

### Api.CrossCutting
#### DependencyInjection
Na classe já existente "ConfigureService" incluir a injeção de dependência para a interface e classe criada anteriormente.

## Ciclo 03: Camada Application
### Api.Application.Test
#### AutoMapper
Incluir a classe para teste de mapeamento dos objetos do respectivo domínio, estendendo "BaseTestApplication". Nessa etapa terá os mapeamentos da camada de application (Dto) para services (Model) e vice-versa.

#### Pasta do Domínio
Incluir a pasta para o domínio a ser implementado.

Na pasta criada, incluir a classe "BaseTestDominio", estendendo "BaseTestApplication", e com a implementação dos objetos necessários para os testes.

Ainda na pasta, incluir pastas com as respectivas classes conforme abaixo (todas as classes devem estender "BaseTestDominio"):
* WhenRequestCreate
    * ReturnBadRequest
    * ReturnCreated
* WhenRequestUpdate
    * ReturnBadRequest
    * ReturnDeleted
* WhenRequestGet
    * ReturnBadRequest
    * ReturnGet
* WhenRequestGetAll
    * ReturnBadRequest
    * ReturnGetAll
* WhenRequestDelete
    * ReturnBadRequest
    * ReturnUpdated

> [!Atenção]
> Nesse momento o código não irá compilar pois não há implementação para as classes instanciadas.

### Api.Domain
#### Dtos
Incluir a pasta para o domínio e as classes (dto) de request e response para o domínio, com o padrão "DominioRequestDto" e "DominioResponseDto", estendendo "BaseDto".

### Api.CrossCutting
#### Mappings
Na classe já existente "DtoToModelProfile", incluir o mapeamento do Dto para Model para o respectivo domínio.

### Api.Application
#### V1.Controllers
Incluir a controller para gerenciamento das requisições, com o padrão "DominioController" estendendo de "ControllerBase".

## Ciclo 04: Todas as camadas (Teste de Integração)
### Api.Integration.Test
#### Pasta do Domínio

Incluir a pasta para o domínio a ser implementado.

Na pasta criada, incluir a classe "BaseTestDominio", estendendo "BaseIntegration", e com a implementação dos objetos necessários para os testes.

Incluir a classe "WhenRequestDominio" estendendo "BaseTestDominio" e implementando todos os testes de integração necessários.

# Deploy

## Gerar Build

Na raiz do repositório executar o comando abaixo:

```
dotnet publish server_v2/src/Api.Application/Application.csproj -c Release -r linux-x64 --self-contained true -o publicacao/
```

Este comando irá gerar os arquivos que precisam ser hospedados, eles estarão na pasta "publicacao", esta pasta deve ser zipada para ser enviada ao servidor (pode ser enviado somente o arquivo principal "Application").

## Transferir para o Servidor

Copiar o arquivo para o servidor usando o comando abaixo:

```
sudo scp -i ~/.ssh/sagemoney-aws.pem publicacao.zip ubuntu@ec2-54-232-38-161.sa-east-1.compute.amazonaws.com:/home/ubuntu
```
> [!WARNING]
> Este comando realiza a cópia via SSH usando a chave pública para autenticação, dessa forma, a chave precisa ter sido gerada e precisa estar na pasta correta.

## Publicação no Servidor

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