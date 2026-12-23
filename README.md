# text-fill

Web component to resize text to fill a container

Inspired by https://github.com/jquery-textfill/jquery-textfill

Built using https://github.com/lit/lit-element-starter-ts

## Install

This package is not published to npm, so build it from source:

```
git clone https://github.com/armyofgnomes/text-fill.git
cd text-fill
npm ci
npm run build
```

Then, from your own project, install it from that folder:

```
npm install ../text-fill
```

## Use

Import it in JavaScript that goes through a bundler or a dev server that resolves npm imports:

```js
import 'text-fill';
```

```html
<div style="width: 300px; height: 200px;">
  <text-fill text="Text you want resized"></text-fill>
</div>
```

The text is resized to fit when the component first renders and whenever `text` changes.
