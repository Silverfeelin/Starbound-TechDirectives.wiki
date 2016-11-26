#### Quick Reference

* [applyDirectives](#applydirectives)
* [appendDirectives](#appenddirectives)
* [updateDirectives](#updatedirectives)
* [toggleDirectives](#toggledirectives)
* [updateDirectivesPriority](#updatedirectivespriority)
* [enableDirectives](#enabledirectives)
* [disableDirectives](#disabledirectives)
* [removeDirectives](#removedirectives)

[Debugging functions](#debugging)

---

### applyDirectives

```lua
tech.applyDirectives()
```

Used to tell the library to apply all directives near the end of this update tick. Note that this is automatically called by just about any other function that affects the directives.

Multiple calls within one update tick do not cause problems.

---

### appendDirectives

```lua
tech.appendDirectives(name, directives, priority, enabled)
```

Used to add a new directives string. This is generally a one-time call, and after that you want to update the appended directives. If enabled, the library will automatically apply all directives in the same update tick.

Parameter | Description
---|---
`name` | Identifier for the appended directives. Used to modify it at a later time.
`directives` | Valid [directives string](http://starbounder.org/Modding:Image_Processing_Directives). Can be empty on initialization (`""` or `nil`).
`priority` | The order priority in which directives are applied. Directives with a smaller priority value will be applied before directives with a bigger priority value.
`enabled ` | Indicates if the appended directives should be enabled or not. Defaults to `true`.

---

### updateDirectives

```lua
tech.updateDirectives(name, directives)
```

Used to update just the directives string of previously appended directives. If the directives are enabled, they will be applied to the character automatically.

Parameter | Description
---|---
`name` | Identifier of appended directives.
`directives` | Valid [directives string](http://starbounder.org/Modding:Image_Processing_Directives). Can be empty (`""` or `nil`).

---

### setDirectivesPriority

```lua
tech.updateDirectives(name, priority)
```

Used to update the priority of appended directives.

Parameter | Description
---|---
`name` | Identifier of appended directives.
`directives` | Valid [directives string](http://starbounder.org/Modding:Image_Processing_Directives). Can be empty (`""` or `nil`).

---

### toggleDirectives

```lua
tech.toggleDirectives(name, enabled)
```

Used to enable or disable previously appended directives. The directives will be applied to your character in both cases.

Parameter | Description
---|---
`name` | Identifier of appended directives.
`enabled ` | Indicates if the appended directives should be enabled or not. Defaults to the opposite of the current status.

### enableDirectives

```lua
tech.enableDirectives(name)
```

Enables previously appended directives. See [toggleDirectives](#toggledirectives).

### disableDirectives

```lua
tech.disableDirectives(name)
```

Disables previously appended directives. See [toggleDirectives](#toggledirectives).

---

### removeDirectives

```lua
tech.removeDirectives(name)
```

Used to remove previously appended directives, regardless of whether they're enabled or disabled. If the removed directives were previously enabled, the new directives will be applied to the character.

Parameter | Description
---|---
`name` | Identifier of appended directives.

---

## Debugging

You generally do not have to use these functions, but they might come in handy while implementing the library.

### getParentDirectives

```lua
tech.getParentDirectives()
```

Returns the full directives string, which is applied at the end of an update tick when `tech.applyDirectives()` is called.

### getDirectives

```lua
tech.getDirectives(name)
```

Returns the object created when appending directives, in it's current state. It is not recommended manually editing this object; the described functions on this page handle this.

Parameter | Description
---|---
`name` | Identifier of appended directives.


### logDirectives

```lua
tech.logDirectives(enabled, disabled)
```

Used to log the names of all enabled and/or disabled appended directives.

Parameter | Description
---|---
`enabled` | Indicates if enabled directives should be logged.
`disabled` | Indicates if disabled directives should be logged.
