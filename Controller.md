### Preetender\QueryString\ApiController

É uma classe útil para diminuir a escrita em nossas controllers do tipo **apiResoure**

Nela já vem configurado os métodos:

- index
- show

Atributos disponíveis:

- model = Model|string;
- modelNewInstance = bool;
- resource = string;

Essa classe possui recursos para injetar algo antes de injeção dos parâmetros na query.

- beforeIndex($request);
- beforeShow($request);

### Como testar?

Adicione o recurso em seu roteador:
*routes/web.php*

```php 
Route::apiResource('algo', 'AlgoController');
```

em `App\Http\Controllers\AlgoController`, estenda a classe **ApiController**, ela contem a mesma base da classe Controller da raiz do projeto; portanto, é possivel utilizar os mesmos recursos.

```php
class AlgoController extends ApiController {
  protected $model = App\Algo::class;

  protected $modelNewInstance = true; // false caso crie uma instancia, veremos um exemplo abaixo.

  protected $resource = App\Http\Resource\AlgoResouce::class;
}
```

Esse modelo ira executar consultas na `GET /algo` e `GET /algo/{id}`

Um caso de uso comum é definir uma pré-consulta em nossa classe eloquente, como podemos aplicar isso?

```php
class AlgoController extends ApiController {
  protected $model = App\Algo::class;

  protected $modelNewInstance = false;

  protected $resource = App\Http\Resource\AlgoResouce::class;

  public function beforeIndex(Illuminate\Http\Request $request) 
  {
     $this->model = App\Algo::query()->whereNotIn('state', ['ms','sp','mg']);
  }
}
```

Esse é um exemplo, sintase livre para aplicar validação, verificação de nivel e etc..

