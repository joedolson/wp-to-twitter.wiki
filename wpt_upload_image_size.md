
Filter the uploaded image size.

## Auto-generated Example

```php
add_filter(
   'wpt_upload_image_size',
    function( string ) {
        // Your code here.
        return string;
    }
);
```

## Parameters

- `string` $size Name of size targeted for upload. Default 'large' if exists. Other variable names: `$size`

## Returns

`string` 

## Files

- [src/includes/media.php:37](https://github.com/joedolson/wp-to-twitter/blob/master/src/includes/media.php#L37)
```php
apply_filters( 'wpt_upload_image_size', $size )
```



[← All Hooks](Hooks)
