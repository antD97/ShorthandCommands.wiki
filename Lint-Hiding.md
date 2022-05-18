Shorthand Commands does not have a VSCode language support extension, so projects that use its
syntax will be covered in error indicators. As a makeshift way of getting around this, starting a
line with `#!` followed by a space will make your text editor think that line is comment, but the
converter tool will behave as if the `#!` is not there when converting the project.

**This:**
```
#! execute as @s[scores={$deaths=1}] run function $:my_function
```

**Turns into this:**
```
execute as @s[scores={$deaths=1}] run function $:my_function
```
