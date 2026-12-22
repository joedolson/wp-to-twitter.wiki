
Filter whether a post defaults to send updates on edit.

## Auto-generated Example

```php
add_filter(
   'wpt_tweet_this_edit',
    function(
        string,
        array $post_data,
        int $post_ID
    ) {
        // Your code here.
        return string;
    },
    10,
    3
);
```

## Parameters

- `string` $post_this 'yes' or 'no'. Other variable names: `$post_this`
- *`array`* `$post_data` POST global, not sanitized, nonce checked.
- *`int`* `$post_ID` Post ID.

## Returns

`string` 'yes' to continue with posting.

## Files

- [src/wp-to-twitter.php:986](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L986)
```php
apply_filters( 'wpt_tweet_this_edit', $post_this, $post_data, $post_ID )
```



[← All Hooks](Hooks)
