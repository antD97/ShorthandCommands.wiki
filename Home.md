Shorthand Commands is a tool that enables [Minecraft](https://minceraft.net/) [datapack](https://minecraft.fandom.com/wiki/Data_pack) developers to use additional convenient syntax that makes `mcfunction` files more readable and organized. Minecraft won't recognize the additional syntax on its own, so, after creating a Shorthand Commands datapack project, the converter tool can be used to translate the special syntax into a regular datapack that Minecraft can understand.

Here you can learn about all the special syntax Shorthand Commands has to offer.

# [Function Definitions](https://github.com/antD97/ShorthandCommands/wiki/Function-Definitions)

Define multiple mcfunctions in a single `.mcfunction` file.

```
execute as @a[scores={time_alive=0}] run function example:player/on_death {
    say Oh no!
    say That hurt!
}
```

# [Line Break Backslash](https://github.com/antD97/ShorthandCommands/wiki/Line-Break-Backslash)

Break up long lines into multiple lines using `\`.

```
tellraw @a ["",{"text":"A long tellraw command\n","color":"aqua"},\
               {"text":"that you can actually read.","color":"green"}]
```

# [`$` Namespace Prefix](https://github.com/antD97/ShorthandCommands/wiki/$-Namespace-Prefix)

A shortened way of writing the namespace of your function.

```
function $:some/function
scoreboard players set @a $cool 100
```

# [Simplified Scoreboard Expressions](https://github.com/antD97/ShorthandCommands/wiki/Simplified-Scoreboard-Expressions)

A shortened way of writing `scoreboard player ...` commands.

```
#sb @s[type=creeper,scores={objective=111}] objective = 222
#sb @s[type=creeper,scores={objective=111}] objective %= @s[type=zombie,scores={objective=222}] objective"
```
