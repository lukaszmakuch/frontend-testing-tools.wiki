Below you'll find the documentation of built-in modules.

# browser

## `.browserOpen()`

Starts a new instance of the browser. Doesn't open any particular URL, because that's the job of the setup module.

The User-Agent will contain the string `frontend-testing-tools`.

# setup

It splits the process of starting your app into two steps:

- start - when it's initially loading the app, but the app is not rendered yet
- finish - when the app is finally rendered

It does it so that you can arrange the environment in a way that fosters testing in a controlled environment. Take a look at this example:

```js
    .browserOpen() // 1
    .setupStart() // 2
    .eiUse() // 3
    .timeMock("04 Dec 1995 00:12:00 GMT") // 4
    .setupFinish() // 5
```

It starts by opening a new browser window.
Then it loads the app without rendering anything yet (2), so that before any business logic fires up it can instruct the app to use Endpoint Imposter instead of the real API (3) and a fixed time value instead of the real time (4). When all the setup is done, it continues with rendering the app (5).

Please bear in mind you have to set up your app to be compatible with this approach. You'll find more information on how to do that below.

## `.setupStart()`

Loads the address specified in the `APP_ROOT_URL` environmental variable in the browser window opened by the `.browserOpen` method.

For this function to work properly, it's crucial for the app to wait with rendering anything important until the `window._testContinueRendering` method is called. You can combine it with the test-specific User-Agent. Here's a React example:

```js
const root = ReactDOM.createRoot(document.getElementById("root"));
const toRender = (
  <React.StrictMode>
    <App />
  </React.StrictMode>
);

window._testContinueRendering = function () {
  root.render(toRender);
};
if (!/frontend-testing-tools/.test(navigator.userAgent))
  window._testContinueRendering();
```

## `.setupFinish()`

You call this method after you've arranged the environemnt of your app to offer the stability of tests that you desire, for instance configured it to use a the mocked API (see `.eiUse()`) and fixed time (see `.timeMock()`).

What it does is calling the `window._testContinueRendering()` function you've defined.

# time

If your app takes the current time into consideration, you may need to set the "current time" to a fixed value so that you can maintain a full control over your tests.

## .timeMock(ISO)

Mocks the current time.

An example: `.timeMock("2011-10-05T14:48:00.000Z")`

# screenshot

