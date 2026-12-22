
Apply filters against this post to determine whether it should be allowed to be sent.

## Auto-generated Example

```php
add_filter(
   'wpt_should_block_status',
    function(
        bool $filter,
        array $post_info
    ) {
        // Your code here.
        return $filter;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$filter` Always false by default.
- *`array`* `$post_info` Array of post data.

## Returns

`bool` True to block post.

## Files

- [src/wp-to-twitter.php:935](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L935)
```php
apply_filters( 'wpt_should_block_status', false, $post_info )
```



[← All Hooks](Hooks)
