One of the strongest opinionated features of slate is the inclusion of the twig templating engine via [Timber for WordPress](https://upstatement.com/timber/).

In short, any markup the theme generates should ideally be rendered via [Twig template files](https://twig.symfony.com/) found in the theme's `./views` folder.

This is done for a lot of reasons:
* Forces a clear separation between PHP logic generating the data needed for output, vs how that output is actually arranged. Much like the separation of controllers and views in traditional MVC programming. 
* Provides a more concise templating syntax than PHP, with many useful features such as the [loop variable](https://twig.symfony.com/doc/3.x/tags/for.html).
* Allows easy creation of reusable, extendable templates via the [block syntax](https://twig.symfony.com/doc/3.x/tags/block.html). This is especially helpful for creating page layouts in WordPress.
* A bunch of bonus features with Timber's integrations with [WordPress](https://timber.github.io/docs/guides/wp-integration/) and [Advanced Custom Fields](https://timber.github.io/docs/guides/acf-cookbook/).

## Basic Usage

Timber is autoloaded via Composer, so you can automatically use it wherever you like. In a PHP file, you can render a twig template like so:
```php
/**
 * singular.php
 */
use Timber\Timber;

$context = Timber::context();
$context['post'] = Timber::get_post();

Timber::render( 'views/templates/singular.twig', $context );
```