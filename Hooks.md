
## ajax.php

- [`wpt_service_enabled`](wpt_service_enabled) Filter whether a given post should be sent to a specific service.

## media.php

- [`wpt_upload_image_size`](wpt_upload_image_size) Filter the uploaded image size.
- [`wpt_upload_media`](wpt_upload_media) Filter whether this post should upload media.

## metabox.php

- [`wpt_after_meta_template_box`](wpt_after_meta_template_box) Generate fields after the custom template box in the meta box.
- [`wpt_authors_tab`](wpt_authors_tab) Render actions relevant only when multiple users are enabled.
- [`wpt_custom_tab`](wpt_custom_tab) Display the custom tab container in XPoster Pro.
- [`wpt_notes_tab`](wpt_notes_tab)
- [`wpt_user_text`](wpt_user_text)

## post-info.php

- [`the_title`](the_title)
- [`wpt_hash_source`](wpt_hash_source) Change the taxonomy used by default to generate post tags. Array of terms attached to post.
- [`wpt_post_info`](wpt_post_info) Filters post array to insert custom data that can be used in status update process.
- [`wpt_tag_default`](wpt_tag_default) Change the default tag character. Default '#'.
- [`wpt_twitter_category_descs`](wpt_twitter_category_descs) Filter the space separated list of category descriptions in #cat_descs#.
- [`wpt_twitter_category_names`](wpt_twitter_category_names) Filter the space separated list of category names in #cats#.

## post.php

- [`wpt_do_bluesky_post`](wpt_do_bluesky_post) Filter the approval to send a Bluesky post.
- [`wpt_do_toot`](wpt_do_toot) Filter the approval to send a Mastodon Toot.
- [`wpt_do_tweet`](wpt_do_tweet) Filter the approval to send a Tweet.
- [`wpt_filter_bluesky_status`](wpt_filter_bluesky_status) Filter status array for Bluesky.
- [`wpt_filter_mastodon_status`](wpt_filter_mastodon_status) Filter status array for Mastodon.
- [`wpt_staging_mode`](wpt_staging_mode) Turn on staging mode. Staging mode is automatically turned on if WPT_STAGING_MODE constant is defined.
- [`wpt_uploaded_image_alt`](wpt_uploaded_image_alt) Add alt attributes to uploaded images.

## wp-to-twitter-manager.php

- [`pre_option_link_manager_enabled`](pre_option_link_manager_enabled)
- [`wpt_exclude_post_types`](wpt_exclude_post_types) Exclude post types from the list of available types to post to X.com.
- [`wpt_settings`](wpt_settings) Filter the printed message after updating XPoster settings.

## wp-to-twitter-shorteners.php

- [`wpt_analytics_arguments`](wpt_analytics_arguments) Filter the default utm_source argument in link analytics.
- [`wpt_do_shortening`](wpt_do_shortening) Apply a custom shortener to your status update. Return false to allow the settings to parse the URL or a URL to shortcircuit plugin settings.
- [`wpt_save_shortener_settings`](wpt_save_shortener_settings)
- [`wpt_shorten_link`](wpt_shorten_link) Make modifications to URLs prior to shortening.
- [`wpt_shorteners`](wpt_shorteners) Filter available shorteners.
- [`wpt_store_url`](wpt_store_url)
- [`wpt_store_urls`](wpt_store_urls)
- [`wpt_utm_medium`](wpt_utm_medium) Filter the default utm_medium argument in link analytics.
- [`wpt_utm_source`](wpt_utm_source) Filter the default utm_source argument in link analytics.

## wp-to-twitter.php

- [`wpt_allowed_post_types`](wpt_allowed_post_types) Return array of post types that can be sent as status updates.
- [`wpt_auto_tweet_allowed`](wpt_auto_tweet_allowed) Return true if auto tweeting of old posts is enabled.
- [`wpt_filter_post_data`](wpt_filter_post_data) Return true to block this post based on POST data. Default false.
- [`wpt_filter_terms`](wpt_filter_terms)
- [`wpt_insert_post`](wpt_insert_post) Runs when post data is inserted.
- [`wpt_override_block_status`](wpt_override_block_status) Filter to override the default send status for a post.
- [`wpt_post_to_service`](wpt_post_to_service) Execute an action when a status update is executed.
- [`wpt_recent_tweet_threshold`](wpt_recent_tweet_threshold) Modify the expiration window for recent status updates.
- [`wpt_should_block_status`](wpt_should_block_status) Apply filters against this post to determine whether it should be allowed to be sent.
- [`wpt_tweet_failed`](wpt_tweet_failed) Executes an action after posting a status fails.
- [`wpt_tweet_posted`](wpt_tweet_posted) Executes an action after a status is posted successfully.
- [`wpt_tweet_this_edit`](wpt_tweet_this_edit) Filter whether a post defaults to send updates on edit.

## wpt-functions.php

- [`wpt_allow_copy_meta`](wpt_allow_copy_meta) Filter to allow Duplicate Posts plugin to copy XPoster meta data when a post is duplicated.
- [`wpt_edit_sensitivity`](wpt_edit_sensitivity) Filter the sensitivity used to distinguish between new posts and edits.
- [`wpt_post_attachment`](wpt_post_attachment) Filter the attachment ID to post with a status update.
- [`wpt_settings_tabs_pages`](wpt_settings_tabs_pages) Filter the array of tabs representings settings pages.
- [`wpt_show_last_update`](wpt_show_last_update) Disable the admin notice that shows the last sent update.
- [`wpt_use_featured_image`](wpt_use_featured_image) Filter whether a post should use its featured image to post with a status update.
- [`wptt_shorten_link`](wptt_shorten_link) Customize the URL shortening of a link in the link manager.

## wpt-rate-limiting.php

- [`wpt_default_rate_limit`](wpt_default_rate_limit) Filter the default rate limit.
- [`wpt_rate_limit_taxonomies`](wpt_rate_limit_taxonomies)

## wpt-truncate.php

- [`wpt_custom_shortcode`](wpt_custom_shortcode) Filter the output of a custom field template tag. Custom field tags are marked with `[[$field]]`.
- [`wpt_custom_tag`](wpt_custom_tag) Filter the value of a custom template tag.
- [`wpt_custom_truncate`](wpt_custom_truncate) Filter a status update template after all content checks are completed.
- [`wpt_filter_truncated_value`](wpt_filter_truncated_value) Filter a template tag value after truncation. If a value like an excerpt or post content has been truncated, you can modify the output using this filter.
- [`wpt_max_length`](wpt_max_length) Filter the max length array used for calculating status update truncation.
- [`wpt_status`](wpt_status)
- [`wpt_tags`](wpt_tags) Add a new template tag placeholder.
- [`wpt_tweet_sentence`](wpt_tweet_sentence) Filter a template prior to parsing tags.
- [`wpt_user_meta_shortcode`](wpt_user_meta_shortcode) Filter custom user meta. User meta tags are marked with `{{$field}}`.
