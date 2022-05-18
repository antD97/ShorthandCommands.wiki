Shorthand Commands is a simple transpiler tool that enables [Minecraft](https://minceraft.net/)
[datapack](https://minecraft.fandom.com/wiki/Data_pack) developers to use additional convenient
syntax that makes `.mcfunction` files more readable and organized. Checkout the
[project page](https://github.com/antD97/ShorthandCommands) for a detailed readme.

Here you can learn about all the special syntax Shorthand Commands has to offer.

# [Function Definitions](Function-Definitions)

Define multiple mcfunctions in a single `.mcfunction` file.

```
execute as @a[scores={time_alive=0}] run function example:player/on_death {
    say Oh no!
    say That hurt!
}
```

# [Line Break Backslash](Line-Break-Backslash)

Break up long lines into multiple lines using `\`.

```
tellraw @a ["",{"text":"A long tellraw command\n","color":"aqua"},\
               {"text":"that you can actually read.","color":"green"}]
```

# [`$` Namespace Prefix]($-Namespace-Prefix)

A shortened way of writing the namespace of your function.

```
function $:some/function
scoreboard players set @a $cool 100
```

# [Simplified Scoreboard Expressions](Simplified-Scoreboard-Expressions)

A concise way of writing `scoreboard player ...` commands.

```
#!sb @s[type=creeper,scores={objective=111}] objective = 222
#!sb @s[type=creeper,scores={objective=111}] objective %= @s[type=zombie,scores={objective=222}] objective"
```

# [Repeat Lines](Repeat-Lines)

Repeat a line `n` times.

```
#!10x particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
```

# [Multi-type Entity Selectors](Multi-type-Entity-Selectors)

Select multiple entity types in a single entity selector.

```
execute as @e[type={zombie,creeper,skeleton}] run say I'm a hostile mob!
```

# [Lint Hiding](Lint-Hiding)

A makeshift way of hiding text editor error indicators.

```
#! execute as @s[scores={$deaths=1}] run function $:my_function
```
