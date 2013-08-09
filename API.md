The API is extremely simplistic, consisting of just two functions:

## Init

You must call `init` to start logging. At a minimum you must specify a token, but you can also specify additional configuration options:


| Option        | Description           | Example  |
| ------------- | ------------- | ----- |
| __token__      | __Mandatory__. The Logentries token to log to | `LE.init({token: 'some token'})` |
| __ssl__      | Use SSL to send events. Defaults to `true` | `LE.init({token: 'some token', ssl: false})` |
| __onerror__      | Log any uncaught JavaScript exceptions. This replaces the `window.onerror` handler, but if you've specified one already, it'll invoke that one *afterwards*. Defaults to `false`. |   `LE.init({token: 'some token', onerror: true})` |

## Log

With `LE` configured, go log some events. `log` takes most of the [same arguments](https://developer.mozilla.org/en-US/docs/Web/API/console.log) as `console.log`