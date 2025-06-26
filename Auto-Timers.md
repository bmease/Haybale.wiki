# Auto Timers
Haybale allows you to schedule other metas to run automatically at specific times. This allows you the flexibility to automatically recomp at specific times, run specific quests, or do anything else a meta is capable of.

## How to Enable or Disable Auto Timers
Auto timers are set to run by default. To change if they run or not set the variable `@HBAutoTimers`.

### Enable the Running of Auto Timers
```/ub mexec @HBAutoTimers=true```

### Disable the Running of Auto Timers
```/ub mexec @HBAutoTimers=false```

## Adding a Meta to Run at a Certain Time
The `@AutoTimersMeta` variable holds the information about what metas run when. It is a list with the following format:

| Position   | Value                 | Type | Example |
| ---------- | --------------------- | ---- |-------: |
| 0          | Hour (12-hour format) | Number | `2`  |
| 1          | Minutes               | Number | `30` |
| 2          | Seconds               | Number | `0`  |
| 3          | AM or PM              | String | `AM` |
| 4          | List of metas to run without file extension | List   | ```listcreate[`ExampleMeta1`, `ExampleMeta2`]``` |

### Running a single meta at 11:00:00 AM
```/ub mexec listadd[@HBAutoTimersMetas, listcreate[11, 00, 00, `AM`, listcreate[`HaybaleNavChair`]]]```

### Running multiple metas at 12:15:00 PM
```/ub mexec listadd[@HBAutoTimersMetas, listcreate[12, 15, 00, `PM`, listcreate[`HaybaleNavRecomp`, `HaybaleNavChair`]]]```

## Notes
- Times must be entered in 12-hour format with `AM` or `PM`.
- Metas should be listed without the `.met` file extension.
- The timer checks occur based on your system clock — make sure your computer's time is accurate.
- You can add multiple timers to run different metas at different times.