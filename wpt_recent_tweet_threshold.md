
Modify the expiration window for recent status updates.
This value does flood control, to prevent a runaway process from sending multiple status updates. Default `30` seconds.

## Auto-generated Example

```php
add_filter(
   'wpt_recent_tweet_threshold',
    function( int $expire ) {
        // Your code here.
        return $expire;
    }
);
```

## Parameters

- *`int`* `$expire` Integer representing seconds. How long the transient will exist.

## Returns

`int` 

## Files

- [src/wp-to-twitter.php:311](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter.php#L311)
```php
apply_filters( 'wpt_recent_tweet_threshold', 30 )
```



[← All Hooks](Hooks)
