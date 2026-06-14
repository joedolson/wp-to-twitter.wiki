
Generate fields after the custom template box in the meta box.

## Auto-generated Example

```php
add_action(
   'wpt_after_meta_template_box',
    function( int $post_ID ) {
        // Your code here.
    }
);
```

## Parameters

- *`int`* `$post_ID` Post ID.

## Files

- [src/includes/metabox.php:124](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/metabox.php#L124)
```php
do_action( 'wpt_after_meta_template_box', $post->ID )
```



[← All Hooks](Hooks)
