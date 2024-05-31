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

# Exemplo de consulta

    using (var connection = new SqlConnection(connectionstring)){
        Console.WriteLine("conectado");
        connection.Open();
        Console.WriteLine("aberto");

        using (var command = new SqlCommand())
        {
            command.Connection = connection;
            command.CommandType = System.Data.CommandType.Text;
            command.CommandText = "SELECT [Id], [Title] FROM [Category]";

            var reader = command.ExecuteReader();
            while (reader.Read())
            {
                Console.WriteLine($"{reader.GetGuid(0)} - {reader.GetString(1)}");
            }
        }
    }

Depois da conexão criada precisamos abrir a conexão, após abrir, criamos uma instância de SqlCommand que é o comando que queremos executar, ExecuteReader gera a inatância de SqlReader que são os dados do banco o reader tem várias linhas e cada linha tem uma coluna. Só tem como ler os reader pra frente então tem que ser feito com o while, e para acessar é só fazer reader.Get{tipo da coluna na tabela}
