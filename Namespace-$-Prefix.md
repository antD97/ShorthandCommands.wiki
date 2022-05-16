# `$` Prefix

It's pretty common to use the namespace as a prefix to scoreboard objective names. To keep objective names short, all `$` get replaced with the namespace of the function followed by an `_`. This can help to keep scoreboard objective names shorter and more readable.

**This:**
```
# File: data/my_example_datapack/functions/load.mcfunction

scoreboard players set @a $cool 100
```

**Turns into this:**
```
# File: data/my_example_datapack/functions/load.mcfunction

scoreboard players set @a my_example_datapack_cool 100
```

# `$:` Prefix

It's also pretty common to use the repeat the namespace of a function. To keep function calls short and readable, all `$:` get replaced with the namespace of the function followed by an `:`.

**This:**
```
# File: data/my_example_datapack/functions/load.mcfunction

function $:some/function
```

**Turns into this:**
```
# File: data/my_example_datapack/functions/load.mcfunction

function my_example_datapack:some/function
```
