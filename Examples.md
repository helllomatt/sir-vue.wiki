# Basic Example
## Folder Structure
```
views/
  Index.vue
index.js
```

## index.js
```js
const app = require('express')();
require('sir-vue').CreateRenderer({ app });

app.get('/', (req, res) => {
    res.vue('Index.vue');
});

const server = app.listen(8080, () => {
    const address = server.address();
    console.log(`Listening on ${address.address}:${address.port}`);
});
```

## views/Index.vue
```vue
<template>
  Hello, world!
</template>
```

# Custom Views and Output Folders
## Folder Structure
```
pages/
  Index.vue
alt-pages/
  SomePage.vue
index.js
```

## index.js
```js
const app = require('express')();
require('sir-vue').CreateRenderer({
    app,
    projectDirectory: __dirname,
    viewsFolder: 'pages',
    outputFolder: 'public'
});

app.get('/', (req, res) => {
    res.vue('Index.vue');
});

app.get('/somepage', (req, res) => {
    res.vue('SomePage.vue', {}, {
        viewsFolder: 'alt-pages'
    });
});

const server = app.listen(8080, () => {
    const address = server.address();
    console.log(`Listening on ${address.address}:${address.port}`);
});
```

## pages/Index.vue
```vue
<template>
  Hello, world! <a href='/somepage'>Go to Some Page</a>
</template>
```

## alt-pages/SomePage.vue
```vue
<template>
  Some page! <a href='/'>Go Home</a>
</template>
```

# Custom Template File
## Folder Structure
```
views/
  Index.vue
index.js
template.html
```

## index.js
```js
const app = require('express')();
require('sir-vue').CreateRenderer({
    app,
    templateFile: 'template.html'
});

app.get('/', (req, res) => {
    res.vue('Index.vue');
});

const server = app.listen(8080, () => {
    const address = server.address();
    console.log(`Listening on ${address.address}:${address.port}`);
});
```

## views/Index.vue
```vue
<template>
  Hello, world!
</template>
```

## template.html
```html
<!DOCTYPE html>
<html lang='<%= htmlWebpackPlugin.options.lang %>'>
    <head>
        <script>/** sir-vue-initial-state **/</script>
        <meta charset='utf-8'>
        <meta name='viewport' content='width=device-width,initial-scale=1.0'>
        <title><%= htmlWebpackPlugin.options.title %></title>
        <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png">
        <link rel="icon" type="image/png" sizes="32x32" href="/favicon-32x32.png">
        <link rel="icon" type="image/png" sizes="16x16" href="/favicon-16x16.png">
        <link rel="manifest" href="/site.webmanifest">
    </head>

    <body>
        <!--sir-vue-outlet-->
    </body>
</html>
```

# Custom entry files
If you want to make changes to one file, you are not required to make changes to *all* entry files. However, if you make changes to either the `server` or `client` entry files, you should make sure that Vue is happy with both of them, as they will need to match up once the browser hydrates.

This is useful for adding things like `vuex` or other packages to run during the render process. In those cases, you most likely will be editing the `client` and `server` entry files.
## Folder Structure
```
server/
  entry-files/
    app.js
    client.js
    server.js
views/
  Index.vue
index.js
template.html
```

## index.js
```js
const path = require('path');
const app = require('express')();
require('sir-vue').CreateRenderer({
    app,
    entryFiles: {
        app: path.join(__dirname, 'server/entry-files/app.js'),
        client: path.join(__dirname, 'server/entry-files/client.js'),
        server: path.join(__dirname, 'server/entry-files/server.js'),
    }
});

app.get('/', (req, res) => {
    res.vue('Index.vue');
});

const server = app.listen(8080, () => {
    const address = server.address();
    console.log(`Listening on ${address.address}:${address.port}`);
});
```

## views/Index.vue
```vue
<template>
  Hello, world!
</template>
```

## server/entry-files/app.js
```js
import { createSSRApp, h } from 'vue';
import App from '{{vue-render-file}}';

export function createApp(data = {}) {
    const mergedData = Object.assign(App.data ? App.data() : {}, data);
    App.data = () => (mergedData)

    const app = createSSRApp({
        render: () => h(App),
    });

    return { app };
}
```

## server/entry-files/client.js
```js
let context = {}
if (window.__INITIAL_STATE__) {
    context = window.__INITIAL_STATE__;
}

import { createApp } from './app';
const { app } = createApp(context);

console.log(`Hello world I'm from the client entry file! You should see me in the browser console`);

app.mount('#app');
```

## server/entry-files/server.js
```js
import { createApp } from './app';

export default async (context) => {
    const { app } = createApp(context);

    console.log(`Hello world I'm from the server entry file! You should see me in the terminal`);
    return app;
};
```

# Pre-Compiling

## Folder Structure
```
views/
  Index.vue
index.js
```

## index.js
```js
const app = require('express')();
const renderer = require('sir-vue').CreateRenderer({
    app,
    productionMode: process.env.NODE_ENV === 'production'
});

app.get('/', (req, res) => {
    res.vue('Index.vue');
});

if (process.env.precompile === '1') {
    renderer.prerender();
} else {
    const server = app.listen(8080, () => {
        const address = server.address();
        console.log(`Listening on ${address.address}:${address.port}`);
    });
}
```

## Commands
### Pre-Compiling Command
This env variable can be whatever you want it to be. This is just an example.
```bash
$ precompile=1 node ./index.js
```

### Production Mode Command
This env variable can be whatever you want it to be. As long as it sets the `productionMode` flad in the `CreateRenderer()` options.
```bash
$ NODE_ENV=production node ./index.js
```

# Custom file saving/handling
> TODO

# Webpack customization
> TODO

## Tailwind Inclusion
> TODO

## Typescript vue
> TODO

## Vuex
> TODO

## Production-Ready Pre-Compilation
> TODO

# Modular Rendering
> TODO
