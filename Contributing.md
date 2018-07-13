## Making changes
Since this is an open source project, you can modify it.

To make changes to the speedtest itself, edit `speedtest_worker.js`

To create the minified version, use [UglifyJS](https://github.com/mishoo/UglifyJS2) like this:

```
uglifyjs -c -o speedtest_worker.min.js -- speedtest_worker.js
```

If you want your changes pulled into the project, pull requests are appreciated. If you don't use github (or git), simply contact me at [dosse91@paranoici.org](mailto:dosse91@paranoici.org) and send your changes.

__Important:__ please add your name to modified versions to distinguish them from the main project.

## Coding style
I don't really care about style, as long as it works, but you can use the include ```.editorconfig``` file if you want.
