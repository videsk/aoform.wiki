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
### The schemas for Inputs, Select, TextArea, Radios, Checkbox, and MultiSelect are:

**Input:**

```javascript
{
 "type": "input",
 "name": "name",
 "label": "Name",
 "values": ""
}
```

**Textarea:**

```javascript
{
 "type": "textarea",
 "name": "history",
 "label": "History of you",
 "values": "Default text like example"
}
```


**Select:**

```javascript
{
 "type": "select",
 "name": "color",
 "label": "Favorite Color",
 "values": [
	{"label":"Blue","value":"blue"},
	{"label":"Yellow","value":"yellow"},
	{"label":"Orange","value":"orange"}
 ]
}
```

**Radio:**

```javascript
{
 "type": "radio",
 "name": "contactmethod",
 "label": "Method for contact you",
 "values": [
	{"label":"Email","value":"email"},
	{"label":"Phone","value":"phone"},
	{"label":"Videocall","value":"videocall"}
 ]
}
```

**Checkbox:**

```javascript
{
 "type": "checkbox",
 "name": "pet",
 "label": "Your Pets:",
 "values": [
	{"label":"Dog","value":"dog"},
	{"label":"Cat","value":"cat"},
	{"label":"Turtle","value":"turtle"}
 ]
}
```

**Multiselect:**

```javascript
{
 "type": "multiselect",
 "name": "language",
 "label": "Select languages you speak",
 "values": [
	{"label":"Spanish","value":"spanish"},
	{"label":"English","value":"english"},
	{"label":"Russian","value":"russian"}
 ]
}
```