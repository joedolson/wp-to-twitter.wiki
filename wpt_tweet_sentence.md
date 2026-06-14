
Filter a template prior to parsing tags.

## Auto-generated Example

```php
add_filter(
   'wpt_tweet_sentence',
    function(
        string $update,
        int $post_ID
    ) {
        // Your code here.
        return $update;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$update` Template for this status update.
- *`int`* `$post_ID` Post ID.

## Returns

`string` 

## Files

- [src/wpt-truncate.php:122](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L122)
```php
apply_filters( 'wpt_tweet_sentence', $update, $post_ID )
```



[← All Hooks](Hooks)
