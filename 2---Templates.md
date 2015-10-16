Simply place your template in the ``templates`` directory. The standard template is named ``default``. To configure the templates directory adjust the ``templatesDir`` attribute with the relative path to the templates parent directory as well as the ``template`` attribute with the name of the template.

Utterson will try to require the template and expects hooks to the template files. It is recommended to have a look at the test template to get a understanding how a utterson compatible template should look like. However the theme should export the following functions: ``category``, ``startpage``, ``page``, ``post`` and ``custom``. If a function isn't registered the corresponding content types will be skipped.

### category

The category template will be called for every category with a category specific ``data blob`` and a ``filewriter function``, that should be called with a ``filename`` and the generated html.

*Example data blob*
```
{
    posts: [{
        title: "Leela, are you alright? You got wanged on the head.",
        published: 1444660651000,
        content: "<p>And I'd do it again! And perhaps a third time! But that would be it. We need rest. The spirit is willing, but the flesh is spongy and bruised.
            I videotape every customer that comes in here, so that I may blackmail them later.</p><p>
            Yes! In your face, Gandhi! Oh no! The professor will hit me! But if Zoidberg 'fixes' it… then perhaps gifts! Yeah, lots of people did. When the lights go out, it's nobody's business what goes on between two consenting adults.</p>"
    }]
}
```

### startpage

The startpage template is only called once with the aggregated of every indexed category with a startpage specific ``data blob`` and a ``filewriter function``, that should be called with a ``filename`` and the generated html. If a startpage template is not provided utterson will use the category template.

*Example data blob*
```
{
    posts: [{
        title: "Leela, are you alright? You got wanged on the head.",
        published: 1444660651000,
        content: "<p>And I'd do it again! And perhaps a third time! But that would be it. We need rest. The spirit is willing, but the flesh is spongy and bruised.
            I videotape every customer that comes in here, so that I may blackmail them later.</p>
            <p>Yes! In your face, Gandhi! Oh no! The professor will hit me! But if Zoidberg 'fixes' it… then perhaps gifts! Yeah, lots of people did. When the lights go out, it's nobody's business what goes on between two consenting adults.</p>"
    }, {
        title: "Yes. You gave me a dollar and some candy.",
        published: 1444660530000,
        content: "<p>Of all the friends I've had… you're the first. Yeah, lots of people did. Hi, I'm a naughty nurse, and I really need someone to talk to. $9.95 a minute. What's with you kids? Every other day it's food, food, food. Alright, I'll get you some stupid food.</p><p>
            Do a flip! Oh no! The professor will hit me! But if Zoidberg 'fixes' it… then perhaps gifts! When the lights go out, it's nobody's business what goes on between two consenting adults. I can explain. It's very valuable.</p>"
    }]
}
```

### page

The page template is called for every page with a post specific ``data blob`` and a ``filewriter function``, that should be called with a ``filename`` and the generated html.

*Example data blob*
```
{
    title: "Say what?",
    content: "<p>You seem malnourished. Are you suffering from intestinal parasites? I daresay that Fry has discovered the smelliest object in the known universe! I don't know what you did, Fry, but once again, you screwed up! Now all the planets are gonna start cracking wise about our mamas.</p>"
}
```

### post

The post template is called for every post with a post specific ``data blob`` and a ``filewriter function``, that should be called with a ``filename`` and the generated html.

*Example data blob*
```
{
    title: "Yes. You gave me a dollar and some candy.",
    published: 1444660530000,
    content: "<p>Of all the friends I've had… you're the first. Yeah, lots of people did. Hi, I'm a naughty nurse, and I really need someone to talk to. $9.95 a minute. What's with you kids? Every other day it's food, food, food. Alright, I'll get you some stupid food.</p><p>
        Do a flip! Oh no! The professor will hit me! But if Zoidberg 'fixes' it… then perhaps gifts! When the lights go out, it's nobody's business what goes on between two consenting adults. I can explain. It's very valuable.</p>"
}
```

### custom

The custom template is called once with the complete ``data blob`` and a ``filewriter function``. It is ment to be as a hook for custom functionality such as template statics and further content manipulations.

*Example data blob*
```
{
    buildDir: path/to/build/directory,
    templatesDir: path/to/templates/directory,
    template: 'default',
    content: {
        'test-folder-one/': {
            type: 'pages',
            'index.md': 'testcontent-page-one',
            files: ['test-page-1.md'],
            'test-page-1.md': {
                content: 'test content page 1'
            }
        },
        'test-category-one/': {
            type: 'posts',
            'index.md': {
                posts: ['test content post 1']
            },
            files: ['index.md', 'test-post-1.md'],
            'test-post-1.md': {
                content: 'test content post 1'
            }
        },
        'statics/': {
            type: 'statics',
            files: ['static-file-1', 'static-file-2', 'static-file-3'],
            'static-file-1': {content: 'bitstream'},
            'static-file-2': {content: 'bitstream'},
            'static-file-3': {content: 'bitstream'}
        }
    }
}
```