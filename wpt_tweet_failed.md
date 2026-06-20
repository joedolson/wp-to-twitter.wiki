
Executes an action after posting a status fails.

## Auto-generated Example

```php
add_action(
   'wpt_tweet_failed',
    function(
        object $connection,
        int $post_ID,
        string $error
    ) {
        // Your code here.
    },
    10,
    3
);
```

## Parameters

- *`object`* `$connection` The current OAuth connection.
- *`int`* `$post_ID` Post ID for status update.
- *`string`* `$error` Error message returned.

## Files

- [src/wp-to-twitter.php:596](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L596)
```php
do_action( 'wpt_tweet_failed', $connection, $post_ID, $notice )
```



[← All Hooks](Hooks)
