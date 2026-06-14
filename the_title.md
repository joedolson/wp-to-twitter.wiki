## Auto-generated Example

```php
add_filter(
   'the_title',
    function(
        $wp_unslash,
        $post_ID
    ) {
        // Your code here.
        return $wp_unslash;
    },
    10,
    2
);
```

## Parameters

- `$wp_unslash`
- `$post_ID`

## Files

- [src/includes/post-info.php:90](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/post-info.php#L90)
```php
apply_filters( 'the_title', wp_unslash( $thisposttitle ), $post_ID )
```



[← All Hooks](Hooks)
