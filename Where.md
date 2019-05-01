Todos os recursos referente à **where** possuem a mesma base, por exemplo: `where[coluna]=condicional`

Exemplos retirados da documentação oficial (documentação)[https://laravel.com/docs/5.8/queries#where-clauses]

`GET /users?where[votes]=100` = **votes = 100**

`GET /users?where[votes]=[>,100]` = **votes > 100**

`GET /users?where[votes]=[>=,100]` = **votes >= 100**

`GET /users?whereIn[votes]=[1,3,5]`

`GET /users?whereNotIn[votes]=[1,3,5]`

`GET /users?whereBetween[votes]=[1,100]`

`GET /users?whereNotBetween[votes]=[1,100]`

Observação: caso não informe o primeiro argumento da condicional é assumido o valor **=**.

Digamos que precise de multiplos wheres em sua consulta, por padrão o URI reescreve argumentos e mantem o ultimo localizado na string, para resolver esse problema é necessário enumerar os termos. Exemplo:

`GET /users?where[votes]=[>,100]&where:1[id]=[<>,5]`

Como pode notar é vinculado um atalho na chave **:1**, esse mesmo recurso é utilizado em todos os argumentos listado no pacote. Esse exemplo pode se repetir até **:10**, mais do que isso é dispensável e, para consultas mais complexas para não poluir a url temos o **scope** e o **bind**, que será mostrado em outro tópico.