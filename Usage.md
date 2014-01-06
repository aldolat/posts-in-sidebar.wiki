## Installation ##

Like other WordPress plugins, Posts in Sidebar can be installed via the WordPress dashboard. Look for _Posts in sidebar_, install it, and activate it.

Once installed, the plugin will add a new widget in the administration panel for widgets, like this:

[[/images/screenshot-1.png|alt=The widget panel|align=center|frame]]

The widget is very full of options so to let you control almost every aspect of the output. For example, many users asked for help to reduce or simply change the space between every line of the output: while this could be accomplished via editing the CSS file of the theme, some users didn't know this and to avoid new requests of this type I added the options to control the space.

If you take a look at the options in the widget, it should be simple to understand and very self explanatory. Play with this options until you are satisfied with the results!

## Adding a custom image size ##

[[/images/image_sizes.png|float|frame|alt=The image sizes menu|align=left]] With _Posts in Sidebar_ you can choose which size of the featured image the plugin should show. If none of the standard image size doesn't fit your needs, you can add the size you like editing the `functions.php` file of your current theme.

Open the file `functions.php` via the WordPress dashboard, go to the end of the file, and look for this symbol: `?>`. If it is there, add the following lines before it; otherwise add these lines just at the end of the file:

	function my_featured_image_sizes() {
		add_theme_support( 'post-thumbnails' );
		add_image_size( 'sidebar-75', 75, 75, true );
		add_image_size( 'footer-400', 400, 300, false );
	}
	add_action( 'after_setup_theme', 'my_featured_image_sizes');

The function `add_theme_support` adds the support for the featured image and `add_image_size` adds the new image sizes. The second function has some values and let's explain them here:

1. the first value is the name that will show up in the widget panel, so give him a descriptive but short name; use only hyphens and/or underscores instead of spaces;
1. the second value controls the width of the image;
1. the third value of the image controls the height of the image;
1. the fourth value controls if the image should be cropped in a square of 75x75 pixels (filling all the space, `true` value) or if the image should be fully displayed but inserted in a 400x300 pixels rectangle (the image is resized, `false` value). More info [here](http://codex.wordpress.org/Function_Reference/add_image_size) and [here](http://www.studiograsshopper.ch/web-development/wordpress-featured-images-add_image_size-resizing-and-cropping-demo/#media-size-options).

Change the values `75`/`400`/`300` and `true`/`false` according to your needs.

Save the file. Now go to your widget panel and the new size should be there.

Take note that all the images you already uploaded won't have the newly defined sizes: only the new images you'll upload from now will have. To regenerate all the sizes for all the images, you can use a plugin like [Simple Image Sizes](http://wordpress.org/plugins/simple-image-sizes/). This plugin will help you on regenerate all the images at once or, if you want, one by one.

## Floating the featured image ##

[[/images/floating.png|float|frame|align=right|alt=The floating menu]]The widget panel has a dropdown menu to make floating the image displayed:

If you select an option different than "Do not change", the widget will add the WordPress standard classes to the image. The class names are:

* `alignleft`
* `alignright`
* `aligncenter`

Usually WordPress themes already have these classes; if not, add this code to your CSS file (look for `style.css` in the root folder of your theme):

	.alignleft {
		float: left;
		margin-right: 10px;
	}
	.alignright {
		float: right;
		margin-left: 10px;
	}
	.aligncenter {
		display: block;
		margin: 0 auto;
	}

Change the margin values according your needs.

## Filtering the output ##

The output of _Posts in Sidebar_ can be filtered (i.e. changed) in some points. There are multiple hooks for filters added in the code.

### Hooks for single classes ###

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

#### Adding a single class ###

To add a class to the current class of an HTML element, use a function like this:

	// Add this filter to each li
	function li_class() {
		$class = 'my-example-class';
		return $class;
	}
	add_filter( 'pis_li_class', 'li_class' );

This filter will add the class "my-example-class" to the default class of every `li` HTML element.

#### Adding multiple classes ####

To add multiple classes to the current class of an HTML element, use a function like this:

	function archive_class() {
		$class = array( 'class-1', 'class-2', 'class-3' );
		return $class;
	}
	add_filter( 'pis_categories_class', 'archive_class' );

This function will add the classes `class-1`, `class-2`, `class-3` to the class of the `p` HTML element of the categories section.

### Hook for all the classes ###

	pis_classes

To remove all the classes at once, add this function:

	function remove_all_classes() {
		$class = '';
		return $class;
	}
	add_filter( 'pis_classes', 'remove_all_classes' );

To change all the classes at once, add this function:

	function change_all_classes() {
		$class = 'class="my-example-class"';
		return $class;
	}
	add_filter( 'pis_classes', 'change_all_classes' );

Be aware that all the classes of all the HTML elements generated by this plugin will be changed.

### Hooks for categories and tags list ###

	pis_categories_list
	pis_tags_list

For example, to add a class to the categories and tags list, use this function:

	function add_class_to_the_term_list( $list ) {
	    $list = str_replace( '<a href', '<a class="my-class" href', $list );
	    return $list;
	}
	add_filter( 'pis_categories_list', 'add_class_to_the_term_list' );
	add_filter( 'pis_tags_list', 'add_class_to_the_term_list' );
