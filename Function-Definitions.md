Every function definition no longer requires its own file. By creating a body for a function using
`{}`, multiple functions can be created inside a single `.mcfunction` file.

# Define and Execute Functions

Functions can be defined when they are first being executed. By following a `function` command with
a `{`, the lines that follow it until the closing `}` will be used to create a new function file.

Regex: `(?:^|^.*\s*)function (\S+):(\S+) \{\s*$`

**This:**
```
# File: data/example/functions/tick.mcfunction

execute as @a[scores={time_alive=0}] run function example:player/on_death {
    say Oh no!
    say That hurt!
}
```

**Turns into this:**
```
# File: data/example/functions/tick.mcfunction

execute as @a[scores={time_alive=0}] run function example:player/on_death
```

```
# File: data/example/functions/player/on_death.mcfunction

say Oh no!
say That hurt!
```

# Define a Function Without Running It

To define a function without executing it, drop the preceding `function` keyword. The `.mcfunction`
file for the function will be created, and the function definition will be removed from the file it
was written in.

Regex: `^\s*(\S+):(\S+) \{\s*$`

**This:**
```
# File: data/example/functions/tick.mcfunction

example:hostile/say_hello {
    say Hi!
    say I'm a hostile mob!
}

execute as @e[type=zombie] run function example:hostile/say_hello
execute as @e[type=skeleton] run function example:hostile/say_hello
```

**Turns into this:**
```
# File: data/example/functions/tick.mcfunction

execute as @e[type=zombie] run function example:hostile/say_hello
execute as @e[type=skeleton] run function example:hostile/say_hello
```

```
# File: data/example/hostile/say_hello.mcfunction

say Hi!
say I'm a hostile mob!
```

# Additional Details

- When a `.mcfunction` file is created, it checks the namespace and function path used in the
  definition to decide where to create the file. For example, this definition:
  `example:hostile/say_hello {...}` will create a `say_hello.mcfunction` file in a directory named
  `hostile` in the namespace `example` of the converted datapack. Namespaces and directories will
  be created automatically for the new file.

- While it does not affect how the function files are generated, function definitions can be nested
  inside of other function definitions.

- `.mcfunction` files that end up with no executable commands after being converted will not be
  saved to the final converted datapack. This means that a `.mcfunction` files can be used solely
  for defining functions and will not needlessly become an empty function.
