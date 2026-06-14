
Filter the default utm_medium argument in link analytics.

## Auto-generated Example

```php
add_filter(
   'wpt_utm_medium',
    function( string string ) {
        // Your code here.
        return string;
    }
);
```

## Parameters

- *`string`* `string` $medium Default 'twitter'. Other variable names: `$twitter`

## Returns

`string` 

## Files

- [src/wp-to-twitter-shorteners.php:84](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-shorteners.php#L84)
```php
apply_filters( 'wpt_utm_medium', 'twitter' )
```



[← All Hooks](Hooks)
