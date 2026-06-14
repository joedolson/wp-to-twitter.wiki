
Filter the max length array used for calculating status update truncation.

## Auto-generated Example

```php
add_filter(
   'wpt_max_length',
    function(
        array $values,
        $service
    ) {
        // Your code here.
        return $values;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$values` Array with various values used for calculating how long your status update can be.
- `$service`

## Returns

`array` 

## Files

- [src/wpt-truncate.php:47](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L47)
```php
apply_filters( 'wpt_max_length', $values, $service )
```



[← All Hooks](Hooks)
