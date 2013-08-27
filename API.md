The API is extremely simplistic, consisting of just two functions:

## init()

You must call `init` to set up the logger. At a minimum you must specify a token:

```javascript
LE.init('YOUR-TOKEN');
```

but you can also change the default parameters:


| Option        | Description           | Example  |
| ------------- | ------------- | ----- |
| __token__      | __Mandatory__. The Logentries token to log to | `LE.init({token: 'some token'})` |
| __ssl__      | Use SSL to send events. Defaults to `true` | `LE.init({token: 'some token', ssl: false})` |
| __catchall__      | Log any uncaught JavaScript exceptions. This replaces the `window.onerror` handler, but if you've specified one already, it'll invoke that one *afterwards*. Defaults to `false`. |   `LE.init({token: 'some token', catchall: true})` |

## log()

With `LE` configured, go log some events. `log` takes most of the [same arguments](https://developer.mozilla.org/en-US/docs/Web/API/console.log) as `console.log`:

```javascript
LE.log("Hello, logger!"); // Simple string-literal

var x = "logger";
LE.log("Hello, ", x, " and some objects: ", 1); // Interpolation

LE.log({hello: "logger!"}); // Object (gets logged as a key=value pair)
```