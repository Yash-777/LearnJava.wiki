#### [String.prototype.split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)

> `str.split([separator[, limit]])`
```js
function getDoubleVal(str) {
    var sp = str.split(".", 2);
    console.log('SP:', sp);

    var ret = '';
    if (sp[0] != undefined) {
       ret += sp[0];
    }

    if (sp[1] != undefined) {
       ret += '.'+ sp[1];
    }

    console.log('Return:', ret);
    return ret;
}

getDoubleVal('10.4.5');
getDoubleVal('10');
getDoubleVal('10.4');
```