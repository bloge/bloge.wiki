To get started with Bloge and grasp its basics, let's recreate Bloge's 
[starter pack](https://github.com/bloge/starter-pack) `bloge/starter-pack`.

### Getting `bloge/bloge` package

**Heads up**: you need to [install composer](https://getcomposer.org/download/), 
if you didn't.

Setup your project directory on web server (apache, nginx, etc). `cd` to it, and 
require bloge's core package via composer:

```sh
composer require bloge/bloge
```

### App

The next thing is on the plan is to create a Bloge [app](./Apps). 

Create `app.php` file in project directory and type/copy-paste following code:

```php
<?php

use Bloge\Apps\BasicApp;
use Bloge\Content\PHP as Content;
use Bloge\Renderers\PHP as Renderer;

return new BasicApp(
    new Content(__DIR__ . '/content'),
    new Renderer(__DIR__ . '/theme')
);
```

#### Detailed explanation

First three lines are responsible for resolving class names:

```php
use Bloge\Apps\BasicApp;
use Bloge\Content\PHP as Content;
use Bloge\Renderers\PHP as Renderer;
```

Last four lines are responsible for creating basic app with basic PHP content 
provider and renderer:

```php
return new BasicApp(
    new Content(__DIR__ . '/content'),
    new Renderer(__DIR__ . '/theme')
);
```

Content files are going to be located in the `content` directory and theme 
templates are going to be located in the `theme` directory, you need to create 
those directories in the project directory.

### Content

We have already ready-to-use basic app, but we still can't use it without some 
content, theme and front-controller.

To keep this tutorial plain simple, we're going to create only two content files 
in content directory `index.php` and `404.php`, however, you can create as much 
content files as you want to.

---

Keep in mind that basic PHP content provider buffers (ob_*) content file's 
output and transfer it into `return`ed associative array from the same content 
file for key `content`, so the format of content file should be like:

```html
<p>Here's some HTML text</p>

<?php return [
    // here goes data
];
```

---

`index.php` is a homepage content file. It's going to be displayed by default:

```html
<p>Hello, world!</p>

<p>This is the homepage</p>

<?php return [
    'title' => 'Hello, world!'
];
```

`404.php` is an error content file. It's going to be displayed in case if 
content provider couldn't find any content in content folder:

```html
<p>This page wasn't found!</p>

<?php return [
    'title' => '404 - Not Found'
];
```

The redirection to `404.php` is going to be realized through `try..catch` and 
catching `\Bloge\NotFoundException` exception.

### Theme

Our theme is going to consist out of only one layout file `layout.php` in 
theme directory:

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title><?php echo $title ?></title>
    </head>
    
    <body>
        <h1><?php echo $title ?></h1>
        
        <?php echo $content ?> 
    </body>
</html>
```

### Front controller

We created the app which can be required from `app.php`, but we still can't see 
our content. We need to create `index.php` front-controller:

```
<?php

require 'vendor/autoload.php';

$app = require 'app.php';

try {
    $route = isset($_GET['route']) ? $_GET['route'] : 'index';
    $route = trim($route, '/');

    echo $app->render($route);
}  catch (Bloge\NotFoundException $e) {
    header('HTTP/1.1 404 Not Found');

    echo $app->render('404');
}
```

Now you can access your rendered content files via browser. Any page can be 
accessible via `/index.php?route=path/to/content/file` in browser. Or just `/` 
to see `index.php` content file.

With `.htaccess`, Apache, and mod_rewrite, you can remove the `index.php?route=` 
part. With `$_SERVER['REQUESTED_URI']` and some basic basepath removal, you 
can achive better result which would be more universal. However, that's not the 
aim of this tutorial.

### Let's compile it!

You may have this question on your mind: why would we create a separate file 
`app.php` with `return $app` if we just could initialize app in our 
front-controller?

Simple! To compile our app, we need it to be in a separate file. Static website 
compiler works via command line and accepts two arguments: PHP file which 
returns app and folder destination.

Create a writable directory `build` and run a command from the project's 
directory:

    ./vendor/bin/bloge app.php build

If you don't see any PHP notices/warning/errors and you see the green message 
saying:

    Application 'app.php' was successfully compiled into 'build'!

Then your website has successfully compiled. Congratulations!

### Conclusion

In this document, you've learned Bloge's basics, how to create a basic pack, and 
how to build your dynamic website into static.

Check out Bloge [packs](./Packs) to see different content formats, theme 
renderers, and etc. in action!

Keep in my mind, if you have some random logic, or logic which is based on 
users input (`$_SERVER`, `$_GET`, `$_POST`, etc.) in your templates, the 
compiled static website will display this data statically.