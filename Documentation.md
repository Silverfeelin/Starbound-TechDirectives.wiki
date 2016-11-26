#### Quick Reference
[tech.appendDirectives](#test)

---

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

```lua
tech.updateDirectives(name, directives)
```

Used to update just the directives string of previously appended directives. If the directives are enabled, they will be applied to the character automatically.

Parameter | Description
---|---
`name` | Identifier of appended directives.
`directives` | Valid [directives string](http://starbounder.org/Modding:Image_Processing_Directives). Can be empty (`""` or `nil`).

