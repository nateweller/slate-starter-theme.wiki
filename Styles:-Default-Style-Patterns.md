## Writing Styles for the Block Editor 

By default, styles are applied to the block editor to make the editing experience match the front-end as much as possible.

These styles are generated from `./sass/editor-style.scss` into `./editor-style.css`.

### Conditional Block Editor Styles

In `_variables.scss`, two variables are defined: 

```scss
$is-front-end: true;
$is-block-editor: false;
```

In `editor-style.scss` these are flipped:

```scss
$is-block-editor: true;
$is-front-end: false;
```

The implementation of these variables allows you to write a single stylesheet that can be imported into both `style.scss` and `editor-style.scss` with certain styles only being included based on which file it is imported into.

This is useful in cases where you want a component to look the same in the block editor, but avoid certain rules that might break in the block editor. A common example being when position and z-index are being thrown around:

```scss
.my-component-class {
    position: relative;

    @if $is-front-end {
        z-index: 1000;
    }
}
```

In this example, the z-index change will only be applied to the styles on the front end of the site. In the block editor, only the `position: relative` will be applied.