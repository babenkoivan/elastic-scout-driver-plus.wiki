Note, that the package wasn't designed to be used with [Lumen framework](https://lumen.laravel.com/), therefore it's not guaranteed, that you won't encounter any bugs or side effects. If you want to proceed anyway, follow the instructions below:

* Install _Elastic Scout Driver_ as described [here](https://github.com/babenkoivan/elastic-scout-driver/wiki/Lumen-Installation)

* Require the package with Composer
```
composer require babenkoivan/elastic-scout-driver-plus
```

* Register container bindings under the _Register Container Bindings_ section in **bootstrap/app.php** 
```
foreach ((new ElasticScoutDriverPlus\ServiceProvider($app))->bindings as $abstract => $concrete) {
    $app->bind($abstract, $concrete);
}

$app->extend(ElasticScoutDriver\Engine::class, function (Laravel\Scout\Engines\Engine $engine) use ($app) {
    return $app->make(ElasticScoutDriverPlus\Engine::class, compact('engine'));
});
```