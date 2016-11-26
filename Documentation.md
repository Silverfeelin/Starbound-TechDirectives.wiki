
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

#### Examples

```lua
  -- Append and activate a directive string that makes your character white.
  tech.appendDirectives("white", "?setcolor=ffffff", 1)
  -- Append but do not activate a directive string that makes your character glow red.
  tech.appendDirectives("glow", "?border=2;ff0000ff;ff000000", 2, false)
```