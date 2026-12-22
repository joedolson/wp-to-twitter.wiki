
Change the taxonomy used by default to generate post tags. Array of terms attached to post.

## Auto-generated Example

```php
add_filter(
   'wpt_hash_source',
    function(
        array $tags,
        int $post_ID
    ) {
        // Your code here.
        return $tags;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$tags` Array of post terms.
- *`int`* `$post_ID` Post ID.

## Returns

`array` 

## Files

- [src/includes/post-info.php:189](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/post-info.php#L189)
```php
apply_filters( 'wpt_hash_source', $tags, $post_ID )
```



[← All Hooks](Hooks)
