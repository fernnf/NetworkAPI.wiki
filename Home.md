# NetworkAPI
Uma simples API para o gerenciamento de rede locais e seus respectivos usuários. Com o *NetworkAPI* é possível:

* Visualizar as informações de uma ou todas as subredes criadas;
* Adicionar uma subrede;
* Remover uma subrede;
* Visualizar as informações de um ou todos os usuários;
* Adicionar um usuário a uma subrede;
* Remover um usuário a uma subrede;


## Arquitetura

O NetworkAPI é baseado em MVC utilizando:
 
* Python 3
* Django 2.2.4 
* DjangoRestFramework 3.10.2
* Jquery 3
* Tabulator.js
* Bootstrap 4 
* Docker

![Arquietura](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/arquitetura.png)

## Inciando API

1. Faça clone da NetworkAPI.

  `$ git clone https://github.com/fernnf/NetworkAPI.git`

2. Entre no diretório do projeto e construa a imagem docker com a API:
 
  `$ make build`

3. Execute a API:

  `$ make run`


4. Limpando a api do docker:
   
  `$ make del`

## Entrando no sistema

* Após a iniciação da imagem docker acesse o sistema pela endereço [http://127.0.0.1:8000](http://127.0.0.1:8000). Antes de entrar no sistema uma autenticação será necessária. use as credenciais para se autenticar ao sistema (username: admin, password: admin):

![Log In](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/login.png)

* Tela Inicial

![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/telainicial.png)

## Visualizando informações das subredes 

*  Vá no menu e clique na opção Networks. Depois no botão Show:

![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/telashow.png)

A navegação pode ser geral com todas as subredes, e cada uma delas podem exibir os usuários vinculados a mesmas.
 
![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/telashowuser.png)

Mas também e possível visualizar as informações de forma individual.

![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/telashowuserindividual.png)

## Adicionando uma Subrede. 

1. Clique no botão Add. E preencha o fomulário com informações da subrede.

 ![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/telaaddnet.png)

2. Após a preenchimento clique no botão Enviar

## Removendo uma Subrede.

1. Clique no botão Delete. Escolha a subrede pelo nome e clique no botão Send.

![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/teladelnet.png)

## Visualizando informações dos usuários

1. Vá no menu e clique na opção Node. Depois no botão Show:

![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/telashownode.png)

## Adicionando um Usuário. 

1. Clique no botão Add. E preencha o fomulário com informações da subrede.

 ![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/telaaddnode.png)

2. Após a preenchimento clique no botão Enviar

## Removendo um Usuário.

1. Clique no botão Delete. Escolha a usuário pelo nome e clique no botão Send.

![](https://github.com/fernnf/NetworkAPI/blob/master/NetworkAPI/images/teladelnode.png)


## API Rest 

* A API Rest pode ser acessada através do endereço http://127.0.0.1:8000/api/v1/<action>:
 * `http://127.0.0.1:8000/api/v1/networks`: E possível executar GET e POST em subredes.
 * `http://127.0.0.1:8000/api/v1/network/<id>`:  E possível executar GET, DELETE e UPDATE em subredes.
 * `http://127.0.0.1:8000/api/v1/nodes`: E possível executar GET e POST em usuários.
 * `http://127.0.0.1:8000/api/v1/node/<id>`:  E possível executar GET, DELETE e UPDATE em usuários.
