# Introduction

Plugins reside in the `src/plugins/` folder and are written as ES6 modules. Each plugin exports one or more button objects, each with a set of mandatory and optional attributes. Additionally, a plugin may have additional module wide methods that require custom implementation. For example, the `mentions` plugin is configures as follows prior to instantiating the editor:

```
ARTE.Mentions.setup(['David','William', 'Jenny','Sally', 'Sarah', 'Susan','Brian'])
```

In theory a plugin could have as many of these custom methods as you like but in practice it would be better to minimise the number and ideally follow the pattern here with a single setup function, which can of course take any required parameters specific to the plugin.

Referring to `src/plugins/blocks.js` we see a number of buttons declared, including the following:

```
const options = {setState}
export const H1 = new ToolbarButton( 'block', 'H1', 'Heading 1', Icons.h1, click, options )
```

Here the button `H1` is created as an instance of the `ToolbarButton` class and takes the following parameters (refer to `src/ToolbarButton.js`):


| Parameter | Type | Description |
|-----------|------|-------------|
| `type` | string | Allowed values: 'block','list','style','detached','custom' |
| `tag` | string | The tag as inserted in the dom. e.g. H1, P, CUSTOM |
| `label` | string | Generally used as the title of the button but could also be displayed |
| `icon` | string | The icon to use for the button |
| `click` | function | The callback invoked when the button is clicked |
| `options` | object | Optional methods and data. |

All parameters apart from options are mandatory. 

# Flavours

Plugins come in two flavours:

1. Passive 
2. Active (hence the name ARTE)

Passive plugins perform some operation on the editor, updating the content and then exit. Active plugins perform the same actions but expose the ability to edit the inserted content, such as with a visible `edit` button or simply by supporting a _click_, _double-click_ or _right-click_ interaction, the choice being yours.

`Block` and `list` elements relate to normal HTML block tags, such as headings, paragraphs and ordered lists. Inline `style` elements are implemented (for consistency) with styled `span` elements that may contain one or more `style:value` pairs in their `style` attribute.

The `buffer` type can be ignored as this is a special type reserved for handling undo/redo operations.

The `custom` type of plugin is used to insert and manage your own content. For examples of these with different edit interactions refer to:

```
src/plugins/links.js
src/plugins/custom.js
```

The former inserts links which can then be clicked to edit, delete or navigate to the link in a new tab. The latter inserts a custom set of properties with an associated edit button which can be clicked to edit or delete.

# Optional button methods

The full set of optional button methods is as follows:

| Attribute | Usage |
|-----------|-------|
| init   | `method`. Perform initial format of custom components in the editor, such as converting a compact data representation to a human readable format, and also to add event handlers for active plugins. |
| setState | `method`. Set the disabled and active states of a button. All buttons should be disabled if no range is selected in the editor, apart from the two buffer buttons, which depend on the state of the editor buffer. The active state is implemented by adding the `active` class to a button element in the toolbar, in order to match the current selection. So for example, selecting `bold` text should make the `bold` button active.
| style | `string`. For inline styles only, the style is represented as a string in one of two formats: such as `style:value` pairs in the `src/plugins/styles.js` plugin or style only, such as `color` in the `src/plugins/colours.js` plugin. Note that the `styles.js` plugin also exports its `click` method so that other plugins can take advantage of its styling capabaility. `colours.js` is a good example of the way this works, since the style value is not known until run time when it is chosen by the user via a dialogue. |
| addEventHandlers | `method`. This method should reapply any required events handlers after any operations updating the editor dom tree. |
| clean | `method`. This method will be invoked when the editor `save` method is invoked in order to clean any custom content. For example, a `clean` method could minimise a custom component by removing any decorations applied in the `init` method. This method can be added for any button, not just active elements.|
| shortcut | `array`. A two-key sequence to trigger the button click event, such as [`@`,`Tab`] where `@` is the shortcut key and `Tab` is the trigger key. |
| sidebar | `method`. Returns an object with with properties: `icon`, `label` and `content` with which to populate a tabbed sidebar. This method can be added for any button, not just active elements. A sidebar is added to the editor automatically if there is at least one button with a sidebar method. Each sidebar method populates its own tab in the sidebar. The sidebar can be opened and closed as required. Typically, content in the sidebar will be hyperlinked to the matching content in the editor body to aid navigation.|


# Update ARTE.js

The source file `src/js/ARTE.js` defines which modules are available to your application and should be updated following and changes to the plugins that you want to use:

```
import Editor from './Editor.js'
import Modal from './Modal.js'
import * as Icons from './icons.js'
import * as Buffer from './plugins/buffer.js'
import * as Blocks from './plugins/blocks.js'
import * as Styles from './plugins/styles.js'
import * as Mentions from './plugins/mentions.js'
import * as Links from './plugins/links.js'
import * as Colours from './plugins/colours.js'
import * as Custom from './plugins/custom.js'
import * as Comments from './plugins/comments.js'
import * as Settings from './plugins/settings.js'

export {
    Editor,
    Modal,
    Buffer,
    Blocks,
    Styles,
    Mentions,
    Links,
    Colours,
    Custom,
    Comments,
    Settings,
    Icons
}
```

Update this file as required, particularly before running a build script.