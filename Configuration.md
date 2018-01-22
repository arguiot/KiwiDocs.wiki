# GitHub Wiki
Here is how you should format your `config.json`. In front of each item, we put a small description like `*{Type}: description`. The `*` means that it's required. If I omit it, it means that this parameter is optional.
```js
[{
	"type": "github",
	"title": "KiwiDocs", // *{String}: Page Title
	"url": "https://github.com/arguiot/KiwiDocs/wiki", // *{URL}: Wiki url
	"logo": "https://kiwidocs.js.org/img/logo.svg", // *{URL}: The logo URL
	"copyright": "Arthur Guiot", // *{String}: Your name or the organisation name
        "analytics": "UA-109503398-3" // *{GTag ID}: Your Google analytics ID
}]
```

# Markdown files
Same as GitHub wiki:
```js
[{
	"type": "markdown",
	"title": "KiwiDocs", // *{String}: Page Title
	"paths": { // *{JSON}: Your paths
		"My menu title for this page": "doc/page.md"
	},
	"logo": "https://kiwidocs.js.org/img/logo.svg", // *{URL}: The logo URL
	"copyright": "Arthur Guiot", // *{String}: Your name or the organisation name
        "analytics": "UA-109503398-3" // *{GTag ID}: Your Google analytics ID
}]
```