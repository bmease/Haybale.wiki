# Lockpick Command
The `#lockpick` command has your characters with lockpick pick the lock specified.

# `#lockpick help`
Display the help information for the lockpick command.
```
You say, "#lockpick help"
#lockpick <item name>: Characters with lockpick attempt to pick the item.
```

# `#lockpick <item name>`
> [!WARNING]  
> If you have multiple characters who are capable of lockpicking one character will not be able to detect that it has successfully picked a chest. To handle this edge case set `@HBLockpickDisable` on one of the characters.

All characters with a lockpick skill greater than @HBLockpickSkill will attempt to pick the `<item name>`.

### Variables Associated with `#lockpick <item name>`
- [@HBLockpickDisable](https://github.com/bmease/CheCommand/wiki/Variables#HBLockpickDisable)
- [@HBLockpicks](https://github.com/bmease/CheCommand/wiki/Variables#HBLockpicks)
- [@HBLockpickSkill](https://github.com/bmease/CheCommand/wiki/Variables#HBLockpickSkill)
- [@HBLockpickLimit](https://github.com/bmease/CheCommand/wiki/Variables#HBLockpickLimit)