
Filter the space separated list of category descriptions in #cat_descs#.

## Auto-generated Example

```php
add_filter(
   'wpt_twitter_category_descs',
    function( array $cats ) {
        // Your code here.
        return $cats;
    }
);
```

## Parameters

- *`array`* `$cats` Array of category descriptions attached to this status update.

## Returns

`array` 

## Files

- [src/includes/post-info.php:73](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/post-info.php#L73)
```php
apply_filters( 'wpt_twitter_category_descs', $cat_descs )
```



[← All Hooks](Hooks)
