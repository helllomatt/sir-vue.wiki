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
> TODO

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
