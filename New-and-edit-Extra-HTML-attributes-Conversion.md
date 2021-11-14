# Make new or edit existing Extra HTML attributes conversion

The convertor converts the value by checking for matching result in [convertDictExtra.js](https://github.com/Hei-dev/ai2-Convertor/blob/main/convertDictExtra.js).\
Values can be added or edited to make the convertor convert different values.

## Format
```[JSON]
Tag
"___AI2name___" : 
  "id" : "***HTMLname***",
  "value" : "***Default value***"
```

### Param
`AI2name`: the internal element name referenced by AI2\
`HTMLname`: the corresponding HTML element value. Note that the `=` is not needed.

### For example,
Text Box name in AI2: `TextBox`<br />
Text Box element in HTML: `<input type='text'>`<br />
The sample JSON code: `"TextBox":"input type'text'"`