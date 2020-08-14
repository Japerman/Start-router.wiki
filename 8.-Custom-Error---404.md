You can specify custom 404 errors in Start-router. Like this:

```php
$router->error(function() {
  // your codes.
});
```

You don't need to specify it. Because if you don't specify it, Start-router will be use default `404` that it has. 