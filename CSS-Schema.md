For change style and add your own CSS, only need replace values of `ClassesAO` properties.

## Input CSS

**JSON Schema:**

```javascript
input: {
	container: {
	   class: 'aoform-input-container'
	},
	text: {
	   class: 'aoform-input'
	}
}
```

**HTML struct**

```html
<aoform class="aoform-input-container">
  <aoform class="aoform-input" contenteditable placeholder="Name" spellcheck="false">
   ::after //label
  </aoform>
</aoform>
```

## Textarea CSS

**JSON Schema:**

```javascript
textarea: {
   class: 'aoform-textarea'
}
```

**HTML struct**

```html
<aoform class="aoform-textarea" placeholder="History of you" name="history" value contenteditable spellcheck="false">
  ::after //label
</aoform>
```
