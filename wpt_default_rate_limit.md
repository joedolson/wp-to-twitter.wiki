
Filter the default rate limit.

## Auto-generated Example

```php
add_filter(
   'wpt_default_rate_limit',
    function(
        int $limit,
        int|bool $term
    ) {
        // Your code here.
        return $limit;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$limit` Integer number of posts allowed.
- *`int|bool`* `$term` Term ID or false for default value.

## Returns

`int` 

## Files

- [src/wpt-rate-limiting.php:115](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-rate-limiting.php#L115)
```php
apply_filters( 'wpt_default_rate_limit', $limit, $term )
```



[← All Hooks](Hooks)
