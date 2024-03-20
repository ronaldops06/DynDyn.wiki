# Ciclo de Codificação
A implementação de cada domínio segue o ciclo descrito a seguir, tendo como base o conceito DDD para implementação.

## Api.Data.Test
Incluir a pasta do domínio, caso não exista, e as classes "DominioCrudComplete" e "DominioExecuteGetAll".

> [!Atenção]
> Nesse momento o código não irá compilar pois não há implementação para as classes instanciadas.

## Api.Domain
### Entities
Incluir a classe "DominioEntity" com os respectivos campos para esse domínio.

### Repository
Incluir a interface "IDominioRepository", com os método específicos (que não existem na base).

## Api.Data
### Mapping
Incluir a classe "DominioMap" com os respectivos campos para esse domínio.

### Context
Na classe já existente "SomniaContext", incluir os mapeamentos criados anteriormente.

### Repository
Incluir a classe "DominioRepository" estendendo a classe "BaseRepository" e implementando a interface "IAccountRepository".

