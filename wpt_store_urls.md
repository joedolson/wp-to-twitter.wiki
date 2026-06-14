## Auto-generated Example

```php
add_filter(
   'wpt_store_urls',
    function(
        bool $true,
        $post_ID,
        string $url
    ) {
        // Your code here.
        return $true;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$true`
- `$post_ID`
- *`string`* `$url`

## Files

- [src/wp-to-twitter-shorteners.php:318](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-shorteners.php#L318)
```php
apply_filters( 'wpt_store_urls', true, $post_ID, $url )
```



[← All Hooks](Hooks)
