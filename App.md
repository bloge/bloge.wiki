### What is an app?

App is a facade for browsing, fetching and rendering content. Its main job is to 
provide and delegate browsing and fetching of content from content provider, and 
rendering content in renderer.

There's two basic types of apps provided by Bloge: basic and advanced app. 
This page is covering basic app. Read [Advanced App](./Advanced-App) section to 
get more information about advanced app.

**Note**: you can also create your own types of apps.

### Using basic app

First you need to create an app. To create basic app, you need to supply basic 
app's constructor with content provider and renderer.

```php
use Bloge\Apps\BasicApp as App;
use Bloge\Content\PHP as Content;
use Bloge\Renderers\PHP as Renderer;

$app = new App(
    // Basic PHP based content provider
    new Content(__DIR__ . '/content'), 
    // Basic PHP based renderer
    new Renderer(__DIR__ . '/theme')
);
```

With basic app you can fetch content data, browse content entries (files, rows), 
and render content with provided renderer. Bloge app is just a container for 
content provider and renderer.

#### Browsering content

You can browse content with app's method `browse`.

```php
$content = $app->browse();
```

Let's pretend that there's following files in content directory structure:

```sh
content/
    index.php
    404.php
    blog/
        hello-world.php
        bloge-tutorial.php
```

The result of `browse` method would be array containing all file names (without 
file extension) in 
content directory:

```php
[
    'index',
    '404',
    'blog/hello-world',
    'blog/bloge-tutorial'
]
```

You can also pass a string argument to `browse` method to get only those files 
in specific path:

```php
$content = $app->browse('blog');
```

And result would be:

```php
[
    'blog/hello-world',
    'blog/bloge-tutorial'
]
```

The detailed explanation of how content browsing works is located in the 
[content providers](./Content)'s section of this documentation. Remember, app is 
just a facade for content provider and renderer, result may vary depending on 
the content provider and renderer implemenations.

#### Fetching content data

To fetch content data, you can use app's `fetch` method to fetch the data in 
form of associative array from content.

```php
$data = $app->fetch('index');
```

Let's pretend that we have a file named `index.php` in content directory and its 
content is: 

```html
<p>Hello, world!</p>

<?php return [
    'title' => 'Hello, world!'
];
```

The `$data` variable would have similar value (not counting additional new lines 
outputed by PHP):

```php
[
    'title' => 'Hello, world!',
    'content' => '<p>Hello, world!</p>'
]
```

More about content fetching you can find in [content providers](./Content) 
section.

#### Rendering content

Getting just data isn't enough for static website to function. It needs also 
some HTML rendering. Wrapping this data into a beautiful HTML template would be 
a necessity. That's why Bloge app needs renderer.

To render content data into custom template you'll need to use app's `render` 
method. Let's render our `index.php` file (described above):

```php
$html = $app->render('index');
```

With PHP based renderer you can specify which layout to use (via `layout` key), 
if layout field in content data wasn't supplied, it would fallback to default 
value `layout.php`.

Let's pretend for another time that we have a layout in theme (renderer's) 
directory named `layout.php` with following content:

```html
<body>
    <h1><?php echo $title ?></h1>
    
    <?php echo $content ?> 
</body>
```

By rendering content file `index` we'll get following rendered HTML into `$html` 
variable:

```html
<body>
    <h1>Hello, world!</h1>
    
    <p>Hello, world!</p>
</body>
```

Once again, app is just a facade. Result may vary depending on the 
implementation.