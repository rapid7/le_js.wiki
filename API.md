The API is extremely simplistic, consisting of just two functions:

## Init

You must call `init` to start logging. At a minimum you must specify a token, but you can also specify additional configuration options:

| Option | Valid values | Default | Example
| `ssl`  | `true` or `false` | `true` | `LE.init({token: 'some-token', ssl: false});` |