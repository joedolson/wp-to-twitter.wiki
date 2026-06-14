## Auto-generated Example

```php
add_filter(
   'wpt_user_text',
    function(
        string $value,
        $status
    ) {
        // Your code here.
        return $value;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$value`
- `$status`

## Files

- [src/includes/metabox.php:56](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/metabox.php#L56)
```php
apply_filters( 'wpt_user_text', '', $status )
```



[← All Hooks](Hooks)
