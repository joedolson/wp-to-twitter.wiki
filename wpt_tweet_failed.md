
Executes an action after posting a status fails.

## Auto-generated Example

```php
add_action(
   'wpt_tweet_failed',
    function(
        object $connection,
        int $id,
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
- *`int`* `$id` Post ID for status update.
- *`string`* `$error` Error message returned.

## Files

- [src/wp-to-twitter.php:595](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L595)
```php
do_action( 'wpt_tweet_failed', $connection, $id, $notice )
```



[← All Hooks](Hooks)
