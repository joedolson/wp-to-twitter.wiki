
Filter the output of a custom field template tag. Custom field tags are marked with `[[$field]]`.

## Auto-generated Example

```php
add_filter(
   'wpt_custom_shortcode',
    function(
        string $value,
        int $post_ID,
        string $field
    ) {
        // Your code here.
        return $value;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$value` Returned singular value of a post meta field, tags stripped.
- *`int`* `$post_ID` Post ID.
- *`string`* `$field` Post meta field name.

## Returns

`string` 

## Files

- [src/wpt-truncate.php:588](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L588)
```php
apply_filters( 'wpt_custom_shortcode', $value, $post_ID, $field )
```



[← All Hooks](Hooks)
