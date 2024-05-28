# O que é ?

A string de conexão é um texto que contém as informações para acessar o banco de dados. Ex:

`Server=localhost,1433;Database=Balta;User Id=sa;Password=12w3e4r@#$;Trusted_Connection=False;`

# Informações da string de conexão

## Server
O Server é o nome do servidor do banco de dados e as vezes também contém a porta por exemplo `Server=localhost,1433;`

## DataBase 
O DataBase é o nome do banco de dados Ex: `Database=Balta;`

## User Id
Esse campo User Id recebe o nome de usuário que esta acessando o banco. Ex: `User Id=sa;`

## Password
Esse campo contém a senha do usuário que esta acessando o banco de dado. Ex: `Password=12w3e4r@#$;`

## Integrated Security ou Trusted_Connection

Quando false, o ID do usuário e a senha são especificados na conexão. Quando true, as credenciais atuais da conta do Windows são usadas para autenticação. Ex: `Trusted_Connection=False;`

