# Make new or edit existing CSS conversion

The convertor converts the value by checking for matching result in [convertDictStyle.js](https://github.com/Hei-dev/ai2-Convertor/blob/main/convertDict.js).\
Values can be added or edited to make the convertor convert different values.

__This page is very much work in progress__

## Format
```JSON
"Style":
 AI2name:{
  "id":CSSname,
  "value":optionalValue
 }
```

### Param
`AI2name`: the internal element name referenced by AI2\
`CSSname`: the corresponding HTML element value. Note that the `<>` is not needed.

### For example
