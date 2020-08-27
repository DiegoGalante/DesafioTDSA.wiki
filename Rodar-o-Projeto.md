# Rodar o projeto

1. É necessário criar um banco de dados Sql Server

![Novo Banco](https://drive.google.com/uc?export=view&id=1hUojJQYeKtrCDfX8CntqgFXJ_i-oAXS6)

2. Depois a **String de Conexão** do seu banco no **secrets.json** como no exemplo abaixo:
```c#
"ConnectionStrings": {
    "DefaultConnection": "Data Source=.\\SqlExpress;Initial Catalog=NOME-DO-BANCO;Integrated Security=True"
  }
```
3. Rodar o Projeto
   * Ele irá criar as tebelas automáticamente, não é necessário dar update-database para atualizar o migration, caso queiram, tudo bem também.

![Tabelas](https://drive.google.com/uc?export=view&id=1op9JWbMUaw4AU9OXZdpcR6XiQgce3zaX)