# Introduction

ARTE comes with a Modals.js class module which supports four types of modal as well as several other configuration options which can be used when developing your own plugins:

| Option | Descrption and usage |
|--------|----------------------|
| type | `string`. One of `overlay`, `positioned`, `drawer`, `full-screen`. `overlay` modals are displayed in the centre of the page. `positioned` modals are displayed with their top-left corner near where you clicked your mouse and is used for our `mentions` plugin. `drawer` modals are slide-down drawers, typically used for creating and editing your own content. `full-screen` modals are like `drawer` except take up the whole screen. The default if not specified is `overlay`.|
| title | `string`. The text to appear in the header of the modal. If blank or not specified no title is displayed. |
| html | `string`. The html to display in the body of the modal. It would be unusual for this to be empty but it would be possible to display without. |
| severity | `string`. One of `info`, `warning` or `danger`. Setting this controls whether an icon is displayed (in an appropriate colour) in the modal header. If not set no icon is displayed. |
| escape | `boolean|function`. If true or a callback function the modal can be dismissed by hitting the `Escape` key. The default is false if not specified. If a callback is specified then this is invoked on escape. |
| buttons | `object`. A set of upto three buttons with optional callbacks. See example below. |
| borderRadius | `string`, e.g. `10px`. The default is none. |
| backgroundColour | `string`. Any allowed css colour specification. The default depends on which theme you selected |

# Example button specification
```
buttons: {
    cancel : { label:'Cancel' }, 
    delete : { label:'Delete', callback:()=>alert('delete')},
    confirm : {label:'Confirm', callback:()=>alert('confirm')}
}
```