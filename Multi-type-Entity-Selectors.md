Select multiple entity types in a single entity selector by using the format:
`@e[type={<type>,...}]`. The line will be repeated for each type specified.

Regex: `@e\[[^\]]*type=\{([^\}]*)\}\]`

**This:**
```
execute as @e[type={zombie,creeper,skeleton}] run say I'm a hostile mob!
```

**Turns into this:**
```
execute as @e[type=zombie] run say I'm a hostile mob!
execute as @e[type=creeper] run say I'm a hostile mob!
execute as @e[type=skeleton] run say I'm a hostile mob!
```
