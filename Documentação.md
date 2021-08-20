- [Glossário](#glossario)
- [Testes](#testes)
- [Feature Toggles](#feature-toggles)
- [Rotas](#Rotas)
- [Deploy da Aplicação](#deploy-da-aplicação)
  - [Sobre o Bitrise](#sobre-o-bitrise)
  - [Processo de Deploy](#processo-de-deploy)
  - [Workflows](#workflows)
  - [Configurações importantes do Bitrise](#configurações-importantes-do-bitrise)
  - [Links úteis](#links-úteis)
- [Firebase Analytics](#firebase-analytics)
  - [Como adicionar um novo tagueamento](#como-adicionar-um-novo-tagueamento)
- [Firebase Crashlytics](#firebase-crashlytics)
  - [Como adicionar um novo log no Crashlytics](#como-adicionar-um-novo-log-no-crashlytics)

## Glossário

Como um time ágil, utilizamos vários termos que podem ser estranhos ou desconhecidos. Criamos então, um [glossário](https://docs.google.com/document/d/1QBQj0zqbMp7NyBN4XuVKLSzzJrslhWG_61XQ4dJwMgw/edit#heading=h.xq32rmpp7cp8) para ajudar na compreensão desses termos.

## Testes 

Trabalhamos com a implementação de testes unitários no frontend e no backend. Isso nos ajuda a escrever código limpo e temos mais confiança de mandá-lo para produção. Para saber mais sobre os benefícios que testes automatizados podem trazer para o projeto, [clique aqui](https://auditeste.com.br/beneficios-testes-automatizados/).

### Frontend

Utilizamos a [React native Testing Library](https://callstack.github.io/react-native-testing-library/docs/getting-started/) para os testes no frontend. 

Toda tarefa que fazemos deve ser entregue com testes unitários que cubram pelo menos os critérios de aceitação descritos na história. Todos o desenvolvimento das aplicações são realizadas utilizando TDD(_Test Driven Development_).

Você pode ver um exemplo dos testes unitários que implementamos [clicando aqui](https://github.com/EscolaDeSaudePublica/isus-app/blob/develop/__tests__/components/ComponenteExemplo.test.js). Esse teste foi realizado em uma das nossas mob sessions, onde o time de desenvolvimento se junta para aprender e fazer live codes de testes unitários.

Uma boa prática que nós gostamos de fazer é sempre rodar os testes do projeto usando o `yarn test` antes de cada push. Isso auxilia a não levar algum caso de teste com erros para outra pessoa desenvolvedora e ajuda a entregar um código funcionando.

**Nomenclaturas**

O nome do teste deve descrever o que o teste deve fazer, por exemplo, ```deve ir para tela de cadastro ao apertar botão``` ou ```botão de editar deve estar na tela```. Desse modo, fica mais fácil de identificar o erro caso algum teste esteja falhando.

Utilizamos um padrão para o ```testeID``` também. Ele deve ser:

```React
testID: 'componente-pagina_em_que_esta-funcao'
```

Como por exemplo:

```React
testID: 'botao-perfil-excluir'
```

## Feature Toggles

O iSUS utiliza um modelo de desenvolvimento chamado **Trunk-based Development**. Uma das principais características desse modelo é que não criamos branches para o desenvolvimento de cada nova funcionalidade no nosso projeto. Isso nos facilita pois sempre temos o código pronto para ir para produção.

Todo o processo de desenvolvimento é feito na branch [```develop```](https://github.com/EscolaDeSaudePublica/isus-app/tree/develop) e a cada build para a produção, e a branch [```master```](https://github.com/EscolaDeSaudePublica/isus-app) é alinhada conforme o que está em produção.

Para poder gerenciar essas features e a habilitação/desabilitação de features, utilizamos as **Feature Toggles** (Ou Feature Flags).

Para gerenciar nossas Feature Toggles, usamos a biblioteca [react-feature-togles](https://github.com/paralleldrive/react-feature-toggles). A Feature é adicionada da seguinte forma:

```React
  <Feature
    name="faq"
    inactiveComponent={NotFoundComponent}
    activeComponent={FAQComponent}
  />
```

A feature geralmente recebe um número, esse número é correspondente a uma issue do projeto. As Feature pode ser gerenciada através do arquivo `src/featureAtivas.js`. Essse arquivo contém uma lista com todas as features que estão ativas no momento. Para adicionar uma nova feature, basta adicionar uma nova Feature em `src/constantes/features.js`.

`activeComponent` é a chamada do componente quando a feature estiver ativada. Ao ser removida a Feature em `src/featureAtivas.js`, ele deixará de aparecer e irá exibir o componente passado para`inactiveComponent`, caso essa propriedade esteja sendo declarada com algum componente. Caso contrário, não aparecerá nada naquele espaço 

Enquanto essa feature ainda não está finalizada, ela deve permanecer desativada no repositório remoto, podendo ser ativada novamente quando estiver tudo funcionando corretamente, o que significa que a feature está pronta para o ambiente de teste.

Removemos as feature toggles no final de cada sprint. Para isso, identificamos as features que não estão mais em homologação (já foram aprovadas e estão em produção), localizamos onde a feature está sendo implementada e a tiramos de dentro do `<Feature/>`, utilizando apenas o `activeComponent`. É importante também limpar o repositório de código que não está mais sendo usado ou não é adequado. É feito um commit para cada feature toggle removida, utilizando a mesma convenção do projeto que pode ser vista na página de Padrões de Desenvolvimento. Pode ser visto também um exemplo desse processo [nesse commit](https://github.com/EscolaDeSaudePublica/isus-app/commit/0181a247882557fc5706dcf937e143d0bf6cf3a6).

## Rotas

As rotas estão declaradas dentro da pasta `routes`. Os nomes rotas são declaradas dentro do arquivo de `rotas.js` na pasta `constantes`. Elas dever ser inseridas em Snake Case e em Caixa alta conforme o exemplo a seguir:
````

"CONTEUDO_PERSONALIZADO"

````
## Deploy da Aplicação 
Desde a versão 3.11.5 o processo de deploy ocorre de forma automatizada utilizando a ferramenta Bitrise. As principais vantagens do deploy automatizado são:

- Ajuda a evitar erros humanos durante o processo.
- Não ocupa grande parte do tempo de uma pessoa desenvolvedora.
- O conhecimento do processo de deploy não fica centralizado em apenas uma pessoa.

### Sobre o Bitrise

O Bitrise é uma ferramenta de CI/CD focada no universo mobile. Ela permite construir, testar e implantar apps construídos de forma nativa ou híbrida. Além disso, tem fácil integração com diversos serviços como GitHub, Slack, Google Play e App Store. 

Na edição 23 do Technology Radar da Thoughtworks o Bitrise é indicado como uma ferramenta que a indústria deve adotar. A publicação menciona que ele é fácil de configurar e fornece um conjunto abrangente de etapas predefinidas para a maioria das necessidades de desenvolvimento.

Em nossos testes, percebemos que o Bitrise  possui uma interface intuitiva e um suporte rápido. Além disso, percebemos outras vantagens como o fato de não necessitar de uma máquina MAC e não exige os recursos computacionais da máquina do desenvolvedor já que todo o processo  ocorre remotamente.

O Bitrise oferece planos pagos e gratuitos. A relação dos planos disponíveis pode ser consultada [aqui](https://www.bitrise.io/pricing). Em nossa aplicação estamos utilizando o plano gratuito. Ele permite até 200 builds por mês com duração de até 50 minutos cada. Atualmente acreditamos que o ponto em que se encontra a aplicação, esses números é o suficiente considerando a quantidade de deploys previstos por mês e a duração de cada Deploy.

No futuro, com o crescimento do app, esses números poderão não ser o suficientes. Portanto, nesse caso, será necessário adquirir um plano pago para poder realizar os deploys com sucesso.

### Processo de Deploy

De forma resumida para gerar uma nova versão do iSUS é necessário:

1. No arquivo `package.json`,  altere a tag `version` para a versão desejada (Ex: 3.11.70 → 3.11.71)
2. Execute comando `yarn post-version` para atualizar as versões do Android e iOS com a versão especificada.
3. Fazer o commit das alterações e subir para o repositório.
4. Por fim, ir no bitrise rodar os workflows `deploy_android` e `deploy_iOS`
5. Ao finalizar o `deploy_iOS`, acesse o site da [Apple store connect](https://appstoreconnect.apple.com/) com uma conta de Gerenciador de Apps e Forneça as informações de conformidade de exportação. As leis de exportação exigem que os produtos que contenham criptografia estejam devidamente autorizados para exportação. Atualmente o App do iSUS **não utiliza criptografia**. Por isso, marque a opção **Não** e inicie o teste interno.

### Workflows

Workflow consiste em uma série de etapas a serem realizadas para disponibilizar o app nas lojas de aplicativos. Criamos alguns workflows no Bitrise baseados nas necessidades do nosso projeto. Segue a descrição desses workflows.

- **deploy_android**

    Responsável por fazer o processo de entrega do build Android em um AppBundle (.aab) e a subida para a faixa de teste interno da Google Play. 

- **deploy_android_sem_loja**

    Realiza as mesmas etapas do workflow deploy_android, porém apenas gera um arquivo instalável no celular (.apk) e não manda o mesmo para a Google Play.

- **deploy_iOS**

    Responsável por fazer o processo de entrega do app iOS do archive até o TestFlight.

### Configurações importantes do Bitrise

É importante estar atento as seguintes configurações do Bitrise para garantir o pleno funcionamento dos deploys.

- **Secrets**

    Todos os segredos da aplicação, estão armazenados de forma criptografada nessa aba do Bitrise. Sempre que houver necessidade de criar uma variável que não deve ser exposta devemos utilizar os secrets.

- **Variáveis de ambiente (Env Vars)**

    Todos os workflows utilizando uma etapa de criação do arquivo .env. Essa etapa utiliza várias variáveis criadas no secrets.

- **Code Sign (Certificados e perfis)**

    Nessa aba do bitrise estão armazenados todos os certificados e perfis necessários para fazer o deploy do aplicativo nas lojas da Google e da Apple.

    Os provisionning profiles foram definidos de maneira estática e têm validade de 1 ano. Caso seja necessário criar um novo provisioning profile ele deve ter o mesmo nome dos atuais.

### Links úteis

- [Apresentação sobre o bitrise](https://thoughtworks.zoom.us/rec/share/AuEXgh7VxP02jhxv25Etz65f6FfWwV0vSBQ-IGGbPbOjvEC8sMzZrFv-FE_dW5pU.Xon-kYTnCDtpkWHX)

    Senha de acesso: gzv2a%.1

- [Documentação oficial](https://devcenter.bitrise.io/)

- [TechRadar](https://www.thoughtworks.com/pt/radar/tools/bitrise)

## Firebase Analytics

O Firebase Analytics gera relatórios para diversos eventos no Android e iOS. Além disso, é possível definir eventos personalizados para a aplicação. Com ele conseguimos vários insights do comportamento do usuário no App. Como por exemplo, onde o usuário clicou e por quanto tempo permaneceu em uma determinada página. Também, é possível obter dados de origem e quais são os modelos de dispositivos utilizados. Ele será fundamental para que possamos tomar decisões mais fundamentadas no comportamento do nosso usuário. 

Toda vez que um usúario entra em uma rota específica, o trecho de código abaixo fica responsável por rastrear a rota atual em que ele se encontra. Esse trecho de código foi retirado do arquivo index.js da pasta routes do projeto.

```
<NavigationContainer
      ref={navigationRef}
      onReady={() => { routeNameRef.current = navigationRef.current.getCurrentRoute().name; }}
      onStateChange={() => {
        const previousRouteName = routeNameRef.current;
        const currentRouteName = navigationRef.current.getCurrentRoute().name;

        if (previousRouteName !== currentRouteName) {
          analytics().logScreenView({
            screen_name: currentRouteName,
            screen_class: currentRouteName,
          });
        }
        routeNameRef.current = currentRouteName;
      }}
    >
```

### Como adicionar um novo tagueamento

Em nossa aplicação capturamos os eventos padrões e eventos personalizados. Os eventos padrões são capturados automaticamente pelo Firebase Analytics (Ex: mudança de rotas). Para taguear as ações específicas dos usuários, precisamos criar eventos personalizados.

Para adicionar um novo evento personalizado utilize a função `analyticsData` conforme exemplo abaixo. 

```
import { analyticsData } from '../utils/analytics';

analyticsData('Home', 'Click', 'home');
```

O primeiro parâmetro é o rótulo (_label_) do evento, o segundo é a ação (_actions_) do evento e o terceiro é a categoria (_category_). Usualmente esses parâmetros são definidos durante a criação do card da atividade.
Para mais exemplos, favor consultar a [documentação oficial](https://rnfirebase.io/analytics/usage)

## Firebase Crashlytics

O Firebase Crashlytics fornece relatórios de falhas em tempo real da aplicação. Com ele conseguimos ter acesso a dados importantes para a resolução de problemas, travamentos e crashs no aplicativo.
O relatórios podem ser visualizados no [console do Firebase](https://console.firebase.google.com/).

### Como adicionar um novo log no Crashlytics

Podemos enviar logs de erros personalizados conforme o exemplo abaixo. O ideal é que todo _try catch_ construído na aplicação envie dados em caso de erro.
Para mais exemplos, favor consultar a [documentação oficial](https://rnfirebase.io/crashlytics/usage).

```
function atualizaContagemUsuarios() {
    crashlytics().log('Atualiza contagem de usuários.');
    try {
      if (usuarios) {
        // Atualiza contagem de usuários
      }
    } catch (e) {
      crashlytics().recordError(error);
      console.log(e);
    }
  }
```


