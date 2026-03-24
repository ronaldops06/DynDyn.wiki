# Configuração do banco de dados

O banco utilizado atualmente é o Supabase.

## Informações de conexão

**Engine**: django.db.backends.postgresql_psycopg2
**Name**: postgres
**User**': postgres.ldmjuumtcoaslaenmasw
**Password**: !4JVFrejvHKNZyz
**Host**: aws-0-sa-east-1.pooler.supabase.com
**Port**: 5432
**Connection String**: Host=aws-0-sa-east-1.pooler.supabase.com;Username=postgres.ldmjuumtcoaslaenmasw;Password=!4JVFrejvHKNZyz;Database=postgres

## Supabase CLI

Para realizar algumas operações como backup é utilizado o supabase CLI.

### Instalação

1. Baixar o arquivo de instalação de https://github.com/supabase/cli/releases
2. Executar o comando de instalação:
> sudo dpkg -i <...>.deb

## Backup

Para realizar o backup é utilizado o [Supabase CLI](#supabase-cli).

### Extrair Backup

> supabase db dump --db-url [CONNECTION_STRING] -f roles.sql --role-only
> supabase db dump --db-url [CONNECTION_STRING] -f schema.sql
> supabase db dump --db-url [CONNECTION_STRING] -f data.sql --use-copy --data-only

### Restaurar Backup

supabase db dump --db-url Host=aws-0-sa-east-1.pooler.supabase.com;Username=postgres.ldmjuumtcoaslaenmasw;Password=!4JVFrejvHKNZyz;Database=postgres -f roles.sql --role-only
