
Filter status array for Mastodon.

## Auto-generated Example

```php
add_filter(
   'wpt_filter_mastodon_status',
    function(
        array $status,
        int $post_ID,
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

- *`array`* `$status` Array of parameters sent to Mastodon.
- *`int`* `$post_ID` Post ID being tweeted.
- *`int|bool`* `$auth` Authoring context.

## Returns

`array` 

## Files

- [src/services/mastodon/post.php:136](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/mastodon/post.php#L136)
```php
apply_filters( 'wpt_filter_mastodon_status', $status, $post_ID, $auth )
```



[← All Hooks](Hooks)
