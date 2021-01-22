## Padrões de Desenvolvimento

- [Board](#board)
  - [Board de desenvolvimento](#board-de-desenvolvimento)
  - [Board de gestão](#board-de-gestão)
- [Linguagem ubíqua](#linguagem-ubíqua)
- [Feature toggles](#feature-toggles)
- [Commits](#commits)
- [Dívidas técnicas](#dívidas-técnicas)
- [Estilização dos componentes](#estilização-dos-componentes)
- [Atualização de versão do Manejo Clínico](#atualização-de-versão-do-manejo-clínico)
- [Banner do carrossel](#como-adicionar-banner-no-carrossel-da-home)

## Board

### Board de Desenvolvimento

Utilizamos o board do Github para controlar as nossas atividades. Você pode ver o board [nesse link](https://github.com/orgs/EscolaDeSaudePublica/projects/20).

**Legendas:**

- To do: tarefas que ainda não foram começadas no desenvolvimento. Geralmente já estão priorizadas, sendo as mais de cima as mais prioritárias.
- In progress: tarefas que estão em desenvolvimento.
- Ready to test environment: é para onde a tarefa vai após ter passado no desk check. A tarefa fica lá até ser criada uma versão a ser liberada para teste.
- Ready for QA: tarefas que já estão no ambiente de testes e podem ser testadas.
- QA: tarefas que estão sendo testadas.
- Ready for production: tarefas que estão prontas para irem para a produção.
- Done (Production): tarefas que já estão em produção.

**Observações:**
- Quando uma tarefa não passa no QA, ela volta para To do com a descrição do bug achado.
- Qualquer dúvida, entrar em contato com alguém do nosso time de desenvolvimento.

## Linguagem ubíqua
Pela conveniência e constante proximidade com o negócio, decidimos utilizar a língua portuguesa em todo novo código do iSUS e em nossos commits. As features mais antigas ainda estão na língua inglesa. 

### Board de Gestão

Utilizamos o board do Github para controlar as nossas atividades. Você pode ver o board nesse link [nesse link](https://github.com/orgs/EscolaDeSaudePublica/projects/31).

**Legendas:**

- Épicos: Cards que representam os épicos do nosso produto, ou seja, grandes marcos que estão planejados para implementarmos no iSUS. Importante lembrar que épicos não são eternos, e que devem ser desdobrados em tarefas de modo a um dia tornarem-se tópicos concluídos.

- Backlog: Atividades ou ideias que devem ser quebradas e refinadas para conseguirmos implementar no projeto. Caso deixem de ser ideias factíveis ou relevantes na dinâmica dos processos de trabalho e contextos de negócios, poderão ser arquivadas ou descartadas.

- Priorizadas: Estórias que foram priorizadas devido sua importância, urgência, esforço e valor gerado para ser iniciado o refinamento.

- Entendimento: Estórias que estão tendo seu contexto entendido; aqui acontece a busca de informações, alinhamento de expectativa da entrega da estória e escopo que será atacado na atividade.

- UX: Etapa dedicada a criação de experiência de usuário, criação de interfaces, protótipos, definição de mensagens, entre outros artefatos que influenciam a jornada da pessoa usuária em nosso app.

- Detalhamento de Negócio: Etapa dedicada para realização de ajustes necessários em relação a regras de negócio da atividade; finalização de atualizações e ajustes na estória para deixa-la pronta para implementação.

- Detalhamento Técnico: Etapa específica para detalhamento técnico que possa auxiliar o time na contextualização e implementação da estória em nível técnico.

- Próxima Sprint: Estórias com o detalhamento de negócio, técnico e experiência de usuário criada; nesse momento, a estória está pronta para ser desenvolvida. Aqui, a estória deve ter passado pelo detalhamento de negócio, técnico, UX e cerimônia de refinamento a fim de estar o mais clara possível para ser desenvolvida pelo time. Este é o ponto final do board, de onde as tarefas seguem para To Do no board de desenvolvimento.

## Feature toggles

## Feature toggles
Nós usamos feature toggles para o desenvolvimento de features. As festures toggles estão
listadas no arquivo `src/utils/feature.js`. Elas seguem o padrão:

    NOME_DA_FEATURE: 'numero_do_card'

As features ativas estão listadas em `src/featuresAtivas.js`. Para mais informações, acesse a [documentação](/Documentação#feature-toggle) sobre Feature Toggles do iSUS.

## Commits

Usamos o GitMoji nos commits para categorizar mais intuitivamente em que tipo de atividade o commit atuou.

Para instalar o gitmoji você só precisa ter o npm instalado e rodar o comando:

```bash
npm i -g gitmoji-cli
```

Porém, caso não queira instalar, você pode apenas incluir o código do gitmoji desejado na mensagem do commit. Os códigos podem ser consultados [neste link](https://github.com/carloscuesta/gitmoji).

Para escrever a mensagem do commit, nos perguntamos "o que esse commit faz?", assim conseguimos padronizar o commit, sempre começand com uma flexão verbal.

Um exemplo desse exercício mental seria:
  ```
  - o que esse commit faz?
  - (esse commit) Altera o icone da Home no menu inferior.
  ```

Também colocamos o número da estória no ínicio do título do commit.

um exemplo desse nosso padrão de commit é:

    #42 :art: Agrupa os estilos do componente card-informativo.

## Dívidas Técnicas

Uma dívida técnica ou um débito técnico é algo do código que pode trazer mais valor para a usuária final ou para as pessoas desenvolvedoras, mas que custaria (tempo ou esforço) para a implementação. Você pode saber mais sobre débito técnico [aqui](https://ezdevs.com.br/o-que-e-debito-tecnico-saiba-como-tratar/).

Para lidar com as dívidas, utilizamos esse [board](https://jamboard.google.com/d/1Z1zn7muTPw50XTmaAVN48yIKvrlsuY5Q70QJlGOZ9JI/viewer?f=0), onde mapeamos todos os débitos e solucionamos eles de acordo com o tempo e a disponibilidade do time.

## Estilização dos componentes

Estamos trabalhando com stylesheet, agrupado por componentes, mas estamos gradualmente migrando para o uso de [styled-components](https://styled-components.com/). Os componentes mais novos já estão nesse novo formato, e é de boa prática que sempre quando mexermos no código antigo ou criarmos novas features, utlizarmos o ```styled components```.

## Atualização de versão do Manejo Clínico

Na pasta `src/pages/ClinicalManagement/json` existe um arquivo chamado `versao_manejo.json` que mantém as informações da versão atual:

``` javascript
  {
    "versao": 2.4,
    "lida": false,
    "modificacoes": [
      "estagio1",
      "estagio4"
    ]
  }
```

Ele possui os seguintes atributos:

- `versao`: número da versão atual do Manejo
- `lida`: informa se o conteúdo da versão já foi lido (esse valor muda de `true` para `false` ao clicar no banner de Manejo da Home)
- `modificacoes`: informa em que estágios do Manejo houveram modificações nessa versão

Atualmente a atualização é feita de forma manual. No diretório `src/pages/ClinicalManagement/json` você terá acesso aos conteúdos de texto de todos os estágios.

Antes de iniciar a atualização, procure pela propriedade `"iconeAtualizacao": " 🔴"` em todos os JSONs dos estágios e apague somente o ícone (`🔴`) pois ele é referente à atualização da versão passada.

Altere o conteúdo conforme a exigência seguindo, de preferência, a estrutura de JSON já estabelecida.

Se for necessário, também pode mudar a estrutura do JSON para conseguir adicionar a alteração. Mas lembre-se de atualizar também o renderizador de conteúdo do estágio alterado (no diretório `src/pages/ClinicalManagement/estagios`) para que seja renderizado de acordo.

Após ter feito as atualizações, adicione a propriedade `"iconeAtualizacao": " 🔴"` no JSON do estágio de forma que o ícone apareça ao final do parágrafo atualizado (você vai precisar fazer isso aparecer no renderizador também).

Tendo tudo isso feito, basta somente atualizar o número da `versao` nesse JSON, colocar a propriedade `lida` como `false` (caso já não esteja) e inserir em `modificacoes` quais estágios tiveram mudanças seguindo o formato `"estagio<numero_do_estagio>"`.

Realize o commit com todas as alterações no código referentes a essa atualização.

## Como adicionar banner no carrossel da Home

Para adicionar um banner no carrossel de banners da Home, basta acessar o arquivo `src/pages/Home/Banners/listaDeBanners.js` e adicionar um objeto com uma chave `banner` com um componente de Banner com as seguintes propriedades: `titulo`, `imagem` e `enderecoUrl`.

Para adicionar uma imagem no Banner, insira-a na pasta `src/assets/images`, importe-a no `src/pages/Home/Banners/listaDeBanners.js` e adicione-a à propriedade `imagem` do componente Banner.

Sugere-se um tamanho de imagem de 390px de largura e 130px de altura (fixa).