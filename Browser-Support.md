Out of the box Bootstrap Genesis is not shipped with respond.js, which allows media queries in IE6-8. If you'd like to add it to your theme just follow this approach either loading it locally or on a cdn.

```php
function bsg_enqueue_respond_js()  {
    wp_enqueue_script( 'respond',
        'https://cdn.jsdelivr.net/respond/1.4.2/respond.min.js',
        array(),
        false,
        false
    );
    wp_script_add_data( 'respond', 'conditional', 'lt IE 9' );
}
add_action('wp_enqueue_scripts', 'bsg_enqueue_respond_js');
```