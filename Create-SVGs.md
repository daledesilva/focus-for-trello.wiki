# SVG Preparation

SVGs should be converted to JSX.

Here is a good tool: https://svg2jsx.com/

However, the first line references React, which is not what this project uses. So remove the line:
```
import React from "react";
```
And add in:
```
import dom, { Fragment } from "jsx-render";
import JSXComponent from 'jsx-render/lib/JSXComponent'
```

## Why?
Because Focus for Trello uses javascript to edit the trello board client side after it has been rendered. We don't have access to the underlying framework that it is built on. However, it's still nice to be able to write in JSX, so we use [jsx-render](https://www.npmjs.com/package/jsx-render) to simulate this.

## Question
Why doesn't it use svgs files directly? I feel like it's something to do with webpack not building properly, but can't remember.
Oh, I think it's because once they're in there, I don't know how to inject the html into the page and still reference the files from the local plugins folder (Though I should retest this).