The API is extremely simplistic, consisting of just two functions:

## init()

You must call `init` to set up the logger. At a minimum you must specify a token:

```javascript
LE.init('YOUR-TOKEN');
```

you can also change the default parameters:


| Option        | Description           | Default |  Example  |
| ------------- | ------------- | ---- | ----- |
| __token__      | __Mandatory__. The Logentries token identifier | none | `LE.init('TOKEN')` `LE.init({token: 'TOKEN'})` |
| __ssl__      | Use SSL/TLS to send events | `true` | `LE.init({token: 'TOKEN', ssl: false})` |
| __catchall__      | Log any uncaught JavaScript exceptions. This replaces the `window.onerror` handler, but if you've specified one already, it'll invoke that one *afterwards* | `false` | `LE.init({token: 'TOKEN', catchall: true})` |
| __trace__ | Adds a randomly generated [trace code](./API#Tracing). This lets you distinguish & search for log events sent from specific user agents | `false` | `LE.init({token: 'TOKEN', trace: true})` |
| __page_info__ | Append basic information about browser capabilities. | `'never'` | todo |
| __print__ | Echo events to the screen via the `console` object. This will logged at the same level as the call to `LE`, e.g. `LE.warn` => `console.warn` | `false` | `LE.init({token: 'TOKEN', print: true})` |

#### Tracing

TODO- document trace code in detail

#### Page info

## log()

With `LE` configured, go log some events. `log` takes most of the [same arguments](https://developer.mozilla.org/en-US/docs/Web/API/console.log) as `console.log`:

```javascript
LE.log("Hello, logger!"); // Simple string-literal

var x = "logger";
LE.log("Hello, ", x, " and some objects: ", 1); // Interpolation

LE.log({hello: "logger!"}); // Object (gets logged as a key=value pair)
```