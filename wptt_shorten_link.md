
Customize the URL shortening of a link in the link manager.

## Auto-generated Example

```php
add_filter(
   'wptt_shorten_link',
    function(
        string $thispostlink,
        string $thislinkname,
        int|bool $post_ID,
        bool $testing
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
- *`int|bool`* `$post_ID` Post ID. Default false.
- *`bool`* `$testing` In testing mode. Default true.

## Returns

`string` 

## Files

- [src/wpt-truncate.php:433](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L433)
```php
apply_filters( 'wptt_shorten_link', $post['postLink'], $post['postTitle'], $post_ID, false )
```

- [src/wpt-functions.php:147](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L147)
```php
apply_filters( 'wptt_shorten_link', $testurl, $title, false, true )
```

- [src/wp-to-twitter.php:1087](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1087)
```php
apply_filters( 'wptt_shorten_link', $thispostlink, $thislinkname, false, 'link' )
```



[← All Hooks](Hooks)
