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
> TODO

# Pre-Compiling
> TODO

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
