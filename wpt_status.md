## Auto-generated Example

```php
add_filter(
   'wpt_status',
    function(
        $postTitle,
        $post_ID,
        string $title
    ) {
        // Your code here.
        return $postTitle;
    },
    10,
    3
);
```

## Parameters

- `$postTitle` Other variable names: `$postExcerpt`
- `$post_ID`
- *`string`* `$title` Other variable names: `$post`

## Files

- [src/wpt-truncate.php:439](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L439)
```php
apply_filters( 'wpt_status', $post['postTitle'], $post_ID, 'title' )
```

- [src/wpt-truncate.php:444](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L444)
```php
apply_filters( 'wpt_status', $post['postExcerpt'], $post_ID, 'post' )
```



[← All Hooks](Hooks)
