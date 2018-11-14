AOForm has different elements to add to the form, but they all have the same JSON scheme. We want to continue improving our open source library, so any changes or additions of new elements will be found in this documentation.

If you detect any bug or problem, please report issue for make a much better code.

### The basic and general schema is:

`type` In actual version _[v.1.0]_ is possible add `input` `select` `radio` `checkbox` `textarea` `multiselect`

`name` Can used like id in selector.

`label` Is a **placeholder** in `input` `textarea` `select` `multiselect`. In `radio` `checkbox` is a **title**.

`values` Can be a string for `input` `textarea` or array with multiples options in `radio` `checkbox` `select` `multiselect` .

**Empty example:**

```javascript
 {
  "type": "",
  "name": "",
  "label": "",
  "values": ""
 }
```