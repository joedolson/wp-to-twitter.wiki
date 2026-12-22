
Return true to block this post based on POST data. Default false.

## Auto-generated Example

```php
add_filter(
   'wpt_filter_post_data',
    function(
        bool $filter,
        array $post
    ) {
        // Your code here.
        return $filter;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$filter` True if this post should not have a status update sent.
- *`array`* `$post` POST global, not sanitized, nonce checked.

## Returns

`bool` 

## Files

- [src/wp-to-twitter.php:963](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L963)
```php
apply_filters( 'wpt_filter_post_data', false, $post_data )
```



[← All Hooks](Hooks)
