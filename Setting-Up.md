## Initialization

Inside the `init` function of your tech script, you need to require the `techDirectives.lua` script.
Note that this script will automatically wrap code around your update function.

```lua
require "/scripts/techDirectives.lua"
```

It is also recommended to initialize the different directives you'll be using. Of course, you can initialize them without enabling them.

## Updating

Inside the `update` function of your script (or wherever else really, as long as it happens after the initialization), you can append, modify or remove directives.

## [[Documentation]]