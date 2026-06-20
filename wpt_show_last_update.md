
Disable the admin notice that shows the last sent update.

## Auto-generated Example

```php
add_filter(
   'wpt_show_last_update',
    function( bool $show ) {
        // Your code here.
        return $show;
    }
);
```

## Parameters

- *`bool`* `$show` true to show; false to hide.

## Returns

`bool` 

## Files

- [src/wpt-functions.php:311](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L311)
```php
apply_filters( 'wpt_show_last_update', true )
```



[← All Hooks](Hooks)
