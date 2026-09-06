
Turn on staging mode. Staging mode is automatically turned on if WPT_STAGING_MODE constant is defined.

## Auto-generated Example

```php
add_filter(
   'wpt_staging_mode',
    function(
        bool $staging_mode,
        int|bool $auth,
        int $post_ID,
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
- *`int`* `$post_ID` Post ID.
- *`string`* `$service` Service being put into staging.

## Returns

`bool` 

## Files

- [src/services/mastodon/post.php:98](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/mastodon/post.php#L98)
```php
apply_filters( 'wpt_staging_mode', false, $auth, $post_ID, 'mastodon' )
```

- [src/services/x/post.php:89](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/x/post.php#L89)
```php
apply_filters( 'wpt_staging_mode', false, $auth, $post_ID, 'x' )
```

- [src/services/bluesky/post.php:147](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/bluesky/post.php#L147)
```php
apply_filters( 'wpt_staging_mode', false, $auth, $post_ID, 'bluesky' )
```



[← All Hooks](Hooks)
