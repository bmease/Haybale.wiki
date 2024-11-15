# Variables

## Warnings

### `@CCWarnLuminance`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @CCWarnLuminance| ``1300000``| Warn if the amount of luminance is above this value after turning in for luminance. |

#### Setting `@CCWarnLuminance` to 1,000,000
```
/ub mexec @CCWarnLuminance=1000000
```

## Misc.

### `@CCCheckBuffsSpell`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @CCCheckBuffsSpell| `` `Jumping Mastery Self` ``| The spell used to check remaining time of buffs. This cannot be a spell that is in your suit since it will return a large value. |

#### Setting `@CCCheckBuffsSpell` to Focus Self
```
/ub mexec @CCCheckBuffsSpell=`Focus Self`
```