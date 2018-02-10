## Index

1. [Examples](https://github.com/aldolat/posts-in-sidebar/wiki/The-Shortcode#examples)
1. [Options of the shortcode](https://github.com/aldolat/posts-in-sidebar/wiki/The-Shortcode#options-of-the-shortcode)

As of version 3.0 the plugin sports a shortcode. The shortcode supports the full range of options as the widget.
Here is a list of examples.

## Examples

### Display a list of n recent posts

```
[pissc]
```

where `n` is the number of posts inserted in "Blog pages show at most" located in your Dashboard > Settings > Reading Settings.

### Display the three most recent posts

```
[pissc number=3]
```

### Display the three most recent posts while ignoring the sticky posts

```
[pissc number=3 ignore_sticky=1]
```

### Display the three most recent posts from the "markup" category and display categories and tags of the posts

```
[pissc number=3 cat="markup" categories=1 tags=1]
```

### Display the three most recent posts from the "markup" category and customize the "Read more" link text

```
[pissc number=3 cat="markup" the_more="Read the full post &rarr;"]
```

### Display the two most recent posts with "Books" post type and display all the taxonomies (custom and WordPress standard)

```
[pissc post_type=books number=2 display_custom_tax=1 categories=1 tags=1]
```

## Options of the shortcode

You can use these options the customize the output of the shortcode.

### Posts retrieving

**post_type**
 Specify the post type to retrieve. Accepted values:

* `any` - Any type of post.
* `post` - The default option, if none is specified.
* `page`
* `attachment`

or any other custom post type.

```
[pissc post_type="page"]
```

**posts_id**
Specify the ID of the post to retrieve. This option supports multiple IDs comma separated, for example:

```
[pissc posts_id=5,29,134]
```

**author**
Specify the author nicename.

```
[pissc author="johndoe"]
```

**author_in**
Specify the author ID. This option supports multiple IDs comma separated, for example:

```
[pissc author_in=3,7,15]
```

**cat**
Specify the category slug. This option supports multiple slugs comma separated, for example:

```
[pissc cat="staff,news,our-works"]
```

To display posts that have all of the categories, use `+` (a plus) between terms, for example:

```
[pissc cat="staff+news+our-works"]
```

**tag**
Specify the tag slug. This option supports multiple slugs comma separated, for example:

```
[pissc tag="staff,news,our-works"]
```

To display posts that have all of the tags, use `+` (a plus) between terms, for example:

```
[pissc cat="staff+news+our-works"]
```

**post_parent_in**
Specify the ID of the post parent of other posts. This option supports multiple IDs comma separated, for example:

```
[pissc post_parent_in=3,7,15]
```

**post_format**
Specify the post format of the posts to retrieve. The post formats list is defined by the theme in use.

```
[pissc post_format="image"]
```

**number**
Specify the number of posts to retrieve.

```
[pissc number=3]
```

A value of `-1` will show all the posts.

**orderby**
Specify the order of the retrieved posts. Accepted values:

* `id` - Order posts by IDs.
* `author` - Order posts by author.
* `title` - Order posts by title.
* `name` - Order posts by name (post slug).
* `date` - Order posts by date. The default option.
* `modified` - Order by last modified date.
* `parent` - Order by post/page parent ID.
* `rand` - Random order.
* `comment_count` - Order by number of comments.
* `menu_order` - Order by Page Order.
* `meta_value` - Order by meta value. Note that `post_meta_key` option must be used (see below).
* `meta_value_num` - Order by meta value if value is numeric. Note that `post_meta_key` option must be used (see below).
* `post__in` - Preserve post ID order given in the `posts_id` option (see above).

**order**
Specify the ascending or descending order of the 'orderby' option. Accepted values:

* `ASC` - Ascending order. The default option.
* `DESC` - Descending order.

**offset_number**
Specify the number of post to displace or pass over. The 'offset' parameter is ignored when `number=-1` (show all posts) is used.

```
[pissc offset_number=5]
```

**post_status**
Specify the post status of the posts to retrieve. Possible values:

* `publish` - Viewable by everyone. The default option.
* `future` - Scheduled to be published in a future date.
* `draft` - Incomplete post viewable by anyone with proper user level.
* `pending` - Awaiting a user with the publish_posts capability (typically a user assigned the Editor role) to publish.
* `private` - Viewable only to WordPress users at Administrator level.
* `trash` - Posts in the Trash are assigned the trash status.
* `auto-draft` - Revisions that WordPress saves automatically while you are editing.
* `inherit` - Used with a child post (such as Attachments and Revisions) to determine the actual status from the parent post.

Plugins and themes can define other post statuses.

**post_meta_key**
Specify the custom field key.

For example, get posts with custom field `color` regardless of the custom field value:

```
[pissc post_meta_key="color"]
```

**post_meta_val**
Specify the value of the custom field.

For example, get posts with custom field value `green` regardless of the custom field key:

```
[pissc post_meta_val="green"]
```

To get posts with custom field `color` and custom field value `green`:

```
[pissc post_meta_key="color" post_meta_val="green"]
```

**search**
Specify the keyword search to get the posts.

```
[pissc search="words to search"]
```

**ignore_sticky**
Specify if sticky posts will be managed as normal posts. Accepted values:

* `true` - Ignore sticky post status.
* `false` - Do not ignore sticky post status. The default option.

```
[pissc ignore_sticky=true]
```

### Taxonomies

**relation**

**taxonomy_aa**

**field_aa**

**terms_aa**

**operator_aa**

**relation_a**

**taxonomy_ab**

**field_ab**

**terms_ab**

**operator_ab**

**taxonomy_ba**

**field_ba**

**terms_ba**

**operator_ba**

**relation_b**

**taxonomy_bb**

**field_bb**

**terms_bb**

**operator_bb**

### Date query

**date_year**

**date_month**

**date_week**

**date_day**

**date_hour**

**date_minute**

**date_second**

**date_after_year**

**date_after_month**

**date_after_day**

**date_before_year**

**date_before_month**

**date_before_day**

**date_inclusive**

**date_column**


### Posts exclusion

**author_not_in**

**exclude_current_post**

**post_not_in**

**cat_not_in**

**tag_not_in**

**post_parent_not_in**


### The title of the post

**display_title**
**link_on_title**
**title_tooltip**
**arrow**

### The featured image of the post

**display_image**

**image_size**

**image_align**

**image_before_title**

**image_link**

**custom_image_url**

**custom_img_no_thumb**

**image_link_to_post**


### The text of the post

**excerpt**
**exc_length**
**the_more**
**exc_arrow**

### Author, date and comments

**display_author**

**author_text**

**linkify_author**

**gravatar_display**

**gravatar_size**

**gravatar_default**

**gravatar_position**

**display_date**

**date_text**

**linkify_date**

**display_mod_date**

**mod_date_text**

**linkify_mod_date**

**comments**

**comments_text**

**linkify_comments**

**utility_sep**

**utility_after_title**


### The categories of the post

**categories**
**categ_text**
**categ_sep**

### The tags of the post

**tags**
**tags_text**
**hashtag**
**tag_sep**

### The custom taxonomies of the post

**display_custom_tax**
**term_hashtag**
**term_sep**

### The custom field

**custom_field**

**custom_field_txt**

**meta**

**custom_field_count**

**custom_field_hellip**

**custom_field_key**

**custom_field_sep**


### The link to the archive

**archive_link**

**link_to**

**tax_name**

**tax_term_name**

**archive_text**


### When no posts found

**nopost_text**

### Styles

**margin_unit**

**intro_margin**

**title_margin**

**side_image_margin**

**bottom_image_margin**

**excerpt_margin**

**utility_margin**

**categories_margin**

**tags_margin**

**terms_margin**

**custom_field_margin**

**archive_margin**

**noposts_margin**


### Extras

**list_element**

**remove_bullets**


### Debug

**debug_query**

**debug_params**

**debug_query_number**
