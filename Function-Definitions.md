Every function you define no longer requires its own file. By creating a body for a function using `{}`, you can create multiple functions inside a single `.mcfunction` file.

Some technical details:
- When a `.mcfunction` file is created, it checks the namespace and function path used in the definition to decide where to create the file. For example, this definition: `example:hostile/say_hello {...}` will create a `say_hello.mcfunction` file in a directory named `hostile` in the namespace `example` of your datapack. You can create additional namespaces and directories this way.
- While it does not affect how functions are created at all, you can nest function definitions inside of other function definitions.

# Define and Execute Functions

You can define a function right when you are first using it. If you follow your `function` command with a `{`, the lines that follow until the closing `}` will be used to create a new function file for you.

Regex: `(?:^|^.*\s*)function (\S+):(\S+) \{\s*$`

**This:**
```
# File: data/example/functions/tick

execute as @a[scores={time_alive=0}] run function example:player/on_death {
    say Oh no!
    say That hurt!
}
```

**Turns into this:**
```
# File: data/example/functions/tick

execute as @a[scores={time_alive=0}] run function example:player/on_death
```

```
# File: data/example/functions/player/on_death

say Oh no!
say That hurt!
```

# Define a Function Without Running It

If you want to define a function without running it, drop the preceding `function` keyword. The `.mcfunction` file for the function will be created, and your function definition will be removed from the file you wrote it in.

Regex: `^\s*(\S+):(\S+) \{\s*$`

**This:**
```
# File: data/example/functions/tick

example:hostile/say_hello {
    say Hi!
    say I'm a hostile mob!
}

execute as @e[type=zombie] run function example:hostile/say_hello
execute as @e[type=skeleton] run function example:hostile/say_hello
```

**Turns into this:**
```
# File: data/example/functions/tick

execute as @e[type=zombie] run function example:hostile/say_hello
execute as @e[type=skeleton] run function example:hostile/say_hello
```

```
# File: data/example/hostile/say_hello

say Hi!
say I'm a hostile mob!
```
