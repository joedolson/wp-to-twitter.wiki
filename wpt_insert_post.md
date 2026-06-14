
Runs when post data is inserted.

## Auto-generated Example

```php
add_action(
   'wpt_insert_post',
    function(
        array $_POST,
        int $id
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`array`* `$_POST` Unaltered POST data.
- *`int`* `$id` Post ID

## Files

- [src/wp-to-twitter.php:1161](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1161)
```php
do_action( 'wpt_insert_post', $_POST, $id )
```



[← All Hooks](Hooks)
