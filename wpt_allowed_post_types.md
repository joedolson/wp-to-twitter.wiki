
Return array of post types that can be sent as status updates.

## Auto-generated Example

```php
add_filter(
   'wpt_allowed_post_types',
    function(
        array $types,
        array $post_type_settings
    ) {
        // Your code here.
        return $types;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$types` Array of post type names enabled for status updates either when editing or publishing.
- *`array`* `$post_type_settings` Multidimensional array of post types and post type settings.

## Returns

`array` 

## Files

- [src/wp-to-twitter.php:1307](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1307)
```php
apply_filters( 'wpt_allowed_post_types', $allowed_types, $post_type_settings )
```



[← All Hooks](Hooks)
