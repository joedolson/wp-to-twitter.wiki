
Filters post array to insert custom data that can be used in status update process.

## Auto-generated Example

```php
add_filter(
   'wpt_post_info',
    function(
        array $values,
        integer $post_ID
    ) {
        // Your code here.
        return $values;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$values` Existing values.
- *`integer`* `$post_ID` Post ID.

## Returns

`array` $values

## Files

- [src/includes/post-info.php:111](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/post-info.php#L111)
```php
apply_filters( 'wpt_post_info', $values, $post_ID )
```



[← All Hooks](Hooks)
