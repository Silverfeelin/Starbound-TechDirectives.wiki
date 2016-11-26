#### Quick Reference
[tech.appendDirectives](#test)
[tech.updateDirectives](#test2)
[tech.toggleDirectives](#test3)

---

<p id="test"></p>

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

<p id="test2"></p>

```lua
tech.updateDirectives(name, directives)
```

Used to update just the directives string of previously appended directives. If the directives are enabled, they will be applied to the character automatically.

Parameter | Description
---|---
`name` | Identifier of appended directives.
`directives` | Valid [directives string](http://starbounder.org/Modding:Image_Processing_Directives). Can be empty (`""` or `nil`).

---

<p id="test3"></p>

```lua
tech.toggleDirectives(name, enabled)
```

Used to enable or disable previously appended directives. The directives will be applied to your character in both case.

Parameter | Description
---|---
`name` | Identifier of appended directives.
`enabled ` | Indicates if the appended directives should be enabled or not. Defaults to the opposite of the current status.