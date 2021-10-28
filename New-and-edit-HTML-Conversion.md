# Make new or edit existing HTML conversion

The convertor converts the value by checking for matching result in [convertDict.js](https://github.com/Hei-dev/ai2-Convertor/blob/main/convertDict.js).<br />
Values can be added or edited to make the convertor convert different values.

## Format
`Tag <br />
-AI2name : HTMLname`

### Param
`AI2name`: the internal element name referenced by AI2<br />
`HTMLname`: the corresponding HTML element value. Note that the `<>` is not needed.

### For example,
Text Box name in AI2: `TextBox`<br />
Text Box element in HTML: `<input type='text'>`<br />
The sample JSON code: `"TextBox":"input type'text'"`