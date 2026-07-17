
Return true if auto tweeting of old posts is enabled.

## Auto-generated Example

```php
add_filter(
   'wpt_auto_tweet_allowed',
    function(
        bool $return,
        int $post_id
    ) {
        // Your code here.
        return $return;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$return` true if enabled.
- *`int`* `$post_id` Post ID.

## Returns

`bool` 

## Files

- [src/wp-to-twitter.php:1464](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L1464)
```php
apply_filters( 'wpt_auto_tweet_allowed', $return, $post_id )
```



[← All Hooks](Hooks)
