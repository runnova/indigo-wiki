An Indigo add-on is a JavaScript file loaded from a URL. The host fetches the file, evaluates it, and calls its global `onLoad(addon)` function when that function exists.

An add-on can:

- Subscribe to host events through hooks.
- Transform data passed through a hook pipeline.
- Send messages and replies.
- Create a UI panel containing inputs, buttons, lists, text, and sections.
- Persist add-on-specific settings in `localStorage`.
- Return an exports object from `onLoad` for the host to retain.

The add-on entry point is:

```js
function onLoad(addon) {
  // Initialize the add-on.
  // Register hooks, create UI, and load saved settings.

  return {
    // Optional public methods/data retained as addon.exports.
  };
}
```

The `onLoad` function is optional. If it is not defined, the loader returns `null` as the add-on's exports.

## Creating an add-on
1. Create a plain JavaScript file, for example `my-addon.js`. The loader evaluates the source as a function body, so write a classic script rather than an ES module:

    - Do not use `import` or `export` statements.
    - Define `function onLoad(addon) { ... }` at the top level.
    - Use the supplied `addon` object to access host capabilities.

2. Host the JavaScript source available at a URL that the browser can fetch. The server must permit the request and handle CORS.
3. Pass the add-on URL to the host's add-on loader. The add-on ID is generated from the URL. Loading the same URL again unloads the existing add-on with that ID before attempting to load the new copy.
4. Initialize settings and hooks, a usual initialization sequence is:
    1. Read saved settings with `addon.persistence.getAddonData`.
    2. Validate the stored data before using it.
    3. Register hook callbacks with `addon.registerHook`.
    4. Create a UI instance with `new addon.UIClass(addon.id)`.
    5. Add UI elements and create a panel.
    6. Return optional methods or data from `onLoad`.

## Complete example

The following example creates a note panel with persistent storage.

```
function onLoad(addon) {
  const { saveAddonData, getAddonData } = addon.persistence;

  const savedNote = getAddonData("note", "");
  const ui = new addon.UIClass(addon.id);

  const noteInput = ui.createInput("note-input", {
    label: "Note",
    placeholder: "Write a note",
    value: typeof savedNote === "string" ? savedNote : "",
  });

  const status = ui.createText("status", {
    content: "Your note is loaded.",
  });

  const saveButton = ui.createButton("save-note", {
    label: "Save note",
    primary: true,
    onClick: () => {
      saveAddonData("note", noteInput.value());
      status.setContent("Note saved.");
    },
  });

  ui.createPanel({
    title: "Notes",
    description: "A simple persistent note.",
    elements: [noteInput, saveButton, status],
  });

  return {
    getNote: () => getAddonData("note", ""),
  };
}
```

## Add-on lifecycle and management

The host's add-on manager provides functions for managing add-ons. These are not available through the `addon` object.

| Function          | Signature              | Description                                         |
| ----------------- | ---------------------- | --------------------------------------------------- |
| `loadAddon`       | `(url)`                | Fetches, evaluates, and initializes an add-on.      |
| `unloadAddon`     | `(addonId)`            | Unloads an add-on and removes registered resources. |
| `getLoadedAddons` | `()`                   | Returns all loaded add-ons.                         |
| `getAddon`        | `(addonId)`            | Returns an add-on or `undefined`.                   |
| `hasAddon`        | `(addonId)`            | Checks whether an add-on is loaded.                 |
| `registerHook`    | `(hookName, callback)` | Registers a host-level hook.                        |
| `executeHook`     | `(hookName, data)`     | Executes a hook pipeline.                           |

A loaded add-on record contains:

- `id`: Generated add-on ID.
- `url`: Add-on source URL.
- `loadedAt`: Load timestamp in milliseconds.
- `exports`: Value returned by `onLoad`, or `null`.
- `code`: Fetched JavaScript source.

### Loading and unloading

When `loadAddon(url)` is called:

1. Generates an add-on ID from the URL.
2. Unloads any existing add-on with the same ID.
3. Fetches and evaluates the source.
4. Calls the global `onLoad(addon)` function, if available.
5. Stores its return value as the add-on's `exports`.

Loading the same URL replaces the existing instance. If loading the replacement fails, the previous instance has already been unloaded.

`unloadAddon(addonId)`:

- Removes the add-on's panel (`panel-${addonId}`).
- Removes the add-on from the loaded-addons map.
- Removes hooks registered through its `addon.registerHook` wrapper.

It returns `true` if the add-on was unloaded, otherwise `false`.

Unloading does not automatically clean up arbitrary side effects such as timers, global event listeners, monkey patches, or external resources. The implementation does not provide an `onUnload` callback, so add-ons must manage their own cleanup.

## Persistence

The persistence module uses two `localStorage` keys:

| Key                 | Purpose                                         |
| ------------------- | ----------------------------------------------- |
| `indigo-addons`     | Stores loaded add-on IDs, URLs, and timestamps. |
| `indigo-addon-data` | Stores settings grouped by add-on ID.           |

The add-on-facing API exposes:

- `saveAddonData`
- `getAddonData`
- `getAllAddonData`

The persistence module also provides these internal functions:

| Function              | Signature                             | Description                                     |
| --------------------- | ------------------------------------- | ----------------------------------------------- |
| `persistAddons`       | `(addons)`                            | Saves the add-on list.                          |
| `loadPersistedAddons` | `()`                                  | Retrieves saved add-ons or returns `[]`.        |
| `saveAddonData`       | `(addonId, key, value)`               | Saves add-on data.                              |
| `getAddonData`        | `(addonId, key, defaultValue = null)` | Retrieves a value.                              |
| `getAllAddonData`     | `(addonId)`                           | Retrieves all add-on data.                      |
| `clearAddonData`      | `(addonId)`                           | Deletes one add-on's data.                      |
| `clearAllAddonData`   | `()`                                  | Clears both storage keys.                       |
| `getAddonStorageInfo` | `()`                                  | Returns storage information and estimated size. |
| `exportAddonData`     | `(addonId)`                           | Exports settings as JSON.                       |
| `importAddonData`     | `(addonId, jsonInput)`                | Imports settings from JSON or an object.        |

These internal functions are not exposed through `addon.persistence`.

### Export format

`exportAddonData(addonId)` returns a JSON string containing the add-on ID, export timestamp, and stored data.

```
{
  "addonId": "addon-example",
  "exportedAt": "2026-01-01T00:00:00.000Z",
  "data": {
    "settings": {
      "enabled": true
    }
  }
}
```

### Import behavior

`importAddonData(addonId, jsonInput)`:

- Accepts a JSON string or object.
- Imports the `data` property if it is a non-array object.
- Otherwise, treats the input itself as the settings object.
- Replaces existing settings instead of merging them.
- Throws an error for invalid JSON or invalid top-level values.

## Security and reliability

Add-ons execute JavaScript in the application's page context using `new Function`. This is not a sandbox and does not isolate add-on code from the host.

Only load add-ons from trusted sources. Remote code may change after review.

Key security considerations:

- **Code execution:** Add-ons can access browser APIs and application capabilities available in the page context.
- **Source integrity:** No signature verification or integrity checks are implemented.
- **Permissions:** There is no add-on permission system.
- **CORS:** Remote sources must allow requests from the application's origin.
- **Content Security Policy:** Policies blocking dynamic code evaluation may prevent add-ons from loading.

Merge related lifecycle detailsTrim implementation-level persistence details
