
Filter the default utm_source argument in link analytics.

## Auto-generated Example

```php
add_filter(
   'wpt_analytics_arguments',
    function(
        array string,
        $post_ID
    ) {
        // Your code here.
        return string;
    },
    10,
    2
);
```

## Parameters

- *`array`* `string` $source Default 'twitter'. Other variable names: `$string_list`
- `$post_ID`

## Returns

`string` 

## Files

- [src/wp-to-twitter-shorteners.php:93](https://github.com/joedolson/wp-to-twitter/blob/master/src/wp-to-twitter-shorteners.php#L93)
```php
apply_filters(
					'wpt_analytics_arguments',
					array(
						'utm_campaign' => $campaign,
						'utm_medium'   => $medium,
						'utm_source'   => $source,
					),
					$post_ID
				)
```



[← All Hooks](Hooks)
