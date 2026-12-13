
Filter the value of a custom template tag.

## Auto-generated Example

```php
add_filter(
   'wpt_custom_tag',
    function(
        string $tag_value,
        int $post_ID
    ) {
        // Your code here.
        return $tag_value;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$tag_value` The output for a custom tag. Default empty.
- *`int`* `$post_ID` The post ID.

## Returns

`string` 

## Files

- [src/wpt-truncate.php:529](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L529)
```php
apply_filters( 'wpt_custom_tag', '', $post_ID )
```



[← All Hooks](Hooks)
