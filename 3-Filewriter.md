A interface to the ``filewriter`` is passed as a callback to every template function. By default it accepts a ``filename``, mostly prefixed by the according generator function, and the ``generated html``. It is possible to call the ``filewriter`` with different parameters to fit different purposes like copying files and diretories or create multiple files for paginagion purposes:

1. ``relative/path/in/buildDir``, ``"fileContent"``
2. ``{dest: relative/path/in/buildDir, content: "fileContent"}``
3. ``{dest: relative/path/in/buildDir, src: path/to/contentFile}``
4. ``[{dest: relative/path/in/buildDir, content: "fileContent"}, {dest: relative/path/in/buildDir, src: path/to/contentFile}]``