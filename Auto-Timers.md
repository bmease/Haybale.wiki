# Auto Timers
Haybale allows the ability to run metas automatically at certain times.

## Enabling or Disabling Auto Timers
Auto timers are set to run by default. To change if they run or not set the variable `@HBAutoTimers`.

### Enable the Running of Auto Timers
```/ub mexec @HBAutoTimers=true```

### Disable the Running of Auto Timers
```/ub mexec @HBAutoTimers=false```

## Adding a Meta to Run at a Certain Time
The `@AutoTimersMeta` variable holds the information about what metas run when. It is a list with the following format:

| Position   | Value               | Type | Example |
| ---------- | ------------------- | ---- |-------: |
| 0          | Hour                | Number | `2`  |
| 1          | Minutes             | Number | `30` |
| 2          | Seconds             | Number | `0`  |
| 3          | AM or PM            | String | `AM` |
| 4          | List of metas to run without file extension | List   | ```listcreate[`ExampleMeta1`, `ExampleMeta2`]``` |

### Running a single meta at 11:00:00 AM
```/ub mexec listadd[@HBAutoTimersMetas, listcreate[11, 00, 00, `AM`, listcreate[`HaybaleNavChair`]]]```

### Running multiple metas at 12:15:00 PM
```/ub mexec listadd[@HBAutoTimersMetas, listcreate[12, 15, 00, `PM`, listcreate[`HaybaleNavRecomp`, `HaybaleNavChair`]]]```