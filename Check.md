# Check Command
The `#check` command is used to get information about characters.

## `#check help`
```
You say, "#check help"
#check buffs: check how much time is left on each characters buffs.
#check luminance: check how much luminance each character has.
#check level: check what level each character is.
#check landblock: check what landblock each character is in.
#check landcell: check what landcell each character is in.
#check settings: check the settings (Toggle Vitals, Buff, Combat, Nav, Loot) of all characters.
```

## `#check buffs`
Check how much time is left on each characters buffs.

```
You say, "#check buffs"
[Fellowship] You say, "Buffs: 2 hours, 5 minutes, 49 seconds"
[Fellowship] Che de Ma says, "Buffs: 0 hours, 36 minutes, 5 seconds"
[Fellowship] Che de Eu says, "Buffs: 0 hours, 35 minutes, 59 seconds"
```
### Options Associated with `#check buffs`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @CCCheckBuffsSpell| `Jumping Mastery Self`| The spell used to check remaining time of buffs. This cannot be a spell that is in your suit since it will return a large value. |

## `#check luminance`
Check how much luminance each character has.

```
You say, "#check luminance"
[Fellowship] Che de Eu says, "Luminance: 12,896"
[Fellowship] Che de Ma says, "Luminance: 41,769"
[Fellowship] You say, "Luminance: 2,500,000"
```

## `#check level`
Check what level each character is.

```
You say, "#check level"
[Fellowship] Che de Ma says, "Level: 275"
[Fellowship] You say, "Level: 275"
[Fellowship] Che de Eu says, "Level: 275"
```

## `#check landblock`
Check what landblock each character is in.

```
You say, "#check landblock"
[Fellowship] Che de Ma says, "Landblock: 0x80000000"
[Fellowship] Che de Eu says, "Landblock: 0x80000000"
[Fellowship] You say, "Landblock: 0x80000000"
```

## `#check landcell`
Check what landcell each character is in.

```
You say, "#check landcell"
[Fellowship] Che de Eu says, "Landblock: 0x80000000"
[Fellowship] Che de Ma says, "Landblock: 0x80000000"
[Fellowship] You say, "Landblock: 0x80000000"
```

## `#check settings`
Check the settings (Toggle Vitals, Buff, Combat, Nav, Loot) of all characters.

```
You say, "#check settings"
[Fellowship] Che de Ma says, "Toggle Vitals: On, Buff: On, Combat: On, Nav: On, Loot: Off"
[Fellowship] You say, "Toggle Vitals: Off, Buff: Off, Combat: On, Nav: On, Loot: Off"
[Fellowship] Che de Eu says, "Toggle Vitals: On, Buff: On, Combat: On, Nav: On, Loot: Off"
```