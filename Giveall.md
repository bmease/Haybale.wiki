# Giveall Command
The `#giveall` command has your characters give all of a specific item to players/NPCs.

# `#giveall help`
Display the help information for the give command.
```
You say, "#give help"
#giveall <item name> to <person name>: All characters give all the items in inventory to the person.
#giveall <item name>: All characters give all the items in inventory to the person who issued the command.
```

# `#giveall <item name> to <person name>`
All characters give all items specified in `<item name>` to the person specified in `<person name>`
```
You say, "#giveall Legendary Key to Che de Pa"
Che de Ma gives you Legendary Key.
Che de Ma gives you Legendary Key.
Che de Ma gives you Legendary Key.
Che de Eu gives you Legendary Key.
Che de Ma tells you, "Gave Legendary Key"
Che de Eu tells you, "Gave Legendary Key"
```

# `#giveall <item name>`
All characters give all the items specified in `<item name>` to the person who issued the command.
```
You say, "#giveall Legendary Key"
Che de Ma gives you Legendary Key.
Che de Ma gives you Legendary Key.
Che de Ma gives you Legendary Key.
Che de Eu gives you Legendary Key.
Che de Eu tells you, "Gave Legendary Key"
Che de Ma tells you, "Gave Legendary Key"
```