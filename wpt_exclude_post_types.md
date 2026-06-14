
Exclude post types from the list of available types to post to X.com.

## Auto-generated Example

```php
add_filter(
   'wpt_exclude_post_types',
    function( array $exclusions ) {
        // Your code here.
        return $exclusions;
    }
);
```

## Parameters

- *`array`* `$exclusions` Array of post type name slugs to exclude.

## Returns

`array` 

## Files

- [src/wp-to-twitter-manager.php:316](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-manager.php#L316)
```php
apply_filters( 'wpt_exclude_post_types', $exclusions )
```



[← All Hooks](Hooks)
