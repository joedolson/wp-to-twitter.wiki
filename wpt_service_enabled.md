
Filter whether a given post should be sent to a specific service.

## Auto-generated Example

```php
add_filter(
   'wpt_service_enabled',
    function(
        bool $send_to,
        int $post_ID,
        string $service
    ) {
        // Your code here.
        return $send_to;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$send_to` True to send to a service.
- *`int`* `$post_ID` Post ID. False if checking globally.
- *`string`* `$service` Service ID.

## Returns

`bool` 

## Files

- [src/wp-to-twitter.php:354](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L354)
```php
apply_filters( 'wpt_service_enabled', $send_to, $post_ID, $service )
```

- [src/includes/ajax.php:173](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/ajax.php#L173)
```php
apply_filters( 'wpt_service_enabled', $enabled, $post_ID, $service )
```



[← All Hooks](Hooks)
