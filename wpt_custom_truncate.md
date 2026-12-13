
Filter a status update template after all content checks are completed.

## Auto-generated Example

```php
add_filter(
   'wpt_custom_truncate',
    function(
        string $post_status,
        string $update,
        int $post_ID,
        bool $repost,
        int $reference
    ) {
        // Your code here.
        return $post_status;
    },
    10,
    5
);
```

## Parameters

- *`string`* `$post_status` Text to status update truncated to maximum allowed length.
- *`string`* `$update` Original passed text.
- *`int`* `$post_ID` Post ID.
- *`bool`* `$repost` Boolean flag that indicates whether this is being reposted.
- *`int`* `$reference` Pass reference (1).

## Returns

`string` 

## Files

- [src/wpt-truncate.php:151](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L151)
```php
apply_filters( 'wpt_custom_truncate', $post_update, $update, $post_ID, $repost, 1 )
```

- [src/wpt-truncate.php:176](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L176)
```php
apply_filters( 'wpt_custom_truncate', $post_update, $update, $post_ID, $repost, 2 )
```

- [src/wpt-truncate.php:316](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L316)
```php
apply_filters( 'wpt_custom_truncate', $post_update, $update, $post_ID, $repost, 3 )
```



[← All Hooks](Hooks)
