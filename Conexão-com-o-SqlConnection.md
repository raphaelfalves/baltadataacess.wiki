# Conexões com o SQL Server
## var connection = new SqlConnection();

As conexões com o banco funcionam da seguinte forma:

1. Abrimos uma conexão com o banco.
1. Executamos o que queremos.
1. Fechamos a conexão com o banco.

O SQL Server trabalha com um pool, uma espécie de fila limitada de requisições que vai executando conforme vai sendo pedido.

O limite do tamanho da fila varia conforme o plano contratado.

A conexão com o banco custa um tempo então executasse uma ou mais requisições, mas fechando a conexão o mais rápido possível para não alocar recurso que outros poderiam esta usando.

Mesmo que você deixe a conexão com o banco aberto o GB vai acabar fechando ela, mas isso pode demorar o suficiente para que o banco "engargale".

Para abrir uma conexão 

`connection.Open();`

Para fechar uma conexão 

`connection.Close();`

caso você vá abrir novamente uma conexão ou 

`connection.Dispose();` 

caso você queira destruir a classe de conexão, se destruir tem que fazer uma nova conexão.

Uma forma mais fácil de gerenciar a instância de conexão com o banco de dados é usando o `using` 

`using (var connection = new SqlConnection(connectionstring))
{
    Console.WriteLine("Conectado");
}`
