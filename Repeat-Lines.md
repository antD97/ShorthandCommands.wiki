Adding `#<n>x` to the end of a line will repeat that line `<n>` times.

**This:**
```
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0 #10x
```

**Turns into this:**
```
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
particle minecraft:ambient_entity_effect ~ ~ ~ 170 0 0 255 0
```
