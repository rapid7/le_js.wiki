1. Get the latest build [here](https://github.com/logentries/le_js/tree/master/product). You probably want to use `le.min.js` in production.

2. Include the library in your page:

```html
<html lang="en">
  <head>
    <title>your page</title>
    <script src="/js/le.min.js"></script>
    <script>
      // Set up le.js
      LE.init('YOUR-TOKEN');
    </script>
  </head>
  ...
```

3. Log some events!

```html
...
<script>
  // log something
  LE.log("Hello, logger!");
</script>
```

4. Check out the [API](https://github.com/logentries/le_js/wiki/API) for more details.

Need a token? Get a [free account](https://logentries.com/quick-start/) if you don't already have one.