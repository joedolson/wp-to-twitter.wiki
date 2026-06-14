
Executes an action after a status is posted successfully.

## Auto-generated Example

```php
add_action(
   'wpt_tweet_posted',
    function(
        object $connection,
        int $id
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`object`* `$connection` The current OAuth connection.
- *`int`* `$id` Post ID for status update.

## Files

- [src/wp-to-twitter.php:606](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L606)
```php
do_action( 'wpt_tweet_posted', $connection, $id )
```



[← All Hooks](Hooks)
