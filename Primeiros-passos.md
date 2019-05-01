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