
Add a new template tag placeholder.

## Auto-generated Example

```php
add_filter(
   'wpt_tags',
    function( array array ) {
        // Your code here.
        return array;
    }
);
```

## Parameters

- *`array`* `array` $tags Array of strings for each tag, e.g. 'blog' for #blog#. Other variable names: `$string_list`

## Returns

`array` 

## Files

- [src/wpt-truncate.php:396](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-truncate.php#L396)
```php
apply_filters( 'wpt_tags', array( 'url', 'title', 'blog', 'post', 'category', 'categories', 'date', 'author', 'displayname', 'tags', 'modified', 'reference', 'account', '@', 'cat_desc', 'longurl' ) )
```



[← All Hooks](Hooks)
