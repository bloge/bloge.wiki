### What is a pack?

A pack is a ready-to-use template. With Bloge packs, you can quickly bootstrap 
a new website. Bloge pack usually consists of pre-configured file structure, 
content format, template engine, plugins and other tweaks.

### How to create a pack?

Check out the `bloge/starter-pack` and [Getting Started](./Getting-Started) 
tutorial to get the basic idea of how to create a Bloge pack.

### Requirements

For consistency, please comply to these requirements:

* `index.php`– front controller which routes URL to the right content file
  on web server.
* `app.php` – isolated Bloge app.
* `content` – folder for content, add some default content to demonstrate the 
  some unique features of your pack. For example, a blog pack should contain 
  some blog posts and main page with published blog posts.
* `theme` – folder that contains templates for renderer.
* `README.md` – read me file with pack's name, description and how-to install 
  instruction.

If you have any questions about these requirements, or you aren't sure how to 
comply with these rules, check out bloge 
[Starter Pack](https://github.com/bloge/starter-pack) or contact me via mail 
<volter925@gmail.com>.

### List of packs

There are some available Bloge packs:

Name | Packagist name | Description | Author
-----|----------------|-------------|-------
[Starter pack](https://github.com/bloge/starter-pack) | `bloge/starter-pack` | Really basic pack with PHP content provider and renderer | bloge
[Advanced pack](https://github.com/bloge/advanced-pack) | `bloge/advanced-pack` | FrontMatter (YAML header / Markdown content) and Twig renderer | bloge
[Meta out pack](https://github.com/bloge/meta-out-pack) | `bloge/meta-out-pack` | Keeps your meta data out of content files (based on advanced pack) | bloge

Don't by shy, if you have one, add your own in the end of the table 
(with link on pack repo and your profile) :wink:  