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
