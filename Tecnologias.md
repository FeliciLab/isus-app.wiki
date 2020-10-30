## Tecnologias

- [Tech Stack](#tech-stack)
  - [Start do Projeto.](#start-do-projeto)
    - [Usando Android](#usando-android)
    - [Usando o iOS](#usando-o-ios)
  - [Erros comuns iOS](#erros-comuns-ios)
      - [xcrun: error: SDK "iphoneos" cannot be located](#xcrun-error-sdk-iphoneos-cannot-be-located)
      - [Error: EMFILE: too many open files, watch at FSEvent.FSWatcher._handle.onchange (internal/fs/watchers.js:129:28)](#error-emfile-too-many-open-files-watch-at-fseventfswatcher_handleonchange-internalfswatchersjs12928)
  - [Deploy da aplicação](#deploy-da-aplicação)
      - [Android](#android)
## Tech Stack

* React Native
* Node 12
* yarn >= 1.21.1

O projeto foi homologado para as seguintes versões:

* Android - Usando o Android Studio
* iOS - Usando o XCode.

## Start do Projeto.

* Após baixar o projeto, certifique se você está na branch develop, em seguida instale as dependências usando:
```bash
 yarn install
```

* Crie o arquivo `.env` como cópia do `.env.example` e insira o valor das variáveis de ambiente necessárias (peça-as a alguém do time).

```bash
 cp .env.example .env
```

* Crie o arquivo `.env.dev` como cópia do `.env.dev.example` e insira o valor das variáveis de ambiente necessárias (peça-as a alguém do time).

```bash
 cp .env.dev.example .env.dev
```

### Usando Android
* Com o Android Studio e o Java SDK previamente instalados, digite o seguinte comando:
```bash
yarn android

```
### Usando o iOS
* Com o XCode baixado no sistema e o cocoapods, entre na pasta do iOS no projeto e instale as dependências do Cocoapods:
```bash
  pod install
```

```bash
  yarn ios
```

## Erros comuns no iOS

### ```xcrun: error: SDK "iphoneos" cannot be located```
Clique [neste link](https://www.ryadel.com/en/xcode-sdk-iphoneos-cannot-be-located-mac-osx-error-fix/) e siga as instruções para resolver esse problema.

### ```Error: EMFILE: too many open files, watch at FSEvent.FSWatcher._handle.onchange (internal/fs/watchers.js:129:28)```
Clique [neste link](https://stackoverflow.com/questions/58675179/error-emfile-too-many-open-files-react-native-cli) e siga as instruções para resolver esse problema.

### Imagens .png não carregando ou aparecendo uma área branca no xCode 12 / iOS 14
Para resolver esse problema, basta rodar o comando `npx react-native-fix-image`. Depois é só buildar o projeto novamente e as imagens aparecerão normalmente.

## Deploy da Aplicação 
O processo de deploy da aplicação está em construção. Temos o processo da plataforma Android, descrita abaixo.

### Android
  Para deploy da app para as lojas, solicitar acesso a keystore e as key-informations.