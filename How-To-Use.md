##  Contents

* [First Steps](#first-steps)
* [Views Structure](#views-structure)
* [Styles Structure](#styles-structure)
* [Scripts Structure](#scripts-structure)
* [Fonts](#fonts)
* [SVG Sprite](#svg-sprite)
* [SVG Injection](#svg-injection)
* Favicon Generation
* Lazy Loading
* Responsive Typography
* Responsive Images
* Easy Media Queries
* Helpers & Mixins 
* Linters & Formatters

***

### First Steps

Start by exploring the directory structure.

In the _src_ directory you'll find:

* **fonts** - Your fonts belong here, in both WOFF and WOFF2 formats.
* **icons** - Here you add the SVG icons that will be generated in the sprite.
* **images** - Directory for images with an extra directory for SVGs.
* **media** - Place to store other file types.
* **scripts** - Here you'll find the Javascript structure.
* **static** - Everything placed here will be copied to the _dist_ directory.
* **styles** - Write your CSS in here, following the organized structure provided.
* **views** - The site's HTML should be written in here.

***

### Views Structure

By default, Ninja uses handlebars for templating.

* **hepers/** - If you need any helpers you can write them here. [examples](https://github.com/pcardune/handlebars-loader/tree/master/examples/helperDirs)
* **partials/** - If you're reusing parts of the website, write them here.
* **index.handlebars** - Main page of the website.
* **page.handlebars** - Any other pages need to be here.

When creating a new page you also have to let webpack know about that in _webpack.config.js*

```javascript
plugins: [
  new HtmlWebpackPlugin({
    title: 'Page Title',
    filename: 'page.html',
    template: './src/views/page.handlebars'
  })
]
```

For more info regarding advance use check out [Handlebars Loader](https://github.com/pcardune/handlebars-loader) and [HTML Webpack Plugin](https://github.com/jantimon/html-webpack-plugin).

***

### Styles Structure

Project styles use a modularized directory structure. You can read more on this [here](https://vanseodesign.com/css/sass-directory-structures/).

* **base/** - Holds common boilerplate content.
* **layout/** - Holds styles for major sections of the website.
* **modules/** - Holds styles for smaller components of the website.
* **pages/** - Holds styles specific for a page.
* **utils/** - Holds SASS tools, helpers and mix-ins. 
* **vendor** - Holds 3rd party code.
* **app.scss** - Here's where all the stuff above is imported.

When starting a new project you should begin by changing the variables in _base/variables.scss_.

***

### Scripts Structure

Ninja supports [ES6 syntax](https://github.com/lukehoban/es6features).
It also implements a module structure with auto init.

* **modules/** - Write custom JS modules here, following the provided module template.
* **utils/** - Additional used code should be placed here. 
* **index.js** - Main entry point.
* **vendor.js** - Import 3rd party libraries here.

***

### Fonts

Fonts need to be placed in _src/fonts_ in both _woff_ and _woff2_ formats.
In _src/styles/base/_fonts.scss_ the fonts are loaded via the @font-face rule.
Every font and weight added should be declared following the example provided there. 

***

### SVG Sprite

Simply place your svg icons in the _src/icons_ directory and the sprite will be injected in the document.
Icons from the sprite are written like this:

```html
<svg class="icon" width="16" height="16">
  <use xlink:href="#icon-name"></use>
</svg>
```

By default, sprite icons are optimized with [SVGO](https://github.com/svg/svgo) and their fill and stroke color are removed. The icon's color will be inherited from the parent element.

***

### SVG Injection

SVGs can also be injected in the document individually. For this write just add `markup-inline` to an `img` tag with the _src_ of the SVG and it will be replaced with a SVG.

```html
<img markup-inline src="../../images/svgs/logo.svg" alt="Logo" />
```

***

