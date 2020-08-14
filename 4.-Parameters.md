The patterns defined in Start-router are:


- {a} => All chars without '/' char. 
- {d} => Digits. 
- {i} => Digits. 
- {s} => Alphabetic characters. 
- {w} => Alphanumeric characters. 
- {u} => URL format characters for SEO. (Alphanumeric characters, _ and -) 
- {*} => All characters

or

- :all => All characters
- :any => All chars without '/' char
- :id  => Digits
- :number  => Digits
- :string => Alphanumeric characters
- :slug => URL format characters for SEO. (Alphanumeric characters, _ and -) 


### single pattern
```php
# get request -> localhost/hello/{s}
$router->get('/hello/{s}', function($value)
{
  echo 'Hello, ' . $value;
});

# OR

$router->get('/hello/:string', function($value)
{
  echo 'Hello, ' . $value;
});

# Output:
# /hello/burak ---> Hello, burak
# /hello/php ---> Hello, php
# /hello/ ---> Error!!!
```

### multi pattern
```php
# get request -> localhost/post/{i}/{u}
$router->get('/post/{i}/{u}', function($id, $slug)
{
  echo "Post ID: " . $id . "<br />";
  echo "Post Slug: " . $slug;
});

# OR

$router->get('/post/:id/:slug', function($id, $slug)
{
  echo "Post ID: " . $id . "<br />";
  echo "Post Slug: " . $slug;
});

# Output:
# /post/5/hello-world ---> Post ID: 5 <br />Post Slug: hello-world
# /post/17/php-router ---> Post ID: 17 <br />Post Slug: php-router
# /post/foo/bar ---> Error!!! ({i} params cannot be string.)
```

### optional pattern - add default value
```php
# get request -> localhost/page/{u}
$router->get('/page/{u?}', function($page = 'home')
{
  echo "Page: " . $page;
});

# OR

$router->get('/page/:slug?', function($page = 'home')
{
  echo "Page: " . $page;
});

# Output:
# /page/contact ---> Page: contact
# /page/about-us ---> Page: about-us
# /page ---> Page: home
```

### custom pattern - create own pattern
```php
$router->pattern('{lowercase}', '[a-z]+');
$router->pattern(':uppercase', '[A-Z]+');

$router->get('/demo/{lowercase}', function($value)
{
  echo "Value: " . $value;
});

# Output:
# /demo/burak ---> Value: burak 
# /demo/php ---> Value: php
# /demo/Router ---> Error!!!

$router->get('/demo/:uppercase', function($value)
{
  echo "Value: " . $value;
});

# Output:
# /demo/burak ---> Value: BURAK 
# /demo/php ---> Value: PHP
# /demo/Router ---> Error!!!
```
To define multiple patterns at once, you can use this method:
```php
$patterns = [':lowcase' => '[a-z]+', ':upcase' => '[A-Z]+'];

$router->pattern($patterns);
```
Great! That's it. :)


