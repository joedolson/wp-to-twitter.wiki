
Customize the URL shortening of a link in the link manager.

## Auto-generated Example

```php
add_filter(
   'wptt_shorten_link',
    function(
        string $thispostlink,
        string $thislinkname,
        int $post_ID,
        bool $test
    ) {
        // Your code here.
        return $thispostlink;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$thispostlink` The passed bookmark link.
- *`string`* `$thislinkname` The provided link title.
- *`int`* `$post_ID` The post ID.
- *`bool`* `$test` False because this is not a test cycle.

## Returns

`string` 

## Files

- [src/wpt-functions.php:228](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L228)
```php
apply_filters( 'wptt_shorten_link', $testurl, $title, false, true )
```

- [src/wpt-truncate.php:433](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L433)
```php
apply_filters( 'wptt_shorten_link', $post['postLink'], $post['postTitle'], $post_ID, false )
```

- [src/wp-to-twitter.php:1099](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1099)
```php
apply_filters( 'wptt_shorten_link', $thispostlink, $thislinkname, false, 'link' )
```



[← All Hooks](Hooks)
