# 1 - Content and Configuration

## Default

By default you can simply place your markdown and static files in the ``content`` directory. To configure this directory adjust the ``contentDir`` attribute with your custom relative path. Utterson follows the presupposition that the content from a specific type is organised in one folder. In this process utterson will distinguish between page, post/category and static files.

 Without any further configuration utterson will take the assumption that every markdown file in content's root (``./``) is a page. Every folder within the content directory will be construed as a category. The only exception is the ``static/`` directory, that is suitable for static documents like images.

## Configuration

The whole content structure can be configured via the ``content`` attribute. This sturctural definition overwrites the default one. Therefore it is possible to define only a parts of the structure and use the default configuration. As already explained utterson will decide between ``posts``, ``pages`` and ``statics``. It is only possible to define the contents of a single folder, single files can't be defined. Utterson uses the ``content`` attributes for globbing. Therefore it is also possible to define the content of subfolders.

A possible szenario: All your images are stored in the folder ``images/``, you have stored your legal pages in the folder ``legal``. The ``content`` definition should look like this:

```
"content": {
    "images/": {
        "type": "statics"
    },
    "legal/": {
        "type": "pages"
    }
}
```

## Special treatment of categories

Categories can be controlled regarding their indexing and ordering. In the ``content`` definition the category listing can be controlled by the ``indexed`` and ``order`` attributes. ``indexed`` is used to prevent the generation of index files and is by default enabled. ``order`` is used to define the order of posts by their publishing date and is by default descending (DESC) but can be set to ascending (ASC) order. A possible configuration could look like this:

```
"content": {
    "food/": {
        "type": "posts",
        "indexed": false
    },
    "drinks/": {
        "type": "posts",
        "order": "ASC"
    }
}
```

Please note that not indexed categories also not showing up in the startpage post listing.

## Passing content attributes to templates

In many cases it is also useful to agument your folders with metadata. Therefore utterson will simply pass every further attribute to the templates. Given the title example you can simply add a title attribute to your category:

```
"content": {
    "food/": {
        "type": "posts",
        "title": "Delicious Food"
    }
}
```

## Markdown attributes

Markdown attributes are a essential feature of utterson empowered by markdown-extra. Essentially you can simply define attributes right in the Markdown files that are passed to the templates. For posts utterson requires only the ``publish`` attribute as mandatory:

```
<!--
author: Guy Incognito
description: My description
publish: 2015-10-5
-->
```

Post and page titles are parsed right from the Markdown content and should be defined as follows:

```
My Title
========
```