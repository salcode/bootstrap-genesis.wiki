```php
add_filter( 'wp_nav_menu_args', 'bsg_nav_menu_args_filter', 11 );
function bsg_nav_menu_args_filter( $args ) {
    $args['menu_class'] = 'nav navbar-nav navbar-right';
    return $args;
}
```

```php
add_filter( 'genesis_do_subnav', 'ba_aria_nav', 10, 2 );
add_filter( 'genesis_do_nav', 'ba_aria_nav', 10, 2 );
function ba_aria_nav( $nav_output, $nav ) {
	$nav_output = str_replace( 'container', 'container-fluid', $nav_output );
	return $nav_output;
}
```