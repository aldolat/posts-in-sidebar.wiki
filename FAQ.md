<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [May I retrieve posts using category and tag?](#may-i-retrieve-posts-using-category-and-tag)
- [How can I float my images?](#how-can-i-float-my-images)
- [How can I add new size for my images?](#how-can-i-add-new-size-for-my-images)

<!-- /TOC -->

## May I retrieve posts using category and tag?

Yes. You can retrieve posts using author, category, tag, post formats archive and so on.

## How can I float my images?

You can edit your CSS file (usually `style.css`) or you can add a style in the bottom section of the widget panel (**Custom styles**). You can target the image adding a new style like this:

```css
.pis-excerpt img { float: left; margin-right: 10px; }
```

## How can I add new size for my images?

You have to edit your `functions.php` file. For more informations, read [this guide](https://github.com/aldolat/posts-in-sidebar/wiki/Usage#adding-a-custom-image-size) or [ask in the forum](http://wordpress.org/support/plugin/posts-in-sidebar) of this plugin. Also, you can use [a plugin](http://wordpress.org/plugins/simple-image-sizes/) that can do that for you.
