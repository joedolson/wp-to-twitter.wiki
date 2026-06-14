
Filter available shorteners.

## Auto-generated Example

```php
add_filter(
   'wpt_shorteners',
    function(
        array $shorteners,
        int $shortener
    ) {
        // Your code here.
        return $shorteners;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$shorteners` Array of shorteners by ID.
- *`int`* `$shortener` Selected shortener.

## Returns

`array` 

## Files

- [src/wp-to-twitter-shorteners.php:441](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-shorteners.php#L441)
```php
apply_filters( 'wpt_shorteners', $shorteners, $shortener )
```



[← All Hooks](Hooks)
