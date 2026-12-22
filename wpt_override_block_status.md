
Filter to override the default send status for a post.

## Auto-generated Example

```php
add_filter(
   'wpt_override_block_status',
    function(
        bool $send_update,
        int $post_ID
    ) {
        // Your code here.
        return $send_update;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$send_update` Current send status.
- *`int`* `$post_ID` Post ID.

## Returns

`bool` 

## Files

- [src/wp-to-twitter.php:928](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L928)
```php
apply_filters( 'wpt_override_block_status', $send_update, $post_ID )
```



[← All Hooks](Hooks)
