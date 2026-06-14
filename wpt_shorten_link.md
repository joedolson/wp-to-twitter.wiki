
Make modifications to URLs prior to shortening.

## Auto-generated Example

```php
add_filter(
   'wpt_shorten_link',
    function(
        string $url,
        string $shortener,
        int $post_ID
    ) {
        // Your code here.
        return $url;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$url` Full permalink URL to post.
- *`string`* `$shortener` Shortener selected in settings.
- *`int`* `$post_ID` Post ID.

## Returns

`string` 

## Files

- [src/wp-to-twitter-shorteners.php:50](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-shorteners.php#L50)
```php
apply_filters( 'wpt_shorten_link', $url, $shortener, $post_ID )
```



[← All Hooks](Hooks)
