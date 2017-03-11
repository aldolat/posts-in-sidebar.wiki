## Index ##

1. [The default options of the main function](https://github.com/aldolat/posts-in-sidebar/wiki/Advanced-Use#the-default-options-of-the-main-function)
1. [Filtering the output](https://github.com/aldolat/posts-in-sidebar/wiki/Advanced-Use#filtering-the-output)
1. [Using the shortcode](https://github.com/aldolat/posts-in-sidebar/wiki/Advanced-Use#using-the-shortcode)
1. [The "Get posts from taxonomy using custom field" option](https://github.com/aldolat/posts-in-sidebar/wiki/Advanced-Use#the-get-posts-from-taxonomy-using-custom-field-option)

## The default options of the main function ##

As of version 1.21, these are the default options of the main function `pis_posts_in_sidebar()`:

```
$defaults = array(
	// The custom container class
	'container_class'     => '',

	// The title of the widget
	'title'               => __( 'Posts', 'posts-in-sidebar' ),
	'title_link'          => '',
	'intro'               => '',

	// Posts retrieving
	'post_type'           => 'post',    // post, page, attachment, or any custom post type
	'posts_id'            => '',        // Post/Pages IDs, comma separated
	'author'              => '',        // Author nicename
	'author_in'           => '',        // Author IDs
	'cat'                 => '',        // Category slugs, comma separated
	'tag'                 => '',        // Tag slugs, comma separated
	'post_parent_in'      => '',
	'post_format'         => '',
	'number'              => get_option( 'posts_per_page' ),
	'orderby'             => 'date',
	'order'               => 'DESC',
	'offset_number'       => '',
	'post_status'         => 'publish',
	'post_meta_key'       => '',
	'post_meta_val'       => '',
	/* The 's' (search) parameter must be not declared or must be empty
	 * otherwise it will break sticky posts.
	 */
	'search'              => NULL,
	'ignore_sticky'       => false,
	/* This is the category of the single post
	 * where we'll get posts from.
	 */
	'get_from_same_cat'   => false,
	'number_same_cat'     => '',
	'title_same_cat'      => '',
	/* This is the author of the single post
	 * where we'll get posts from.
	 */
	'get_from_same_author'=> false,
	'number_same_author'  => '',
	'title_same_author'   => '',
	/* This is the custom field
	 * to be used when on single post
	 */
	'get_from_custom_fld' => false,
	's_custom_field_key'  => '',
	's_custom_field_tax'  => '',
	'number_custom_field' => '',
	'title_custom_field'  => '',

	// Taxonomies
	'relation'            => '',

	'taxonomy_aa'         => '',
	'field_aa'            => 'slug',
	'terms_aa'            => '',
	'operator_aa'         => 'IN',

	'relation_a'          => '',

	'taxonomy_ab'         => '',
	'field_ab'            => 'slug',
	'terms_ab'            => '',
	'operator_ab'         => 'IN',

	'taxonomy_ba'         => '',
	'field_ba'            => 'slug',
	'terms_ba'            => '',
	'operator_ba'         => 'IN',

	'relation_b'          => '',

	'taxonomy_bb'         => '',
	'field_bb'            => 'slug',
	'terms_bb'            => '',
	'operator_bb'         => 'IN',

	// Date query
	'date_year'           => '',
	'date_month'          => '',
	'date_week'           => '',
	'date_day'            => '',
	'date_hour'           => '',
	'date_minute'         => '',
	'date_second'         => '',
	'date_after_year'     => '',
	'date_after_month'    => '',
	'date_after_day'      => '',
	'date_before_year'    => '',
	'date_before_month'   => '',
	'date_before_day'     => '',
	'date_inclusive'      => false,
	'date_column'         => '',

	// Posts exclusion
	'author_not_in'       => '',
	'exclude_current_post'=> false,
	'post_not_in'         => '',
	'cat_not_in'          => '',        // Category ID, comma separated
	'tag_not_in'          => '',        // Tag ID, comma separated
	'post_parent_not_in'  => '',

	// The title of the post
	'display_title'       => true,
	'link_on_title'       => true,
	'title_tooltip'       => __( 'Permalink to', 'posts-in-sidebar' ),
	'arrow'               => false,

	// The featured image of the post
	'display_image'       => false,
	'image_size'          => 'thumbnail',
	'image_align'         => 'no_change',
	'image_before_title'  => false,
	'image_link'          => '',
	'custom_image_url'    => '',
	'custom_img_no_thumb' => true,
	'image_link_to_post'  => true,

	// The text of the post
	'excerpt'             => 'excerpt', // can be "full_content", "rich_content", "content", "more_excerpt", "excerpt", "none"
	'exc_length'          => 20,        // In words
	'the_more'            => __( 'Read more&hellip;', 'posts-in-sidebar' ),
	'exc_arrow'           => false,

	// Author, date and comments
	'display_author'      => false,
	'author_text'         => __( 'By', 'posts-in-sidebar' ),
	'linkify_author'      => false,
	'gravatar_display'    => false,
	'gravatar_size'       => 32,
	'gravatar_default'    => '',
	'gravatar_position'   => 'next_author',
	'display_date'        => false,
	'date_text'           => __( 'Published on', 'posts-in-sidebar' ),
	'linkify_date'        => false,
	'display_mod_date'    => false,
	'mod_date_text'       => __( 'Modified on', 'posts-in-sidebar' ),
	'linkify_mod_date'    => false,
	'comments'            => false,
	'comments_text'       => __( 'Comments:', 'posts-in-sidebar' ),
	'linkify_comments'    => true,
	'utility_sep'         => '|',
	'utility_after_title' => false,

	// The categories of the post
	'categories'          => false,
	'categ_text'          => __( 'Category:', 'posts-in-sidebar' ),
	'categ_sep'           => ',',

	// The tags of the post
	'tags'                => false,
	'tags_text'           => __( 'Tags:', 'posts-in-sidebar' ),
	'hashtag'             => '#',
	'tag_sep'             => '',

	// The custom taxonomies of the post
	'display_custom_tax'  => false,
	'term_hashtag'        => '',
	'term_sep'            => ',',

	// The custom field
	'custom_field'        => false,
	'custom_field_txt'    => '',
	'meta'                => '',
	'custom_field_count'  => '',  // In characters.
	'custom_field_hellip' => '&hellip;',
	'custom_field_key'    => false,
	'custom_field_sep'    => ':',

	// The link to the archive
	'archive_link'        => false,
	'link_to'             => 'category',
	'tax_name'            => '',
	'tax_term_name'       => '',
	'archive_text'        => __( 'Display all posts', 'posts-in-sidebar' ),

	// When no posts found
	'nopost_text'         => __( 'No posts yet.', 'posts-in-sidebar' ),
	'hide_widget'         => false,

	// Styles
	'margin_unit'         => 'px',
	'intro_margin'        => NULL,
	'title_margin'        => NULL,
	'side_image_margin'   => NULL,
	'bottom_image_margin' => NULL,
	'excerpt_margin'      => NULL,
	'utility_margin'      => NULL,
	'categories_margin'   => NULL,
	'tags_margin'         => NULL,
	'terms_margin'        => NULL,
	'custom_field_margin' => NULL,
	'archive_margin'      => NULL,
	'noposts_margin'      => NULL,
	'custom_styles'       => '',

	// Extras
	'list_element'        => 'ul',
	'remove_bullets'      => false,

	// Cache
	'cached'              => false,
	'cache_time'          => 3600,
	'widget_id'           => '',

	// Debug
	'debug_query'         => false,
	'debug_params'        => false,
	'debug_query_number'  => false,
);
```

If you want to use the main function directly in your PHP files, you can use this form:

```
if ( function_exists( 'pis_posts_in_sidebar' ) ) {
	$args = array(
		'number'   => 3,
		'comments' => true,
		// Add here the other options to change.
	);
	pis_posts_in_sidebar( $args );
}
```

## Filtering the output ##

The output of _Posts in Sidebar_ can be filtered (i.e. changed) in some points. There are multiple hooks for filters added in the code.

### Hooks for single classes ###

```
pis_intro_class
pis_ul_class
pis_li_class
pis_title_class
pis_title_link_class
pis_arrow_class
pis_excerpt_class
pis_thumbnail_link_class
pis_thumbnail_class
pis_arrow_class
pis_more_class
pis_utility_class
pis_author_class
pis_author_link_class
pis_separator_class
pis_date_class
pis_date_link_class
pis_comments_class
pis_categories_class
pis_tags_class
pis_archive_class
pis_archive_link_class
pis_nopost_class
pis_noposts_class
```

#### Adding a single class ###

To add a class to the current class of an HTML element, use a function like this:

```
// Add this filter to each li
function li_class() {
	$class = 'my-example-class';
	return $class;
}
add_filter( 'pis_li_class', 'li_class' );
```

This filter will add the class "my-example-class" to the default class of every `li` HTML element.

#### Adding multiple classes ####

To add multiple classes to the current class of an HTML element, use a function like this:

```
function archive_class() {
	$class = array( 'class-1', 'class-2', 'class-3' );
	return $class;
}
add_filter( 'pis_categories_class', 'archive_class' );
```

This function will add the classes `class-1`, `class-2`, `class-3` to the class of the `p` HTML element of the categories section.

### Hook for all the classes ###

```
pis_classes
```

To remove all the classes at once, add this function:

```
function remove_all_classes() {
	$class = '';
	return $class;
}
add_filter( 'pis_classes', 'remove_all_classes' );
```

To change all the classes at once, add this function:

```
function change_all_classes() {
	$class = 'class="my-example-class"';
	return $class;
}
add_filter( 'pis_classes', 'change_all_classes' );
```

Be aware that all the classes of all the HTML elements generated by this plugin will be changed.

### Hooks for categories and tags list ###

```
pis_categories_list
pis_tags_list
```

For example, to add a class to the categories and tags list, use this function:

```
function add_class_to_the_term_list( $list ) {
    $list = str_replace( '<a href', '<a class="my-class" href', $list );
    return $list;
}
add_filter( 'pis_categories_list', 'add_class_to_the_term_list' );
add_filter( 'pis_tags_list', 'add_class_to_the_term_list' );
```

## Using the shortcode ##

As of version 3.0 the plugin sports a shortcode. The shortcode supports the full range of options as the widget.
Here is a list of examples.

### Usage ###

#### Display a list of n recent posts ####

```
[pissc]
```

where `n` is the number of posts inserted in "Blog pages show at most" located in your Dashboard > Settings > Reading Settings.

#### Display the three most recent posts ####

```
[pissc number=3]
```

#### Display the three most recent posts while ignoring the sticky posts ####

```
[pissc number=3 ignore_sticky=1]
```

#### Display the three most recent posts from the "markup" category and display categories and tags of the posts ####

```
[pissc number=3 cat="markup" categories=1 tags=1]
```

#### Display the three most recent posts from the "markup" category and customize the "Read more" link text ####

```
[pissc number=3 cat="markup" the_more="Read the full post &rarr;"]
```

#### Display the two most recent posts with "Books" post type and display all the taxonomies (custom and WordPress standard) ####

```
[pissc post_type=books number=2 display_custom_tax=1 categories=1 tags=1]
```

### Options ###

You can use these options the customize the output of the shortcode.

#### Posts retrieving ####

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

#### Taxonomies ####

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

#### Date query ####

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


#### Posts exclusion ####

**author_not_in**  

**exclude_current_post**  

**post_not_in**  

**cat_not_in**  

**tag_not_in**  

**post_parent_not_in**  


#### The title of the post ####

**display_title**  
**link_on_title**  
**title_tooltip**  
**arrow**  

#### The featured image of the post ####

**display_image**  

**image_size**  

**image_align**  

**image_before_title**  

**image_link**  

**custom_image_url**  

**custom_img_no_thumb**  

**image_link_to_post**  


#### The text of the post ####

**excerpt**  
**exc_length**  
**the_more**  
**exc_arrow**  

#### Author, date and comments ####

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


#### The categories of the post ####

**categories**  
**categ_text**  
**categ_sep**  

#### The tags of the post ####

**tags**  
**tags_text**  
**hashtag**  
**tag_sep**  

#### The custom taxonomies of the post ####

**display_custom_tax**  
**term_hashtag**  
**term_sep**  

#### The custom field ####

**custom_field**  

**custom_field_txt**  

**meta**  

**custom_field_count**  

**custom_field_hellip**  

**custom_field_key**  

**custom_field_sep**  


#### The link to the archive ####

**archive_link**  

**link_to**  

**tax_name**  

**tax_term_name**  

**archive_text**  


#### When no posts found ####

**nopost_text**  

#### Styles ####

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


#### Extras ####

**list_element**  

**remove_bullets**  


#### Debug ####

**debug_query**  

**debug_params**  

**debug_query_number**  

## The "Get posts from taxonomy using custom field" option

As you know, the option "Get posts from current category" gets posts from the category of the main post, and works fine. If the single (main) post has more categories, the plugin can grab posts from only one category and it uses the category with key `0` in the array of categories.

This option has been introduced in order to let the user choose the category (or tag) where the plugin will get posts from.

To make this option in use, we'll use **Custom fields**. We'll create a custom field where the value is the slug or the ID of the post's taxonomy we like. In this way, when the single post is displayed, the plugin will show the post from that taxonomy.

These steps are necessary:

* Create a new custom field with a unique name across all the posts or only across the posts you want. The uniqueness is due to the fact that this name will be used in the widget.
* In every post of the site, that could have one or more categories, decide which category/tag of the post should be used to get posts from and write its slug or ID in the Custom field value. Make sure that the post is under that category/tag. Before making these changes, the user must decide if he want to use categories or tags.
* After having made this, create a widget of Posts in Sidebar activating the section "Get posts from taxonomy using custom field". Fill in the field for the custom field key and the type of taxonomy.
* Save the widget and test the results.
