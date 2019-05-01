Esse recurso é destinado à endpoints que retornam lista de registros.

Em nosso exemplo, vamos simular que queremos mapear consultas no controlados usuários.

```
<?php
use Preetender\QueryString\Interceptor;

class UsersController extends Controller{

   public function index(Interceptor $interceptor) {
       $resource = $interceptor->watch(App\User::class, true);
       return $resource;
   }

}
```

Como pode notar, nosso interceptor interagi diretamente com a `action` da `controller`.

Digamos que queria filtrar por usuários que ativaram sua conta no e-mail, você fara o seguinte na url:

`GET /users?whereNotNull[email_verified_at]`

Você pode aplicar consultas mais complexas e até mesmo paginar, vamos ordenar o registro de forma decrescente e paginar:

`GET /users?whereNotNull[email_verified_at]&orderBy[id]=desc&paginate=5&page=1`

- paginate = Quantidade por página
- page = pagina atual
