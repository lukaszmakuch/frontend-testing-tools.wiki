Below is the source code of the `container` module. We'll use it as an example to learn how to write our own modules. Have a quick look. It'll be explained in more details later.

```js
module.exports = {
  name: "container",
  methods: {
    set: async function (name, getter) {
      this._containerGetters = {
        ...(this._containerGetters ?? {}),
        [name]: getter,
      };
    },

    get: function (name) {
      const getter = this._containerGetters?.[name];
      if (!getter)
        throw new Error(
          `No function to fetch a "${name}" container has been registered.`
        );
      return getter.bind(this)();
    },
  },
};
```

That's how we install it in one of the Jest's `setupFilesAfterEnv` files:

```js
// First we require it:
const containerModule = require("./modules/container");

// And then we call the swapModule method of the global testCtx object:
testCtx.swapModule(containerModule);
```

And now it's ready to be used in test files!

```js
testCtx[0].containerSet("form", () => testCtx[0].tlFindByTestId("myForm"));
```

So what exactly happened?

A module is defined by an object with two properties:

- name
- methods

The `name` is unique among all modules and may be seen at the beginning of every method call. So if a module is called `container`, then all of the methods it exposes will start with `container`, like `containerSet`, `containerGet`, `containerDoSomething` etc.

Methods are defined as an object under the `methods` key. If we wanted to use a `containerDoSomething` method in our tests, we'd define it this way:

```js
module.exports = {
  name: "container",
  methods: {
    doSomething: function () {
      console.log("containerDoSomething");
    },
  },
};
```

There are two things worth paying attention to:

1. The "d" letter in "doSomething" is lower-case and it's automatically converted to upper-case when it's conjugated with the module name, giving us "containerDoSomething".
2. The method is defined as a tranditional function.

The reason why a method isn't an arrow function is because it's bound to the whole context.

It means that you can access a shared `this` variable across all your methods. This is how the "driver" module sets something:

```js
module.exports = {
  name: "browser",
  methods: {
    open: async function () {
      // ...
      this.driver = driver;
      //...
```

And here you can see how the "screenshot" module reads it:

```js
module.exports = {
  name: "screenshot",
  methods: {
    take: async function (id) {
      // ...
      const screenshot = await this.driver.takeScreenshot();
      // ...
```

What's great is that you can even call other modules from within your module. For instance, the "browser" module uses the "teardown" module:

```js
module.exports = {
  name: "browser",
  methods: {
    open: async function () {
      // ...
      this.teardownRegister(() => this.browserClose());
    },
    // ...
  },
};
```
