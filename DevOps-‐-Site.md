# Detalhes de Implementação do Site SageMoney
## Configuração de Domínio (DNS)

[Registro.Br](https://registro.br/)

Para ter um domínio para o site foi feito o registro desse em [Registro.Br](https://registro.br/).

Outro ponto importante é que, como não é utilizado um provedor para o domínio, o DNS é configurado no próprio Registro.BR, sendo realizado da seguinte forma:

1. No menu principal (ao lado do nome do usuário), clicar em "Painel";
2. Em "Domínios", clicar no domínio criado para o site;
3. Na página que abre, acessar a área "DNS"

> [!WARNING]
> Se já estiver usando o DNS do "Registro.BR" irá aparecer o texto "Você está utilizando os servidores DNS do Registro.br", caso contrário será necessário alterar para utilizar.

4. Em "CONFIGURA ZONA DNS", adicionar os dados conforme abaixo

TIPO|NOME|DADOS
-|----------------|---------------
A|sagemoney.com.br|185.199.108.153
A|sagemoney.com.br|185.199.109.153
A|sagemoney.com.br|185.199.110.153
A|sagemoney.com.br|185.199.111.153

> [!NOTE]
> Esses endereços IP são os padrões do GitHub Pages.

> [!WARNING]
> Após a configuração acima pode demorar algumas horas para que o domínio esteja disponível, o tempo é indicado pelo Registro.BR.

## Hospedagem

[GitHub Pages](https://github.com/ronaldops06/sagemoney.github.io)

O site está hospedado no GitHub Pages, para isso foi criado o repositório "sagemoney.github.io". Esse repositório precisa ser público e as configurações devem seguir conforme abaixo:

1. No repositório, em "Settings", acessar a aba "Pages";
2. Na área "Build and deployment", no campo "Source", selecionar "Deploy from a branch";
3. Em "Branch" selecionar a branch a ser considerada no deploy, no caso foi selecionada "main" e o repositório onde o "index.html" principal está armazenado, sendo "/(root)" para o SageMoney;
4. Em "Custom domain" selecionar o domínio para o site, sendo informado o "sagemoney.com.br. 

> [!WARNING]
> Ao salvar a alteração do domínio, este é validado se está acessível e se não estiver não será possível salvar, por este motivo, ele precisa já estar configurado no provedor ou no Registro.Br;

Com estas configurações sempre que fizer um commit no repositório a alteração já é publicada no site, mas para monitorar a pipeline de implantação é possível em "Actions" do repositório.

## Indexação Google

[Google Search Console](https://search.google.com/search-console)

Para que o domínio apareça na pesquisa do google é necessário ter o arquivo de "sitemap"(xml), este arquivo pode ser gerado por alguns sites como [xml-sitemaps](https://www.xml-sitemaps.com/) ou [sitemap-generator](https://sitemap-generator.org/gen/4c1a18d6-7424-44b6-8f71-c85d4254deb6).

Processo de publicação do sitemap:

1. Após gerar o sitemap o arquivo deve ser colocado no repositório do site (deve estar disponível ao acessá-lo diretamente pelo site/navegador). Para o sagemoney foi colocado em "~/docs/sitemap.xml";
2. Em seguida deve ser informado no "Google Search Console" da seguinte maneira:

    2.1. No portal [Google Search Console](https://search.google.com/search-console) pesquisar pelo site;

    2.2. Em seguida, na aba "Indexação" e em "Sitemaps", adicionar o link para o arquivo sitemap gerado anteriormente;

## Monitoramento

[Google Analytics](https://analytics.google.com/analytics/web)

Para monitorar o acesso ao site deve-se gerar uma conta de monitoramento no Google Analytcs e configurar conforme o processo descrito pelo próprio Google Analytcs.

Se já tiver a conta configurada siga os seguintas passos:
1. Clique no ícone de engrenagem no canto inferior esquerdo (menu Adminstração);
2. Em "Configurações da propriedade > Coleta e modificação de dados" clique em "Fluxos de dados > Web";
3. Clicar no site criado, então será aberto uma modal com o ID de medição (Exemplo: G-XXXXXXXXXX). Esse ID deverá ser usado para configurar o monitoramento na página;
4. Na pagina a ser monitorada inserir o script dentro da tag <head> do HTML:

~~~html
<!-- Global site tag (gtag.js) - Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-XXXXXXXXXX');
</script>
~~~

> [!WARNING]
> Substitua G-XXXXXXXXXX pelo seu código real.
>
> O ID de medição não é secreto, mas evite expor em ambientes de teste se você for medir dados reais de produção.

> [!NOTE]
> Sempre insira esse script logo no início do <head> da sua página para capturar o máximo de interações.