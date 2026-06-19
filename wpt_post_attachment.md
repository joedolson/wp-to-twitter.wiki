
Filter the attachment ID to post with a status update.

## Auto-generated Example

```php
add_filter(
   'wpt_post_attachment',
    function(
        int $attachment_id,
        int $post_ID
    ) {
        // Your code here.
        return $attachment_id;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$attachment_id` Attachment ID.
- *`int`* `$post_ID` Post ID.

## Returns

`int|bool` 

## Files

- [src/wpt-functions.php:771](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L771)
```php
apply_filters( 'wpt_post_attachment', $attachment_id, $post_ID )
```



[← All Hooks](Hooks)
