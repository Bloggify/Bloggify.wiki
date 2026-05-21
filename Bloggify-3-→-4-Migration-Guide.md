There are breaking changes in the new version of Bloggify, so you will need to update your code to make it work with the new version. Here are the steps you need to follow to migrate your code:

### 1. Make Sure the Application is Installed

Run the application with Bloggify 3.x.x and make sure it is working correctly before proceeding with the migration.

### 2. Update the Bloggify Version

Uninstall the old version of Bloggify and install the new version:

```sh
npm uninstall bloggify-cli
npm install bloggify@^4.0.0
```

### 3. From AJS to EJS

**Bloggify 3.x.x** used `ajs` as the default template engine, while **Bloggify 4.x.x** uses `ejs`. You will need to update your templates to use `ejs` syntax instead of `ajs` syntax.

Start by renaming the files in `app/routes` and `app/partials` from `.ajs` to `.ejs`. Then, update the syntax in your templates to use `ejs` syntax.


```sh
find app/routes -name "*.ajs" -exec sh -c 'mv "$0" "${0%.ajs}.ejs"' {} \;
find app/partials -name "*.ajs" -exec sh -c 'mv "$0" "${0%.ajs}.ejs"' {} \;
```

Then uninstall `bloggify-ajs-components` and install `bloggify-ejs-components`:

```sh
npm uninstall bloggify-ajs-components
npm install bloggify-ejs-components
```

Replace `<% include(...) %>` with `<%- include(...) %>`.

### 4. Update the Dependencies

Update the `bloggify-*` dependencies in your `package.json` file to the latest versions compatible with Bloggify 4.x.x. You can check the latest versions of the dependencies on npm.

### 5. Changes in package.json

#### Module Type

Bloggify 4.x.x uses ES modules by default, so you will need to update your `package.json` file to specify the module type. Add the following line to your `package.json` file:

```json
"type": "module",
```

#### Scripts

Update the scripts in your `package.json` file to use the new commands for development and production run. The new commands are:

```json
"scripts": {
  "start": "bloggify start",
  "start:dev": "bloggify dev-start",
  "bundle": "bloggify bundle",
  "start:debug": "node inspect ./node_modules/.bin/bloggify dev-start",
  "start:prod:debug": "node inspect `which bloggify` start",
  "create-dummy-data": "bloggify script scripts/1-create-dummy-data.js",
}
```

### 6. Update the Code

Review your code and update any references to the old version of Bloggify or any deprecated features. Make sure to test your application thoroughly after making the necessary changes.

#### Update the Import Statements

If you are using ES modules, you will need to update your import statements to use the new syntax. For example, if you were importing a module like this:

```js
const { someFunction } = require('some-module');
```

You will need to update it to:

```js
import { someFunction } from 'some-module';
```

#### Bundles

There is only one entry point for one bundle. If you were using multiple entry points for different bundles, you will need to update your code to use a single entry point and import the necessary modules within that entry point.

You can import CSS files from your JavaScript files, and they will be included in the bundle. For example:

```js
import './styles.css';
```

The default entrypoint is `app/assets/application.js`, so you will need to make sure that all your code is imported into this file or any file that it imports.

#### Actions

Use `export const someAction` instead of `exports.someAction`. For example, if you were defining an action like this:

```js
exports.someAction = ["post", ctx => ... ];
```

You will need to update it to:

```js
export const someAction = ["post", ctx => ... ];
```

If you import and export all actions from a file, you can use the following syntax:

```js
export * from "bloggify-utils/lib/actions/db.js";
```

⚠️ **Note**: The `db.delete` action has been renamed into `db.deleteRecord`.

#### Routes

Use `export const get = ctx => { ... }` instead of `exports.get = ctx => { ... }`, like this:

```js
export const get = ctx => {
    if (ctx.user) {
        ctx.redirect('/dashboard')
        return false
    }
}
```

#### React: rename `.js` into `.jsx`

If you are using React, you will need to rename your JavaScript files that contain JSX syntax from `.js` to `.jsx`. For example, if you have a file named `MyComponent.js` that contains JSX syntax, you will need to rename it to `MyComponent.jsx`.

```sh
find app/assets -name "*.js" -exec sh -c 'mv "$0" "${0%.js}.jsx"' {} \;
```

#### Models

Use `export default` the model instead of `module.exports`. For example, if you were defining a model like this:

```js
module.exports = {
  name: "User",
  ...
};
```

You will need to update it to:

```js
const Sequelize = Bloggify.sequelize

const Component = Sequelize.db.define("Component", {
    ...
});

export default Component;
```

#### Services

Same as models, use `export default` the service instead of `module.exports`, like this:

```js
export default class MyService {
    static someMethod() {
        ...
    }
}
```