Handles screenshot snapshot testing. Built on top of [the jest-image-snapshot extension from American Express](https://www.npmjs.com/package/jest-image-snapshot). It's been fine-tuned to provide a more productive balance of stability and performance.

Check [the defaultConfig.js file](https://github.com/lukaszmakuch/frontend-testing-tools/blob/main/src/defaultConfig.js) for ways to record screenshots of any size, regardless the size of your browser window.

## `.screenshotTake(id)`

- `id` is the name of the screenshot to record/compare. It must be unique within one test, unless you want to deliberatery check if you're back to some previous visual state, of course. It doesn't have to be unique among many tests, as it is in a test-related directory anyway.

Here's a gist of how it may be used:

```js
    .screenshotTake("adding")
    .eiRelease("adding")
    .screenshotTake("added")
```

# input

When it comes to performing complex UI interactions, you'll most probably want to use [Selenium's Actions](https://www.selenium.dev/selenium/docs/api/javascript/module/selenium-webdriver/lib/input_exports_Actions.html) and encapsulate all that code in your own project-specific module.

But works is not always complex, and that's why there's a built-in module that allows you to easily type characters into text fields.

## `.inputClear(WebElement)

Clears a text field.

- `WebElement` is a Selenium's WebElement representing a DOM input element

## `.inputType(WebElement, text)

Replaces the current content of the given text field.

- `WebElement` is a Selenium's WebElement representing a DOM input element
- `text` is what'll be the new content

## `.inputTypeMore(WebElement, text)

Types something more, adding to what's already in the given text field.

- `WebElement` is a Selenium's WebElement representing a DOM input element
- `text` is what'll be typed

# ei

<!-- TODO: link a chapter on EI -->

These are [Endpoint Imposter](https://endpoint-imposter.js.org/) utilities built on top of the [endpoint-imposter-utils](https://github.com/lukaszmakuch/endpoint-imposter-utils) npm package.

More practical knowledge on this module can be found in other chapters of the documentation.

## `.eiUse()`

Executes a function named `_testSetHttpApiUrl` in the context of the browser. The only argument it gets is the address of the API mock. From now on it expects the app to communicate with that mock instead of the original, real API.

## `.eiRelease("someReleaseKey")`

Instructs the mocked server to release a respond.
You can find more information in [the Endpoint Imposter's documentation chapter on delaying HTTP responses](https://endpoint-imposter.js.org/doc.html#-generating-responses-delaying).

## `.eiExpectOk("/someEndpoint")`

Waits until that mocked method responds with an HTTP 200 code. It comes in handy when you want to wait for some state changes to take place on the mocked server side.

# tl (Kent C. Dodds' Testing Library)

Enables the use of the utilities from [Testing Library](https://testing-library.com/).
It works closely with the container module.

<!-- Link the container module -->

## `.tlFindByRole`, `.tlFindByLabelText`, `.tlFindByPlaceholderText`, `.tlFindByText`, `.tlFindByDisplayName`, `.tlFindByAltText`, `.tlFindByTitle`, `.tlFindByTestId`

These methods allow you to use the "find" type of queries from Testing Library. Every single of these methods has the following signature:

```
(ContainerName?, TextMatch, Options?, Callback)
```

- `ContainerName` is an optional name of the container within which the search should take place. The container must be named before it can be used. To name a container, use the container module.
- `TextMatch` is either a string or a RegExp that represents what we're looking for, like "button" or "Add".
- `Options?` is an optional object containing the various options accepted by the query you're using.
- `Callback` is a function that's passed a single argument: the found `WebElement`.

It returns the found Selenium's WebElement (wrapped in an array, so that you can chain it).

Examples:

```
.tlFindByText("add", e => e.click())
```

```
.tlFindByText("add")
.playgroundExec((foundElement) => console.log(foundElement))
```

```
.tlFindByText(/ad{2,10}s?/i, e => e.click())
```

```
.tlFindByRole(
  "button",
  {name: "add"},
  e => e.click()
)
```

```
.tlFindByPlaceholderText(
  "mainForm",
  "name",
  input => input.sendKeys("John")
)
```

# config

As you might have already seen, this package may be configured by adding a new entry to the `package.json` file, just like that:

```json
{
  "name": "your-project",
  "frontend-testing-tools": {
    "browser": {
      "default": {
        "width": 400,
        "height": 600
      }
    }
  }
}
```

Maybe you'll never have the need to define any overrides at all. Sometimes placing some values in `package.json` will be all what you'll need. But there'll be times when you'll be developing your own configurable modules or fine-tuning the behavior of the existing ones during runtime. Then you'll want to use this `config` module.

## `.configRead()`

Call this method to get the entire config.
It's populated with the default values from [the defaultConfig.js file](https://github.com/lukaszmakuch/frontend-testing-tools/blob/main/src/defaultConfig.js).
Then it's overriden by what's specified under the `frontend-testing-tools` key in the `package.json` file.
Finally, every time you call it, you get the most recent version of it with all the runtime-based overrides caused by calling the `.configOverride` method.

## `.configOverride(path, newValue)`

Overrides some path in the config. It has effect for the rest of the test. It doesn't change the `package.json` file. The change lives in memory and is visible only for the very test case that called `.configOverride`.

The `path` is exactly what [the `set` function from Lodash](https://lodash.com/docs/4.17.15#set) accepts.

# pause

## `.pauseTest()`

It pauses the execution of the test scenario and waits for user input.

It's meant to make developing and debugging tests easier and **should not be present in finished tests**, as it'd be cumbersome for other developers who would be asked to press "Return" every time they'd run that test scenario.

# playground

## `.playgroundExec(fn)`

Executes the given function and proceeds with the test scneario.

It comes in handy when you want to quickly test some ideas regarding selectors or actions, but **it should not be present in production-quality tests**.

Simply use it to experiment with some ideas and then extract them into your own module.

Here's how you can use it to test some ideas out:

```js
    .playgroundExec(async function (...args) {
      console.log({
        fetched: await testCtx[0].tlFindByText("form", /a(D{2,3})/i),
      });
    })
```

The function will receive the arguments passed to `playgroundExec` by the previous method.

<!--  TODO: link a chapter on building your own modules  -->

# container

This tiny module is responsible for naming and fetching DOM elements which may be later used to narrow down the scope of some query functions.

## `.containerSet(WebElement, name)`

- `name` is the name under which this container will be made available for `.containerGet`
- `WebElement` is a Selenium's WebElement

Most probably you want to precede it with a method that fetches some `WebElement`, such as `.tlFindByText`, so that you can chain it.

With chaining:

```js
.tlFindByText("Contact Form")
.containerSet("form")
```

Without chaining:

```js
.containerSet((await testCtx[0].tlFindByText("Contact Form"))[0], "form")
```

## `.containerGet(name)`

- `name` is the name that was used when calling the `containerSet` method

# teardown

If you need to somehow clean up after one of your test steps, this module allows you to do exactly that.

## `.teardownRegister(fn)`

Pass this method a function and it'll be executed after the entire test case is executed.
