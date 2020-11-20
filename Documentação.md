- [Glossário](#glossario)
- [Testes](#testes)
- [Feature Toggles](#feature-toggles)
- [Deploy da aplicação](#deploy-da-aplicação)
  - [Android](#android)

## Glossário

Como um time ágil, utilizamos vários termos que podem ser estranhos ou desconhecidos. Criamos então, um [glossário](https://docs.google.com/document/d/1QBQj0zqbMp7NyBN4XuVKLSzzJrslhWG_61XQ4dJwMgw/edit#heading=h.xq32rmpp7cp8) para ajudar na compreensão desses termos.

## Testes 

Trabalhamos com a implementação de testes unitários no frontend e no backend. Isso nos ajuda a escrever código limpo e temos mais confiança de mandá-lo para produção. Para saber mais sobre os benefícios que testes automatizados podem trazer para o projeto, [clique aqui](https://auditeste.com.br/beneficios-testes-automatizados/).

### Frontend

Utilizamos a [Testing Library](https://testing-library.com/docs/react-native-testing-library/intro/) para os testes no frontend. 

Toda tarefa que fazemos deve ser entregue com testes unitários que cubram pelo menos os critérios de aceitação descritos na história.

Você pode ver um exemplo dos testes unitários que implementamos [clicando aqui](https://github.com/EscolaDeSaudePublica/isus-app/blob/develop/__tests__/components/ComponenteExemplo.test.js). Esse teste foi realizado em uma das nossas mob sessions, onde o time de desenvolvimento se junta para aprender e fazer live codes de testes unitários.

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

## Deploy da Aplicação 
O processo de deploy da aplicação está em construção. Temos o processo da plataforma Android, descrita abaixo.

### Android
  Para deploy da app para as lojas, solicitar acesso a keystore e as key-informations.