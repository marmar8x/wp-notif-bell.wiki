In order to modify JavaScript and CSS files, you need to write them using `Sass` or `TypeScript` and then create a build from them. If you are not interested in this, I suggest you create your own JavaScript file and call it.

Source:
https://github.com/marmar8x/wp-notif-bell/tree/main/assets

Sass files:
https://github.com/marmar8x/wp-notif-bell/tree/main/assets/sass

Ts files:
https://github.com/marmar8x/wp-notif-bell/tree/main/assets/script

### Packages

These libraries are only called on the pages where the plugin is used and are not added to the admin page in general.

- [Centum](https://github.com/MarwanAlsoltany/centum) : css grid  `Plugin pages`

- [CodeMirror](https://codemirror.net/) : extensible code editor  `Send page`

- [Marked](https://github.com/markedjs/marked) :  markdown parser and compiler  `Send page`

- [Quill](https://quilljs.com/) : text editor  `Send page`

- [HashJs](https://github.com/irmmr/hash.js/) : location hash #...  `Plugin pages`

### Build


```shell
cd ./assets
npm install
```

In main directory:

```shell
./bin/starter.cmd
```

```
[1] build all (styles + scripts)
[2] build styles
[3] build rtl styles
[4] build styles + rtl
[5] build scripts
[0] exit
```

You can easily create the sources, and I don't think this needs further explanation.

