
Executes an action after a status is posted successfully.

## Auto-generated Example

```php
add_action(
   'wpt_tweet_posted',
    function(
        object $connection,
        int $post_ID
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`object`* `$connection` The current OAuth connection.
- *`int`* `$post_ID` Post ID for status update.

## Files

- [src/wp-to-twitter.php:607](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L607)
```php
do_action( 'wpt_tweet_posted', $connection, $post_ID )
```



[← All Hooks](Hooks)
