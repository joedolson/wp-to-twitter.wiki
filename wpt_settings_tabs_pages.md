
Filter the array of tabs representings settings pages.

## Auto-generated Example

```php
add_filter(
   'wpt_settings_tabs_pages',
    function(
        array,
        string $current
    ) {
        // Your code here.
        return array;
    },
    10,
    2
);
```

## Parameters

- `array` $pages Array of pages with `[ 'key' => 'title' ]`. Other variable names: `$pages`
- *`string`* `$current` Array key of current page.

## Returns

`array` 

## Files

- [src/wpt-functions.php:347](https://github.com/joedolson/wp-to-twitter/blob/master/src/wpt-functions.php#L347)
```php
apply_filters( 'wpt_settings_tabs_pages', $pages, $current )
```



[← All Hooks](Hooks)
