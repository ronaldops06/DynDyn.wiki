# DevOps - Front-End (APP)
Configurações para implantação do Front-End (APP)

## Gerar o Arquivo (APK) para Publicação

### Configurações Iniciais (Primeira Publicação)

A Play Store exige que o app seja assinado digitalmente. Gerar uma keystore para assinatura:

```
keytool -genkeypair -v -keystore nome-do-arquivo.keystore -alias nome-do-alias -keyalg RSA -keysize 2048 -validity 10000
```

Usar esse caminho padrão para salvar:
```
…/android/app
```

No arquivo “android/app/build.gradle”, adicione o código abaixo dentro de “android”:
```
signingConfigs {
    release {
        if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
            storeFile file(MYAPP_UPLOAD_STORE_FILE)
            storePassword MYAPP_UPLOAD_STORE_PASSWORD
            keyAlias MYAPP_UPLOAD_KEY_ALIAS
            keyPassword MYAPP_UPLOAD_KEY_PASSWORD
        }
    }
}
```

E depois associe o código abaixo ao “buildTypes.release” do mesmo arquivo anterior:
```
buildTypes {
    release {
        signingConfig signingConfigs.release
        shrinkResources true
        minifyEnabled true
        proguardFiles getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro"
    }
}
```

Em .../android, criar um arquivo chamado “gradle.properties” (ou edite o existente) e adicionar o código abaixo:
```
MYAPP_UPLOAD_STORE_FILE=sagemony.keystore
MYAPP_UPLOAD_STORE_PASSWORD=fortaleza
MYAPP_UPLOAD_KEY_ALIAS=sagemoney
MYAPP_UPLOAD_KEY_PASSWORD=fortaleza
```
### Configuração e Geração do APK

Para cada nova versão publicada na loja é necessário incrementar as propriedades "versionCode" e "versionName" no arquivo "build.gradle"

- Arquivo: .../android/app/build.gradle
- Local: android > defaultConfig

Gerar o arquivo (APK):
```
cd android
./gradlew assembleRelease
```

ou, para gerar “.aab” (recomendado pela google):
```
./gradlew bundleRelease
```
> [!NOTE]
> Para a segunda opção estará disponível em (para o primeiro caso substitua "bundle" por "apk"): 
> …/android/app/build/outputs/bundle/release

## Publicação na Loja

### Acesso

Acessar a conta "sagemoney.company@gmail.com" no portal [Google Play Console](https://play.google.com/console/u/0/signup) e em seguida a conta de desenvolvedor "SageMoney".

Na página inicial, clicar no aplicativo "SageMoney".

### Alteração da Versão (Teste)

1. Na tela da console do aplicativo, no menu lateral (lado esquerdo da tela), no grupo "Testar e lançar", acessar o módulo "Pesquisador de pacotes de apps";
2. Na tela que abre, no canto superior direito, clicar em "Fazer upload de nova versão";
3. Em seguida, selecionar o arquivo gerado em [Configuração e Geração do APK](#configuração-e-geração-do-apk);
4. Ainda no grupo "Testar e lançar", expandir "Teste" e acessar o módulo "Teste fechado";
5. Na versão da faixa "Teste fechado - Alpha" clicar em "Gerenciar faixa";
6. No lado superior direito da tela, clicar em "Criar nova versão";
7. Na tela de criação da versão alterar as informações:

    7.1. Em "Pacotes de apps" clicar em "Adicionar da biblioteca" e selecionar o pacote gerado no item 3;

    7.2. Em "Detalhes da versão", no "Nome da versão" pode-se manter o que veio do APK (AAB). E em "Notas da versão", clicar em "Copiar de uma versão anterior", selecionar a última versão e clicar em "Copiar notas"

    7.3. Novamente na tela de criação da versão clicar em "Próximo";

    7.4. Na última tela, revisar as informações e clicar em "Salvar".

8. Por fim, dará uma mensagem pedindo se deseja acessar a visão geral da publicação, mas pode-se acessar a tela no menu lateral em "Visão geral da publicação";
9. No lado direito da tela, clicar em "Enviar x mudança para revisão". Após esse passo a versão será revisada pelo Google e estando tudo certo, será disponibilizada na loja (visualize o resultado em "Notificações", no lado superior direito da tela);

> [!NOTE]
> Atualmente existem duas versões, a primeira da faixa "Teste interno" e a segunda da faixa "Teste fechado - Alpha", a que está sendo trabalhada atualmente é a da faixa "Teste fechado - Alpha". Esta versão só é disponibilizada para usuários testers (em Faixa > Testadores).

> [!WARNING]
> Todo o processo descrito em [Alteração da Versão (Teste)](#alteração-da-versão-(-teste-)) é válido enquanto o APP estiver em validação interna, pois até mesmo as notas da versão são utilizadas sempre da primeira versão. Quando o APP seguir para produção esse processo deve ser revisado e ajustado conforme o novo cenário.


