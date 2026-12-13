
Filter whether this post should upload media.

## Auto-generated Example

```php
add_filter(
   'wpt_upload_media',
    function(
        bool $upload,
        int $post_ID
    ) {
        // Your code here.
        return $upload;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$upload` True to allow this post to upload media.
- *`int`* `$post_ID` Post ID.

## Returns

`bool` 

## Files

- [src/includes/media.php:149](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/media.php#L149)
```php
apply_filters( 'wpt_upload_media', $return, $post_ID )
```



[← All Hooks](Hooks)
