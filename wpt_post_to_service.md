
Execute an action when a status update is executed.

## Auto-generated Example

```php
add_action(
   'wpt_post_to_service',
    function(
        int $post_ID,
        array $post_info,
        string $template,
        bool $media = null
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`int`* `$post_ID` Post ID.
- *`array`* `$post_info` Array of post info for templates.
- *`string`* `$template` Template in use.
- *`bool`* `$media` Whether media should be included.

## Files

- [src/wp-to-twitter.php:1018](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1018)
```php
do_action( 'wpt_post_to_service', $post_ID, $post_info, $template )
```



[← All Hooks](Hooks)
