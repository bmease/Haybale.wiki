# Variables

## Warnings

### `@HBWarnLuminance`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @HBWarnLuminance| ``1300000``| Warn if the amount of luminance is above this value after turning in for luminance. |

#### Setting `@HBWarnLuminance` to 1,000,000
```
/ub mexec @HBWarnLuminance=1000000
```

## Misc.

### `@HBCheckBuffsSpell`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @HBCheckBuffsSpell| `` `Jumping Mastery Self` ``| The spell used to check remaining time of buffs. This cannot be a spell that is in your suit since it will return a large value. |

#### Setting `@HBCheckBuffsSpell` to Focus Self
```
/ub mexec @HBCheckBuffsSpell=`Focus Self`
```