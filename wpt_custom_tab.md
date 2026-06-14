
Display the custom tab container in XPoster Pro.

## Auto-generated Example

```php
add_action(
   'wpt_custom_tab',
    function(
        int $post_ID,
        string string
    ) {
        // Your code here.
    },
    10,
    2
);
```

## Parameters

- *`int`* `$post_ID` Post ID.
- *`string`* `string` $visibility 'visible' or 'hidden'. Other variable names: `$visible`, `$hidden`

## Files

- [src/includes/metabox.php:153](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/metabox.php#L153)
```php
do_action( 'wpt_custom_tab', $post->ID, 'visible' )
```

- [src/includes/metabox.php:175](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/metabox.php#L175)
```php
do_action( 'wpt_custom_tab', $post->ID, 'hidden' )
```



[← All Hooks](Hooks)
