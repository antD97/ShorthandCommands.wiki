Every function you define no longer requires its own file. By creating a body for a function using `{}`, you can create multiple functions inside a single `.mcfunction` file.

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

## Even works with nested scopes!

**This:**
```
# File: data/example/functions/tick

execute as @a[scores={time_alive=0}] run function example:player/on_death {

    execute if score @s deaths matches 1 run function player/died_1 {
        say Ouch!
        say That's the first time I died!
    }
    
    execute if score @s deaths matches 2 run function player/died_2 {
        say Dang it!
        say Not again!
    }
    
    execute if score @s deaths matches 3.. run function player/died_3 {
        say Gah!
        say I really gotta stop dying...
    }
}
```

**Turns into this:**
```
# File: data/example/functions/tick

execute as @a[scores={time_alive=0}] run function example:player/on_death
```

```
# File: data/example/functions/player/on_death

execute if score @s deaths matches 1 run function player/died_1

execute if score @s deaths matches 2 run function player/died_2

execute if score @s deaths matches 3.. run function player/died_3
```

```
# File: data/example/functions/player/died_1

say Ouch!
say That's the first time I died!
```

```
# File: data/example/functions/player/died_2

say Dang it!
say Not again!
```

```
# File: data/example/functions/player/died_3

say Gah!
say I really gotta stop dying...
```
execute as @e[type=creeper] run function example:hostile/say_hello
```

**Turns into this:**
```
# File: data/example/functions/tick

execute as @e[type=zombie] run function example:hostile/say_hello
execute as @e[type=skeleton] run function example:hostile/say_hello
execute as @e[type=creeper] run function example:hostile/say_hello
```

```
# File: data/example/functions/hostile/say_hello

say Hi!
say I'm a hostile mob!
```