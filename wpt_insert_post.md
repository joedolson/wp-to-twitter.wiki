
Runs when post data is inserted.

## Auto-generated Example

```php
add_action(
   'wpt_insert_post',
    function(
        array $_POST,
        int $post_ID
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`array`* `$_POST` Unaltered POST data.
- *`int`* `$post_ID` Post ID

## Files

- [src/wp-to-twitter.php:1310](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1310)
```php
do_action( 'wpt_insert_post', $_POST, $post_ID )
```



[← All Hooks](Hooks)
