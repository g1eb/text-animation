# Text Animation

[![Text Animation: screenshot of the live demo](social-preview.png)](https://g1eb.github.io/text-animation/)

> **Floating text motion graphic**

[Click here for a live demo](https://g1eb.github.io/text-animation/)


#### Usage:

Add the stylesheet and the script from the `dist` folder to a page:

```html
<link rel="stylesheet" type="text/css" href="dist/css/text-animation.css">
<script type="text/javascript" src="dist/js/text-animation.js"></script>
```

The animation starts by itself once the page has loaded. It adds a full-screen
`div.animation-container` to the `body` and fills it with letters and digits
that float up the right half of the screen and fade out.

The stylesheet also gives the `body` a dark background and hides its
scrollbars, so adjust those rules when adding the animation to an existing page.


#### Development:

The sources are in `src`, and the built files in `dist` are committed so that
the demo can be served straight from the repository.

```
- `npm start` to build, serve the demo and rebuild on changes
- `npm run build` to rebuild the files in `dist`
```

The build tools date from 2017 and may need an older version of Node.js to install.

----------------------------------------------------------------

[MIT License](LICENSE)
