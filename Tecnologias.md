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
### Deploy da Aplicação (Android)
  Para deploy da app para as lojas, solicitar acesso a keystore e as key-informations.


## Erros comuns no iOS

#### xcrun: error: SDK "iphoneos" cannot be located
https://www.ryadel.com/en/xcode-sdk-iphoneos-cannot-be-located-mac-osx-error-fix/

#### Error: EMFILE: too many open files, watch at FSEvent.FSWatcher._handle.onchange (internal/fs/watchers.js:129:28)
https://stackoverflow.com/questions/58675179/error-emfile-too-many-open-files-react-native-cli

#### Imagens .png não carregando ou aparecendo uma área branca no xCode 12 / iOS 14
Para resolver esse problema, basta rodar o seguinte comando.
`npx react-native-fix-image`. Depois é só buildar o projeto novamente e as imagens aparecerão normalmente.