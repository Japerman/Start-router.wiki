### Features
- Supports GET, POST, PUT, DELETE, OPTIONS, PATCH, HEAD, AJAX and ANY request methods
- Controllers support (Example: HomeController@about)
- Before and after Route Middlewares support
- Static Route Patterns
- Dynamic Route Patterns
- Easy-to-use patterns
- Adding a new pattern supports. (with RegExp)
- Namespaces supports.
- Group Routing
- Custom 404 handling
- Debug mode (Error message open/close)


## Install
composer.json file:
```json
{
    "require": {
        "japerman/start-router": "^1"
    }
}
```
after run the install command.
```
$ composer install
```
OR run the following command directly.
```
$ composer require japerman/start-router
```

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

Congratulations! Now, you can use Start-router.

If you have a problem, you can [contact me][support-url] or open new issue.

[support-url]: https://github.com/izniburak/php-router#support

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
All settings that you can configure are as above.

* **base_folder** => Application base folder. (For example: Directory where index.php file of your app) Default value: [getcwd()](http://php.net/manual/en/function.getcwd.php); 
* **main_method** => This option is defining main method that the routes defined by controller() method for main route of the controller. 
* **paths**       => Controllers and Middlewares paths of your Application.
* **namespaces**  => Controllers and Middlewares namespaces of your Application.