## Initialization

Inside the `init` function of your tech script, you need to require the `techDirectives.lua` script.
Note that this script will automatically wrap code around your update function.

```lua
require "/scripts/techDirectives.lua"
```

It is also recommended to initialize the different directives you'll be using. Of course, you can initialize them without enabling them.

#### Examples

```lua
  -- Append and activate a directive string that makes the character white.
  tech.appendDirectives("white", "?setcolor=ffffff", 1)
  -- Append but do not activate a directive string that makes your character glow red.
  tech.appendDirectives("glow", "?border=2;ff0000ff;ff000000", 2, false)
```

## Updating

Inside the `update` function of your script (or wherever else really, as long as it happens after the initialization), you can append, modify or remove directives.

#### Examples

```lua
  -- Update the "white" directive string to make the character semitransparent white.
  tech.updateDirectives("white", "?setcolor=ffffff?replace;ffffff=ffffff7f")
  -- Change the priority of the glow, so it is applied before the white setcolor.
  tech.setDirectivesPriority("glow", 0)
  -- Disable the glow.
  tech.disableDirectives("glow")
```

## [[Documentation]]