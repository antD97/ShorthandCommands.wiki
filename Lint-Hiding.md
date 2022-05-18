Shorthand Commands does not have a VSCode language support extension, so projects that use its
syntax will sometimes get error indicators. As a makeshift way of getting around this, starting a
line with `#!` followed by a space will make your text editor think that line is comment, but the
converter tool will behave as if the `#!` is not there when converting the project.

**This:**
```
function my_namespace:introduce
#! {
    say Hello!
    say I am @s!
#! }

#! tellraw @a ["",{"text":"A long tellraw command\n","color":"aqua"},\
               #! {"text":"that you can actually read.","color":"green"}]
```

**Turns into this:**
```
function my_namespace:introduce
{
    say Hello!
    say I am @s!
}

tellraw @a ["",{"text":"A long tellraw command\n","color":"aqua"},\
               {"text":"that you can actually read.","color":"green"}]
```
