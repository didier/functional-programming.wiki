# ✓ Cleaning Data

In order to properly clean up the datasets from _Information Design_ using functional programming, I've decided to split up my most used 'cleanup functions' into a seperate file called [`utils.js`](https://github.com/didiercatz/functional-programming/blob/main/utils.js).

## Utility Functions


### `replaceAll`
```js
/**
 * 
 * @param {String} string String to replace parts of
 * @param {String} replace Part of string to replace
 * @param {String} replaceBy Part to replace with
 * @returns `String`
 */
const replaceAll = (string, replace, replaceBy) => {
  const regex = new RegExp(replace, 'g')
  const newString = string.replace(regex, replaceBy)
  return newString
}
```