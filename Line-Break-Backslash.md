By ending a line with a `\`, long lines can be broken up into multiple lines. 

Some technical details:
- When lines are concatenated by the tool, only the `\` is removed from the first line and all leading whitespace is removed from the second line. To ensure there is a space between the two lines after they are joined, put a space before the `\`. To ensure there is no space, don't put a space before the `\`.

**This:**
```
tellraw @a ["",{"text":"A long tellraw command\n","color":"aqua"},\
               {"text":"that you can actually read.","color":"green"}]
```

**Turns into this:**
```
tellraw @a ["",{"text":"A long tellraw command\n","color":"aqua"},{"text":"that you can actually read.","color":"green"}]
```
