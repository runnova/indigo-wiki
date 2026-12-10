## The `addon` API

The loader passes one object named `addon` to `onLoad`.

| Property | Type | Description |
|---|---|---|
| `addon.id` | `string` | ID generated from the add-on URL. |
| `addon.UIClass` | `class` | Constructor for the add-on UI builder. |
| `addon.registerHook` | `function` | Registers a callback for a named hook and associates it with this add-on for cleanup. |
| `addon.executeHook` | `function` | Runs all callbacks registered for a hook, passing each callback the previous callback's result. |
| `addon.persistence` | `object` | Add-on-scoped settings persistence methods. |
| `addon.messages` | `object` | Message sending and reply methods. |
| `addon.utils` | `object` | Small text utility functions. |

### Message API

`addon.messages.sendMessage(content, options = {})`

Sends a message through the host's message-signing function.

| Parameter | Type | Description |
|---|---|---|
| `content` | `string` | Message content. |
| `options` | `object` | Optional message configuration. |

The wrapper recognizes and forwards the following options:

| Option | Type | Description |
|---|---|---|
| `attachments` | `array` | Message attachments. Defaults to `[]`. |
| `onPayload` | `function` | Callback forwarded to the underlying sender. |
| Other fields | varies | The complete options object is forwarded to the underlying sender. |

**Returns:** The return value of the underlying `sendMessage` function. Its exact return type is not defined by the supplied implementation.

```js
await addon.messages.sendMessage("Hello from my add-on");
```

`addon.messages.replyToMessage(message, content, options = {})`

Sends a reply associated with an existing message.

| Parameter | Type | Description |
|---|---|---|
| `message` | `object` or `string` | Message object or message ID. |
| `content` | `string` | Reply content. |
| `options` | `object` | Optional message configuration. |

The wrapper handles the reply target and channel as follows:

- If `message` is an object, its `id` is used as the reply target.
- Otherwise, `message` itself is used as the reply target.
- `options.channel` takes precedence over `message.channel`.
- If neither provides a channel, no channel is added by this fallback.
- `attachments` defaults to `[]`.
- `onPayload` is forwarded to the underlying sender.
- The wrapper adds `replyTo` and `channel` to the options passed to the underlying sender.

```js
await addon.messages.replyToMessage(message, "Thanks for your message", {
  channel: message.channel,
});
```

### Persistence API

The persistence API stores data under the current add-on's ID. Each add-on has its own storage namespace, so keys used by one add-on do not conflict with keys used by another.

All stored values must be JSON-serializable.

| Method | Signature | Description |
|---|---|---|
| `saveAddonData` | `(key, value)` | Saves a value under the specified key. |
| `getAddonData` | `(key, defaultValue)` | Retrieves a stored value or returns the default value. |
| `getAllAddonData` | `()` | Retrieves all stored data for the current add-on. |

Example:

```js
const { saveAddonData, getAddonData, getAllAddonData } = addon.persistence;

const settings = getAddonData("settings", {
  enabled: true,
  prefix: "!",
});

settings.enabled = false;
saveAddonData("settings", settings);

const allSettings = getAllAddonData();
```

`getAddonData` returns the supplied default value when the key is missing or the stored data cannot be read.

### Utility API

The utility API provides basic string operations.

| Method | Signature | Description |
|---|---|---|
| `addon.utils.replaceText` | `(text, from, to)` | Replaces all matches of a regular expression with the replacement string. |
| `addon.utils.contains` | `(text, substring)` | Checks whether a string contains a substring. |

Example:

```js
const hasCommand = addon.utils.contains(message, "!help");
const updated = addon.utils.replaceText(message, "hello", "hi");
```

**Implementation details:**

- `replaceText` uses `new RegExp(from, "g")`. The `from` argument is treated as a regular expression, not a literal string.
- `contains` uses `String.prototype.includes()`.
- Both methods expect inputs that support the corresponding string operations.
- Invalid regular expressions passed to `replaceText` throw an error.
