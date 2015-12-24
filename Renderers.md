### What is a renderer?

Renderer is a class that responsible for content data rendering. Usually, 
content renderer is a class that provides a method for rendering passed 
array from content provider (not always) via wrapped template engine.

Renderer has two methods. `render` method renders passed data with some 
default options. `partial` method renders passed data with explicitly specified 
template.

In Bloge, there's only a PHP renderer, but, hey, there are already two external 
renderers for [jade](https://github.com/bloge/jade-renderer) and 
[twig](https://github.com/bloge/twig-renderer).

### PHP renderer

PHP renderer is very easy to use. To create PHP renderer, you need to 
initialize `\Bloge\Renderers\PHP` object and pass absolute path where your 
PHP templates are stored.

```php
$renderer = \Bloge\Renderers\PHP(__DIR__ . '/theme');
```

Then you can render data with `render` or `partial` method. PHP rendering works 
this way:

1. You pass associative array to `render` or `partial`
2. Renderer extracts given array to current scope
3. PHP requires a file (layout) specified as first parameter in `partial` method 
   or `layout` key in given data for method `render` (if isn't specified default 
   value is `layout`)
4. PHP executes template (from previous point) with extracted variables, 
   buffers resulted output and returns this buffered output

Let's pretend that we have following templates for renderer:

```
theme/
    layout.php
    blocks/
        head.php
        footer.php
```

With corresponding content:

```html
<!-- layout.php -->
<!DOCTYPE html>
<html>
    <head>
<?php echo $theme->partial('blocks/head') ?> 
    </head>
    
    <body>
        <h1><?php echo $title ?></h1>
        
        <p><?php echo $content ?></p>
        
<?php echo $theme->partial('blocks/footer') ?> 
    </body>
</html>

<!-- blocks/head.php -->
<meta charset="utf-8">
<title><?php echo $title ?></title>

<!-- blocks/footer.php -->
<footer>
    <p>Copyright &copy; – Hello, bloge!</p>
</footer>
```

Notice that there's two `$theme->partial()` calls inside of layout. `$theme` is 
variable which is being injected by renderer. You can use it to render partial 
templates (like `blocks/head` and `blocks/footer`).

By executing following code:

```php
$output = $renderer->render([
    'title'   => 'Hello, world!'
    'content' => 'Welcome! This is my blog!'
]);
```

`$output` would be:

```html
<!DOCTYPE html>
<html>
    <head>
<meta charset="utf-8">
<title>Hello, world!</title>
    </head>
    
    <body>
        <h1>Hello, world!</h1>
        
        <p>Welcome! This is my blog!</p>
        
<footer>
    <p>Copyright &copy; – Hello, bloge!</p>
</footer>
    </body>
</html>
```

You can get the same result by using `partial` method explicitly specifying 
template in which you want render given data:

```php
$output = $renderer->partial('layout', [
    'title'   => 'Hello, world!'
    'content' => 'Welcome! This is my blog!'
]);
```

**Note**: basic and advanced app use renderer's `render` instead of partial. 
You'll have to include `layout` field inside of content or use default named 
layout `layout.php`