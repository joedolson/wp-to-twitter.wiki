
Filter whether a post should use its featured image to post with a status update.

## Auto-generated Example

```php
add_filter(
   'wpt_use_featured_image',
    function(
        bool $use,
        int $post_ID
    ) {
        // Your code here.
        return $use;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$use` True to use the featured image.
- *`int`* `$post_ID` Post ID.

## Returns

`bool` 

## Files

- [src/wpt-functions.php:748](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L748)
```php
apply_filters( 'wpt_use_featured_image', true, $post_ID )
```



[← All Hooks](Hooks)
