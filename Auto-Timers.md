# Auto Timers
Haybale allows you to schedule other metas to run automatically at specific times. This allows you the flexibility to automatically recomp at specific times, run specific quests, or do anything else a meta is capable of.

## How to Enable or Disable Auto Timers
Auto timers are set to run by default. To change if they run or not set the variable `@HBAutoTimers`.

### Enable the Running of Auto Timers
```
/ub mexec @HBAutoTimers=true
```

### Disable the Running of Auto Timers
```
/ub mexec @HBAutoTimers=false
```

## How to Schedule a Meta to Run Automatically
The `@HBAutoTimersMetas` variable holds the information about what metas run when. It is a list with the following format:

| Position   | Value                 | Type | Example |
| ---------- | --------------------- | ---- |-------: |
| 0          | Hour (12-hour format) | Number | `2`  |
| 1          | Minutes               | Number | `30` |
| 2          | Seconds               | Number | `0`  |
| 3          | AM or PM              | String | `AM` |
| 4          | List of metas to run without file extension | List   | ```listcreate[`ExampleMeta1`, `ExampleMeta2`]``` |

### Running a single meta at 11:00:00 AM
```
/ub mexec listadd[@HBAutoTimersMetas, listcreate[11, 00, 00, `AM`, listcreate[`HaybaleNavChair`]]]
```

### Running multiple metas at 12:15:00 PM
```
/ub mexec listadd[@HBAutoTimersMetas, listcreate[12, 15, 00, `PM`, listcreate[`HaybaleNavRecomp`, `HaybaleNavChair`]]]
```

## How to Return Control to Haybale After a Meta
When your scheduled meta finishes its tasks, it should return control back to Haybale so that Haybale can continue managing timers and other metas. To help with this the following variable is set with the name of the calling meta: `$HBReturnMeta`. Haybale will handle loading the next scheduled meta if there is one available. There is no need for you to do anything but return to Haybale when you are done with your tasks.

### Example of returning to Haybale
```
IF: Always
		DO: ChatExpr {`/vt meta load `+$HBReturnMeta}
```
Place this at the end of your meta to ensure it properly hands control back to Haybale. Haybale will then automatically load the next scheduled meta if there is one.


## Notes
- Times must be entered in 12-hour format with `AM` or `PM`.
- Metas should be listed **without** the `.met` file extension.
- The timer checks occur based on your system clock — make sure your computer's time is accurate.
- You can add multiple timers to run different metas at different times.