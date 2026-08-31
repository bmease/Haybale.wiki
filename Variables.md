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

---

# Haybale Variables

Persistent variables (`setpvar`) from the `Default` state of `Haybale.af` (lines 104–279).

## Categories

| Category | Variables |
|---|---|
| [Core / General](#core--general) | HBDebug, HBConfirm, HBHeadless, HBChatCommand, HBFellowname, HBCharacterList |
| [Stuck Detection](#stuck-detection) | HBStuckAnnounceDelay, HBStuckThreshold, HBStuckDistanceThreshold, HBAttemptHandleStuck |
| [Fellowship & Leadership](#fellowship--leadership) | HBLeader, HBLeaderTracked, HBLeaderId, HBLeaderRange, HBLeaderCheckDistance, HBMaxFellowshipSize, HBFellowNearbyRecruitDistance, HBStay |
| [Navigation / Travel](#navigation--travel) | HBPortalThreshold, HBNPCThreshold, HBTrashDistance, HBOnMeThreshold, HBUseRynthidWeaponsPortal, HBHavenRecallSpell, HBAutoUpdateGoArrow |
| [Announcements](#announcements) | HBAnnounceVRBlue, HBAnnounceLootingTimeout, HBAnnounceGivingTimeout, HBAnnounceBuffsTimeout, HBDeathMessage, HBDeathPermit |
| [Buffs & Warnings](#buffs--warnings) | HBCheckBuffsSpell, HBWarnBuffsDuration, HBWarnLuminance |
| [Timers](#timers) | HBAutoTimers, HBAutoTimersMetas, HBTimerWeapons, HBTimerWeaponsMsg, HBTimerVR, HBTimerVRMsg, HBTimerHMD, HBTimerHMDMsg |
| [Looting & Lockpicking](#looting--lockpicking) | HBJumpLoot, HBLockpickDisable, HBLockpickSkill, HBLockpickLimit, HBLockpicks |
| [Auto-Give / Turnins](#auto-give--turnins) | HBEquipOnTurnin, HBAnnounceThreshold |
| [UI Views / Vitals](#ui-views--vitals) | HBVitals, HBVTOptionAttackDistanceIgnore, HBViewsActions, HBViewsJump, HBViewsStatus, HBViewsLeader |
| [Storage](#storage) | HBMetaKeys, HBMetaValues, HBProfileKeys, HBProfileValues, HBProfileLandcellKeys, HBProfileLandcellValues |

## Core / General

| Variable | Default | Description |
|---|---|---|
| HBDebug | `$LEVEL_DEBUG` | |
| HBConfirm | `true` | |
| HBHeadless | `false` | If set to true will prevent the main panel from opening |
| HBChatCommand | `Say` | |
| HBFellowname | `Not Set` | |
| HBCharacterList | `[]` | |

## General

| Variable | Default | Description |
|---|---|---|
| HBDebug | `$LEVEL_DEBUG` | |
| HBConfirm | `true` | |
| HBFellowname | `Not Set` | |
| HBCharacterList | `[]` | |
| HBChatCommand | `Say` | |
| HBHeadless | `false` | If set to true will prevent the main panel from opening |

## Stuck Detection

| Variable | Default | Description |
|---|---|---|
| HBStuckAnnounceDelay | `5` | Amount of seconds between checking stuck |
| HBStuckThreshold | `1` | Maximum amount a character can move to determine stuck |
| HBStuckDistanceThreshold | `20` | Distance away a character must be to announce stuck |
| HBAttemptHandleStuck | `true` | Whether to attempt to handle getting unstuck |

## Fellowship & Leadership

| Variable | Default | Description |
|---|---|---|
| HBLeader | first in `@HBCharacterList` | Leader to announce things to. Defaults to first character in @HBCharacterList and will update when follow commands are issued |
| HBLeaderTracked | `[]` | Leader tracked characters |
| HBLeaderId | `false` | Leaders Id |
| HBLeaderRange | `30` | Leader Range settings |
| HBLeaderCheckDistance | `60` | Distance the leader needs to be within to leave LeaderCheck |
| HBMaxFellowshipSize | `9` | Maximum fellowship size |
| HBFellowNearbyRecruitDistance | `30` | Distance to recruit nearby players with `#fellow nearby` |
| HBStay | `true` | Are the followers staying |

## Navigation / Travel

| Variable | Default | Description |
|---|---|---|
| HBPortalThreshold | `30` | Distance to use the nearest Portal |
| HBNPCThreshold | `30` | Distance to use the nearest NPC |
| HBTrashDistance | `15` | Distance to use nearest trash npc |
| HBOnMeThreshold | `0.1` | Distance away from `#jump on me` issuer to get when considering on them |
| HBUseRynthidWeaponsPortal | `true` | Use Rynthid Weapons Portal |
| HBHavenRecallSpell | `1636` | Recall spell to get to Haven Lifestone Recall=1636, Lifestone Sending=1635 |
| HBAutoUpdateGoArrow | `false` | Automatically update GoArrow with coordinates in chat |

## Announcements

| Variable | Default | Description |
|---|---|---|
| HBAnnounceVRBlue | `true` | Announce VR Blue |
| HBAnnounceLootingTimeout | `60` | Amount of time to surpress announcing available looting in seconds |
| HBAnnounceGivingTimeout | `60` | Amount of time to surpress announcing available giving in seconds |
| HBAnnounceBuffsTimeout | `300` | Amount of time to surpress announcing when buffs are low |
| HBDeathMessage | `true` | Whether to send a message when you die |
| HBDeathPermit | `true` | Whether to permit everyone in your $CharacterList when you die |

## Buffs & Warnings

| Variable | Default | Description |
|---|---|---|
| HBCheckBuffsSpell | `Jumping Mastery Self` | Spell to use to check time remaining on buffs. This cannot be a spell that is in your suit. Only self casted spells will give the correct time remaining. |
| HBWarnBuffsDuration | `1800` | Amount of time left in buffs duration to warn about low buffs. Defaults to 30 minutes. |
| HBWarnLuminance | `1300000` | Amount of luminance to warn when turning in |

## Timers

| Variable | Default | Description |
|---|---|---|
| HBAutoTimers | `true` | Use Auto Timers |
| HBAutoTimersMetas | `[]` | AutoTimers setup for running metas at specific times. Hours, Minutes, Seconds, [AM\|PM], list of metas to call without file extension |
| HBTimerWeapons | `true` | Automatically start a timer for Rynthid Weapons wave one |
| HBTimerWeaponsMsg | `false` | Message to send at the end of automatic Rynthid Weapons timer |
| HBTimerVR | `true` | Automatically start a timer for VR Speed Runs |
| HBTimerVRMsg | `false` | Message to send at the end of automatic VR Speed Runs timer |
| HBTimerHMD | `true` | Automatically start a timer for HMD |
| HBTimerHMDMsg | `false` | Message to send at the end of automatic HMD timer |

## Looting & Lockpicking

| Variable | Default | Description |
|---|---|---|
| HBJumpLoot | `false` | If the character should jump when looting |
| HBLockpickDisable | `false` | If true do not attempt picking locks |
| HBLockpickSkill | `450` | Buffed skill a character needs to lockpick things |
| HBLockpickLimit | `50` | Number of tries before stopping lockpicking |
| HBLockpicks | `["Limitless Lockpick", "Everlasting Lockpick", "Carved Gemstone Lockpick", "Peerless Lockpick", "Superb Lockpick", "Excellent Lockpick", "Good Lockpick", "Reliable Lockpick", "Plain Lockpick", "Crude Lockpick", "Flimsy Lockpick"]` | List of lockpicks in order of preference |

## Auto-Give / Turnins

| Variable | Default | Description |
|---|---|---|
| HBEquipOnTurnin | `false` | Equip Item for handin |
| HBAnnounceThreshold | `5` | Distance to an NPC to announce auto giving |

## UI Views / Vitals

| Variable | Default | Description |
|---|---|---|
| HBVitals | `true` | Are vitals on or off |
| HBVTOptionAttackDistanceIgnore | `false` | Whether to set the VTank option Attack Distance |
| HBViewsActions | `false` | Whether the Actions view is open or closed |
| HBViewsJump | `false` | Whether the Jump view is open or closed |
| HBViewsStatus | `false` | Whether the Status view is open or closed |
| HBViewsLeader | `false` | Whether the Leader view is open or closed |

## Storage

Key/value list pairs (UB does not support dictionaries in pvars, so these use two lists instead).

| Variable | Default | Description |
|---|---|---|
| HBMetaKeys | `[]` | Metas (UB does not support dictionaries in pvars so using two lists instead) |
| HBMetaValues | `[]` | Metas (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileKeys | `[]` | Profiles (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileValues | `[]` | Profiles (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileLandcellKeys | `[]` | Profiles landcells (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileLandcellValues | `[]` | Profiles landcells (UB does not support dictionaries in pvars so using two lists instead) |
