
Change the default tag character. Default '#'.

## Auto-generated Example

```php
add_filter(
   'wpt_tag_default',
    function(
        string $char,
        int $t_id
    ) {
        // Your code here.
        return $char;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$char` Character used to convert tags into hashtags.
- *`int`* `$t_id` Term ID.

## Returns

`string` 

## Files

- [src/includes/post-info.php:250](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/post-info.php#L250)
```php
apply_filters( 'wpt_tag_default', '#', $t_id )
```



[← All Hooks](Hooks)
