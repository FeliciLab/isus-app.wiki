# Módulos do aplicativo

* Login
  * Login iSus
  * Login idSaúde
* Cadastro
  * Pré cadastro
  * Novo cadastro
* Fale Conosco
* Edição de perfil
  * Pessoal  
  * Profissional 
* Home
  * Banners
  * Cards
    * Serviços
      * IntegraSus (Webview)
      * Elmo
      * Sus no Ceará
      * Fale conosco
      * Ações do governo (Webview)
      * ESP (Webview)
      * ESP Virtual (Webview)
      * Qualiquiz
    * Linhas de Cuidado e Protocolos
      * Manejo Covid-19 (Webview)
      * Materno-intantil
      * Protocolos
    * Força-tarefa Anticorona
      * Vacinação (Webview)
      * Plano de Contigência (Webview)
      * Boletins (Webview)
      * Notificações de casos (Webview)
      * Farmaco-vigilância (Webview)
      * Notas técnicas (Webview)
      * Central de ventiladores (Webview)
      * Denúnicas
* Modulos de conteúdo Wordpress
  * Minha saúde
  * Educação Permanente
  * Pesquisa Científica
* Menu lateral
  * Home
  * Meu perfil
  * Fale conosco
  * Sus no Ceará
  * Sobre o iSus
  * Termos de Uso
  * Compartilhar

# Arquitetura do Código

* src/
  * components
  * pages
    * Login
      * loginModel.js
      * loginForm.js
      * loginHooks.js
      * index.js
    * Pessoa
      * pessoaModel.js (Factory)
      * atualizarPessoaHook.js
      * criarPessoaHook.js
      * Cadastro
        * NovoCadastro
          * index.js
        * PreCadastro
          * index.js
      * Perfil
        * EdicaoPessoal
          * index.js
        * EdicaoProfissional
          * index.js
    * FaleConosco
      * faleConoscoHook.js
      * Elmo
        * index.js
    * Home
      * Banners
      * Cards
        * Servicos
        * LinhasCuidado
        * ForcaTarefa
    * Wordpress
      * MinhaSaude
      * Educacao
      * Pesquisa
    * MenuLateral
      * index.js
  * providers (ex: requests)
    * request.js
    * requestAuth.js
  * constants
    * rotas
    * analytics
    * features
    * cores
  * assets
  * contexts
  * routes

# Arquitetura de comunicação entre sistemas

# Arquitetura do Banco de Dados