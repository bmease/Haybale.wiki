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

## Lockpick

### `@HBLockpickDisable`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @HBLockpickDisable| `false`| If true do not attempt picking locks. |

### `@HBLockpickSkill`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @HBLockpickSkill| `false`| Buffed skill a character needs to lockpick things. |

### `@HBLockpickLimit`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @HBLockpickLimit| `50`| Number of tries before stopping lockpicking. |

### `@HBLockpicks`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @HBLockpicks| ```listcreate[`Limitless Lockpick`, `Everlasting Lockpick`, `Carved Gemstone Lockpick`, ...]```| List of lockpicks in order of preference. |

## Misc.

### `@HBCheckBuffsSpell`
| Variable | Default | Description |
| -------- | ------- | ----------- |
| @HBCheckBuffsSpell| `` `Jumping Mastery Self` ``| The spell used to check remaining time of buffs. This cannot be a spell that is in your suit since it will return a large value. |

#### Setting `@HBCheckBuffsSpell` to Focus Self
```
/ub mexec @HBCheckBuffsSpell=`Focus Self`
```