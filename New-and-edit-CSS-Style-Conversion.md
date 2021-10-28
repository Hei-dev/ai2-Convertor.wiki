# Make new or edit existing CSS conversion

The convertor converts the value by checking for matching result in [convertDictStyle.js](https://github.com/Hei-dev/ai2-Convertor/blob/main/convertDict.js).\
Values can be added or edited to make the convertor convert different values.

__This page is very much work in progress__

## Syntax / Format
```JSON
"Style":
 AI2name:{
  "id":CSSname,
  "value":optionalValue
 }
```

### Fields
`AI2name`: the internal element name referenced by AI2\
`CSSname`: the corresponding CSS property value. Note that the `:` **is needed**.
`optionalvalue`: the optional value for the CSS:\
- For property with no need to add / edit the orginal value, leave this blank (`""`)
- For property with a unit at the end, enter the unit (e.g. `px`)
- For property that needs processing (i.e. the value in AI2 is completely different in CSS), create each option as an JSON object. (WIP)

### For example
