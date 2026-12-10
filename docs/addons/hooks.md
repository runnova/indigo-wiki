
### Hook API

#### `addon.registerHook(hookName, callback)`

Registers a callback for a named hook.

```js
addon.registerHook("message:received", async (payload) => {
  return payload;
});
```

| Parameter | Type | Description |
|---|---|---|
| `hookName` | `string` | Name of the hook to register. |
| `callback` | `function` | Callback executed when the hook runs. |

The callback is associated with the current add-on and is automatically removed when the add-on is unloaded.

Callbacks receive the result of the previous callback in the pipeline. They should return the original payload or a replacement value.

Returning `undefined` passes `undefined` to the next callback.

#### `addon.executeHook(hookName, data)`

Executes all callbacks registered for a hook.

| Parameter | Type | Description |
|---|---|---|
| `hookName` | `string` | Name of the hook to execute. |
| `data` | `any` | Initial value passed to the first callback. |

**Returns:** `Promise<any>` resolving to the final value returned by the hook pipeline.

Callbacks execute sequentially in registration order. Each callback receives the result of the previous callback.

If a callback throws an error, the error is logged and execution continues using the value that was passed to the failing callback.

## Hook usage

Hooks allow add-ons to inspect and transform data as it passes through the host's event pipeline.

The supplied implementation demonstrates two hook names:

| Hook | Purpose |
|---|---|
| `message:received` | Handles incoming messages. |
| `message:before-send` | Modifies outgoing message data before sending. |

These are the hook names demonstrated by the supplied source. The implementation does not define a complete hook registry or document every available event and payload.

### Handling incoming messages

The `message:received` hook can be used to inspect incoming messages and perform actions such as sending automatic replies.

Example:

```js
addon.registerHook("message:received", async (payload) => {
  if (!payload || payload.isSelf || !payload.message) {
    return payload;
  }

  const content = payload.message.content;

  if (typeof content !== "string") {
    return payload;
  }

  if (content.toLowerCase().includes("hello")) {
    await addon.messages.replyToMessage(payload.message, "Hello!", {
      channel: payload.channel,
    });
  }

  return payload;
});
```

The supplied example uses the following payload fields:

| Field | Description |
|---|---|
| `payload.isSelf` | Indicates whether the message was sent by the current user. |
| `payload.message` | Incoming message object. |
| `payload.message.id` | Message ID. |
| `payload.message.user` | Sender username. |
| `payload.message.content` | Message content. |
| `payload.channel` | Channel ID. |
| `payload.currentUser` | Current user's username. |

These fields are based on the supplied example and should not be treated as a complete or guaranteed payload schema.

### Modifying outgoing messages

The `message:before-send` hook can modify message data before it is sent.

Return a new object containing the modified data. Spread the original object to preserve other fields required by the host.

Example:

```js
addon.registerHook("message:before-send", (messageData) => {
  return {
    ...messageData,
    content: messageData.content.replace("old", "new"),
  };
});
```

### Hook implementation guidelines

- Always return the original payload when no changes are required.
- Return a replacement value when modifying the payload.
- Use `async` callbacks when an operation requires `await`.
- Validate payloads before accessing nested properties.
- Avoid duplicate actions by tracking processed message IDs when necessary.
- Keep callbacks efficient because they execute sequentially.
- Handle errors around operations that may fail.
