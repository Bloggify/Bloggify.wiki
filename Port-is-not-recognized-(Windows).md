Depending on the environmenet where the app is initialized, you might get this error:

> `Port is not recognized`

This usually happens when we set the PORT variable inline.

The solution is to use the `-p` argument.

**Example**

Instead of using `PORT=8888 bloggify-dev-start -s scripts/2-create-root-user.js`, we will change that into:

```sh
bloggify-dev-start -s scripts/2-create-root-user.js -p 8888
```