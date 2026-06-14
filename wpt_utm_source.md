
Filter the default utm_source argument in link analytics.

## Auto-generated Example

```php
add_filter(
   'wpt_utm_source',
    function( string string ) {
        // Your code here.
        return string;
    }
);
```

## Parameters

- *`string`* `string` $source Default 'twitter'. Other variable names: `$twitter`

## Returns

`string` 

## Files

- [src/wp-to-twitter-shorteners.php:94](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-shorteners.php#L94)
```php
apply_filters( 'wpt_utm_source', 'twitter' )
```



[← All Hooks](Hooks)
