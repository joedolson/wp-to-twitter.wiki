
Render actions relevant only when multiple users are enabled.

## Auto-generated Example

```php
add_action(
   'wpt_authors_tab',
    function(
        int $post_ID,
        array $selected
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`int`* `$post_ID` Post ID.
- *`array`* `$selected` Selected users for current post.

## Files

- [src/includes/metabox.php:165](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/metabox.php#L165)
```php
do_action( 'wpt_authors_tab', $post->ID, $selected )
```



[← All Hooks](Hooks)
