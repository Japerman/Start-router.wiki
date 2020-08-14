
## Quick Usage
```php
require 'vendor/autoload.php';

$router = new Start\Router();

$router->get('/', function() {
    return 'Hello World!';
});
$router->get('/controller', 'TestController@main');

$router->run();
```

And add this code to the .htaccess file:

```php
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
```


## Paths and Namespaces

Default configurations of Start\Router class for namespaces and paths are as follows;

```php
[
  'paths' => [
    'controllers' => 'Controllers',
    'middlewares' => 'Middlewares',
  ],
  'namespaces' => [
    'controllers' => '',
    'middlewares' => '',
  ]
]
```

So,
* Controllers path: **Controllers**
* Middlewares path: **Middlewares**
* Controllers namespaces: **none**
* Middlewares namespaces: **none**


If you would like to define paths and namespaces for Controllers and Middlewares, you can do this at below:

```php
require 'vendor/autoload.php';

$router = new \Start\Router([
  'paths' => [
    'controllers' => 'app/Controllers',
    'middlewares' => 'app/Middlewares',
  ],
  'namespaces' => [
    'controllers' => 'App\Controllers',
    'middlewares' => 'App\Middlewares',
  ]
]);

$router->get('/', function() {
    return 'Hello World!';
});

$router->run();
```
## Other Settings

```php
[
  'base_folder' => '',
  'main_method' => 'main',
  'paths' => [
    'controllers' => 'Controllers',
    'middlewares' => 'Middlewares',
  ],
  'namespaces' => [
    'controllers' => '',
    'middlewares' => '',
  ]
]
```