
Filter the space separated list of category names in #cats#.

## Auto-generated Example

```php
add_filter(
   'wpt_twitter_category_names',
    function( array $cats ) {
        // Your code here.
        return $cats;
    }
);
```

## Parameters

- *`array`* `$cats` Array of category names attached to this status update.

## Returns

`array` 

## Files

- [src/includes/post-info.php:63](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/post-info.php#L63)
```php
apply_filters( 'wpt_twitter_category_names', $cats )
```



[← All Hooks](Hooks)
