
## Add-on UI API

The UI API allows an add-on to create a panel containing inputs, buttons, lists, text blocks, and sections.

Create a UI builder using the current add-on ID:

```js
const ui = new addon.UIClass(addon.id);
```

Each UI element is stored in the builder's element map and identified by its ID. Element IDs should be unique within the add-on.

### UI methods

| Method | Signature | Description |
|---|---|---|
| `createInput` | `(id, options)` | Creates a text input. |
| `createButton` | `(id, options)` | Creates a button. |
| `createList` | `(id, options)` | Creates a list with removable items. |
| `createText` | `(id, options)` | Creates a text block. |
| `createSection` | `(id, options)` | Creates a section containing other elements. |
| `createPanel` | `(options)` | Creates and registers the add-on panel. |
| `updateElement` | `(elementId, updates)` | Updates an existing element's properties. |
| `getElement` | `(elementId)` | Retrieves an element by ID. |
| `removeElement` | `(elementId)` | Removes an element from the builder's element map. |
| `getAllElements` | `()` | Returns all elements in the builder's element map. |

### `createInput(id, options)`

Creates a text input.

| Option | Type | Default | Description |
|---|---|---|---|
| `label` | `string` | `"Input"` | Input label. |
| `placeholder` | `string` | `""` | Placeholder text. |
| `value` | `string` | `""` | Initial input value. |
| `onChange` | `function` or `null` | `null` | Callback invoked with the new input value. |

The returned element exposes the following fields and methods:

| Member | Description |
|---|---|
| `type` | Element type: `"input"`. |
| `id` | Element ID. |
| `label` | Input label. |
| `placeholder` | Placeholder text. |
| `value()` | Returns the current input value. |
| `setValue(value)` | Updates the input value. |
| `onChange` | Input change callback. |

Example:

```js
const nameInput = ui.createInput("name", {
  label: "Display name",
  placeholder: "Enter a name",
  value: "",
  onChange: (value) => console.log("Name:", value),
});

const currentName = nameInput.value();
nameInput.setValue("Indigo user");
```

### `createButton(id, options)`

Creates a button.

| Option | Type | Default | Description |
|---|---|---|---|
| `label` | `string` | `"Button"` | Button label. |
| `onClick` | `function` or `null` | `null` | Callback invoked when clicked. |
| `primary` | `boolean` | `false` | Applies the primary button style. |
| `danger` | `boolean` | `false` | Applies the danger button style. |

The returned element includes `type`, `id`, `label`, `onClick`, `primary`, and `danger`.

Example:

```js
ui.createButton("save", {
  label: "Save settings",
  primary: true,
  onClick: () => {
    console.log("Save clicked");
  },
});
```

### `createList(id, options)`

Creates a list whose items can be removed by the user.

| Option | Type | Default | Description |
|---|---|---|---|
| `label` | `string` | `"List"` | List label. |
| `items` | `array` | `[]` | Initial list items. |
| `onRemove` | `function` or `null` | `null` | Callback invoked with `(index, item)` before removal. |
| `renderItem` | `function` or `null` | `null` | Converts an item into display content. |

The returned element exposes the following members:

| Member | Description |
|---|---|
| `items()` | Returns the current item array. |
| `setItems(itemsOrUpdater)` | Replaces the items or updates them using a function. |
| `onRemove` | Item removal callback. |
| `renderItem` | Optional item renderer. |
| `label` | List label. |

The `renderItem` callback accepts a string or an object containing a `content` property. Other return values are converted using `String(item)`.

Example:

```js
const entries = ui.createList("entries", {
  label: "Entries",
  items: ["First", "Second"],
  onRemove: (index, item) => {
    console.log("Removing", index, item);
  },
  renderItem: (item) => `Entry: ${item}`,
});

entries.setItems([...entries.items(), "Third"]);
```

**Implementation details:**

- `setItems` accepts either an array or an updater function.
- `onRemove(index, item)` runs before the UI removes the selected item.
- If the callback also modifies an external data array, that change must be persisted separately.
- List elements do not implement a `setLabel()` method. Changing the `label` property directly is not guaranteed to update the rendered UI.

### `createText(id, options)`

Creates a text block.

| Option | Type | Default | Description |
|---|---|---|---|
| `label` | `string` | `""` | Optional text label. |
| `content` | `string` | `""` | Initial text content. |
| `className` | `string` | `""` | Additional CSS class name. |

The returned element exposes:

| Member | Description |
|---|---|
| `content()` | Returns the current text content. |
| `setContent(value)` | Updates the text content. |

Example:

```js
const status = ui.createText("status", {
  label: "Status",
  content: "Ready",
});

status.setContent("Connected");
```

### `createSection(id, options)`

Creates a section containing other UI elements.

| Option | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | `"Section"` | Section heading. |
| `children` | `array` | `[]` | Elements contained in the section. |
| `collapsible` | `boolean` | `false` | Whether the section can be collapsed. |

The returned section exposes:

| Member | Description |
|---|---|
| `isExpanded()` | Returns whether the section is expanded. |
| `setIsExpanded(valueOrUpdater)` | Updates the expanded state. |

Non-collapsible sections display their title as a heading.

Collapsible sections display a toggle button and start collapsed.

Example:

```js
const details = ui.createSection("details", {
  title: "Advanced details",
  collapsible: true,
  children: [status],
});
```

###  `createPanel(options)`

Creates and registers the add-on's UI panel.

| Option | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | `"Addon"` | Panel title. |
| `description` | `string` | `""` | Optional panel description. |
| `elements` | `array` | `[]` | Top-level UI elements. |

Example:

```js
ui.createPanel({
  title: "My Add-on",
  description: "A short description of what it does.",
  elements: [status, details],
});
```

The panel ID is generated using the format `panel-${addonId}`.

Creating another panel for the same add-on uses the same panel ID.

### Updating and removing elements

Use `getElement` to retrieve an existing element and `updateElement` to assign new properties.

```js
const element = ui.getElement("status");

if (element) {
  ui.updateElement("status", {
    label: "New label",
  });
}

ui.removeElement("status");

const allElements = ui.getAllElements();
```

`updateElement` uses `Object.assign` to update the element. It does not validate properties or automatically create reactive state for arbitrary updates.

`removeElement` only removes the element from the builder's element map. It does not remove the element from a panel that has already been created.

To update an existing panel's contents, modify its `elements` array or recreate the panel.
