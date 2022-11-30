Relative path with `:` is parsed as absolute by `URL`
```js
// output: http://test.com/v1/jau
new URL('jau', 'http://test.com/v1/').toString()

// output: 'jau:hei'
new URL('jau:hei', 'http://test.com/v1/').toString()
```
