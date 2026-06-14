
Turn on staging mode. Staging mode is automatically turned on if WPT_STAGING_MODE constant is defined.

## Auto-generated Example

```php
add_filter(
   'wpt_staging_mode',
    function(
        bool $staging_mode,
        int|bool $auth,
        int $id,
        string $service
    ) {
        // Your code here.
        return $staging_mode;
    },
    10,
    4
);
```

## Parameters

- *`bool`* `$staging_mode` True to enable staging mode.
- *`int|bool`* `$auth` Current author.
- *`int`* `$id` Post ID.
- *`string`* `$service` Service being put into staging.

## Returns

`bool` 

## Files

- [src/services/mastodon/post.php:98](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/mastodon/post.php#L98)
```php
apply_filters( 'wpt_staging_mode', false, $auth, $id, 'mastodon' )
```

- [src/services/bluesky/post.php:145](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/bluesky/post.php#L145)
```php
apply_filters( 'wpt_staging_mode', false, $auth, $id, 'bluesky' )
```

- [src/services/x/post.php:89](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/x/post.php#L89)
```php
apply_filters( 'wpt_staging_mode', false, $auth, $id, 'x' )
```



[← All Hooks](Hooks)
