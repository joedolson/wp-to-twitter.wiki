
Filter status array for Bluesky.

## Auto-generated Example

```php
add_filter(
   'wpt_filter_bluesky_status',
    function(
        array $status,
        int $post,
        int|bool $auth
    ) {
        // Your code here.
        return $status;
    },
    10,
    3
);
```

## Parameters

- *`array`* `$status` Array of parameters sent to Bluesky.
- *`int`* `$post` Post ID being tweeted.
- *`int|bool`* `$auth` Authoring context.

## Returns

`array` 

## Files

- [src/services/bluesky/post.php:191](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/bluesky/post.php#L191)
```php
apply_filters( 'wpt_filter_bluesky_status', $status, $post_ID, $auth )
```



[← All Hooks](Hooks)
