
Filter the printed message after updating XPoster settings.

## Auto-generated Example

```php
add_filter(
   'wpt_settings',
    function(
        string $message,
        array $post
    ) {
        // Your code here.
        return $message;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$message` Response after saving settings.
- *`array`* `$post` POST data, unsanitized, after nonce verification.

## Files

- [src/wp-to-twitter-manager.php:274](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-manager.php#L274)
```php
apply_filters( 'wpt_settings', $message, $_POST )
```



[← All Hooks](Hooks)
