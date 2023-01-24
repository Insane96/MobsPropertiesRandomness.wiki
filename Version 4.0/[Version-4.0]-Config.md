The current config file consists of:  
* An option to let mobs use the tools properly when attacking (so Tinker's Construct tools work on mobs too)
* An option to let creepers generate a cloud of the size of the explosion
* a Debug option, disabled by default. You usually don't need this.

```toml
#If true mob attacks with Tinker tools will use the Tinker attack method. Might have side effects
"TiCon Attack" = true
#If true creeper lingering clouds size changes based off creeper explosion radius
"Better Creeper Lingering" = true
#If true, all the loaded JSONs will be logged in the mobspropertiesrandomness.log file.
Debug = false
```