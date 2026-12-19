
Filter the URL passed when running a test function.

## Auto-generated Example

```php
add_filter(
   'wptt_shorten_link',
    function(
        string $testurl,
        string $title,
        int|bool $post_ID,
        bool $testing
    ) {
        // Your code here.
        return $testurl;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$testurl` Unshortened test URL.
- *`string`* `$title` Title text to use for URL shortener.
- *`int|bool`* `$post_ID` Post ID. Default false.
- *`bool`* `$testing` In testing mode. Default true.

## Returns

`string` 

## Files

- [src/wpt-truncate.php:433](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L433)
```php
apply_filters( 'wptt_shorten_link', $post['postLink'], $post['postTitle'], $post_ID, false )
```

- [src/wp-to-twitter.php:1090](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1090)
```php
apply_filters( 'wptt_shorten_link', $thispostlink, $thislinkname, false, 'link' )
```

- [src/wpt-functions.php:147](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L147)
```php
apply_filters( 'wptt_shorten_link', $testurl, $title, false, true )
```



[← All Hooks](Hooks)
