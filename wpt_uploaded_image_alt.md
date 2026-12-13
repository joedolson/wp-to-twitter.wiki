
Add alt attributes to uploaded images.

## Auto-generated Example

```php
add_filter(
   'wpt_uploaded_image_alt',
    function(
        string $alt_text,
        int $attachment
    ) {
        // Your code here.
        return $alt_text;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$alt_text` Text stored in media library as alt.
- *`int`* `$attachment` Attachment ID.

## Returns

`string` 

## Files

- [src/services/x/class-wpt-twitteroauth.php:327](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/x/class-wpt-twitteroauth.php#L327)
```php
apply_filters( 'wpt_uploaded_image_alt', $alt_text, $attachment )
```

- [src/services/bluesky/post.php:56](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/bluesky/post.php#L56)
```php
apply_filters( 'wpt_uploaded_image_alt', $alt_text, $attachment )
```

- [src/services/mastodon/post.php:49](https://github.com/joedolson/wp-to-twitter/blob/master/src/services/mastodon/post.php#L49)
```php
apply_filters( 'wpt_uploaded_image_alt', $alt_text, $attachment )
```



[← All Hooks](Hooks)
