
Filter to allow Duplicate Posts plugin to copy XPoster meta data when a post is duplicated.

## Auto-generated Example

```php
add_filter(
   'wpt_allow_copy_meta',
    function( bool $disable ) {
        // Your code here.
        return $disable;
    }
);
```

## Parameters

- *`bool`* `$disable` True to allow meta to be copied. Default false.

## Returns

`bool` 

## Files

- [src/wpt-functions.php:1142](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L1142)
```php
apply_filters( 'wpt_allow_copy_meta', false )
```



[← All Hooks](Hooks)
