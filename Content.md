## What is a content provider?

Content provider is a class that provides access to content storage. With content 
provider, you can fetch data from storage or browse available content in 
content storage.

Content providers have two methods: `fetch` (for fetching content data) and 
`browse` (getting available list of paths to content entries).

**Note**: You can create your own content provider by implementing 
`\Bloge\Content\IContent` interface.

### Built-in content providers

In Bloge, there are several standard content providers:

* PHP content provider – a file-system content provider which fetches returned 
  data by a PHP file with its output.
* FrontMatter content provider – a file-system content provider which breaks 
  down file content to two fields `header` and `content`. More detailed 
  descriptions below in appropriate section.
* Raw content provider - a file-system content provider which returns file's 
  content.

All of these content providers are file based content providers, but essentially, 
you can create (or find a ready-to-use content provider) your own content 
provider for database, or even for some sort of caching server (like Redis).

### Basics of using content providers

For every content provider, there are different requirements and behavior, but 
essentially, there's only two methods that you can use while using 
content provider: `fetch` and `browse`.

With `fetch` method, you can fetch content data by giving path. The result 
of this method is array. If the content entry wasn't found, then content 
provider will throw a `\Bloge\NotFoundException`.

```php
$content = \Bloge\Content\PHP(__DIR__ . '/content');

$data = $content->fetch('index');
```

With `browse` method, you can get an array of available content entries in the 
content storage. File-based content providers always return all of the available 
files in the supplied directory. You can also filter the list by passing 
a desired path to "directory".

```php
foreach ($content->browse() as $path) {
    echo "Content provider has a content entry by path: $path\n";
}

foreach ($content->browse('blog') as $path) {
    echo "I have a blog post by path: $path\n";
}
```

#### PHP content provider

PHP content provider fetches PHP content files. To create PHP content provider 
you have to initialize `\Bloge\Content\PHP` with path to directory where content 
is stored:

```php
$content = new \Bloge\Content\PHP(__DIR__ . '/content');
```

The format of content files for PHP content provider should be similar to:

```html
There's output which's going to be placed into `content` key of returned array 
by PHP's content provider method `fetch`.

<?php return [
    // Here goes any data you want to export
    // These data aren't required, though
    'title' => 'Content title'
];
```

The result of fetching this file via PHP content provider is similar to 
following:

```php
[
    'title' => 'Content title',
    'content' => 'There\'s output which\'s going to be placed into `content` key of returned array 
by PHP\'s content provider method `fetch`.'
]
```

#### FrontMatter content provider

Many flat file CMS's or static website generators (like Pico, Morfy and Statimic) 
use FrontMatter format by default.

Front matter is a content provider which formats content file into two sections: 
`header` and `content`. To create FrontMatter content provider you have to 
initialize `\Bloge\Content\FrontMatter` with path to directory where content 
is stored:

```php
$content = new \Bloge\Content\FrontMatter(__DIR__ . '/content');
```

Format for FrontMatter content files is following:

```md
title: YAML is awesome. Title in YAML
---

A drop of **markdown** text!
```

The content is conists out of two parts separated by a `---` separator. Top 
part is `header`. Its semantics is content configuration. Header suppose 
to have configuration in specific format. Bottom part is `content`. Its 
semantics is page's main content. It could be an article, story or a tutorial.

The result of fetching this file via FrontMatter content provider is similar to 
following:

```php
[
    'header' => 'title: YAML is awesome. Title in YAML',
    'content' => 'A drop of **markdown** text!'
]
```

You won't get parsed YAML data with preprocessed markdown. It's made for 
flexibility so you could choose the format you want. Can I use YAML, JSON, XML, 
Plist in header? Of course! Markdown, reStructuredText, Textile, LaTeX, or old 
plain HTML? Why not, honey?

All you need to do is either to preprocess these data with 
[processor](./Processing) in [advanced content provider](./Advanced-Content) or 
process these fields in the theme during [rendering](./Renderers)

See advanced pack in [packs](./Packs) section for example.

#### Raw content provider

Raw content provider just returns file's content in `content` key. The whole 
point of this content provider is to return **raw** file's content. To create 
raw content provider you have to initialize `\Bloge\Content\Raw` with 
path to directory where content is stored:

```php
$content = new \Bloge\Content\Raw(__DIR__ . '/content');
```

Following content file:

```html
<p>Hello, world!</p>
```

By fetching this content file above, you'll get following result:

```php
[
    'content' => '<p>Hello, world!</p>'
]
```

## Guideline for creating your own content provider

It's preferably if you'll take into count following rules:

* No extension in path while fetching content entry or in returned list of 
  entries while browsing content.
* Browse method should return recursively all content entries paths.
* For main content, use `content` key in fetched data.