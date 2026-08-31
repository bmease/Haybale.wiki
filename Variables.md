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

| Variable | Description |
|---|---|
| HBDebug | |
| HBConfirm | |
| HBHeadless | If set to true will prevent the main panel from opening |
| HBChatCommand | |
| HBFellowname | |
| HBCharacterList | |

## General

| Variable | Description |
|---|---|
| HBDebug | |
| HBConfirm | |
| HBFellowname | |
| HBCharacterList | |
| HBChatCommand | |
| HBHeadless | If set to true will prevent the main panel from opening |

## Stuck Detection

| Variable | Description |
|---|---|
| HBStuckAnnounceDelay | Amount of seconds between checking stuck |
| HBStuckThreshold | Maximum amount a character can move to determine stuck |
| HBStuckDistanceThreshold | Distance away a character must be to announce stuck |
| HBAttemptHandleStuck | Whether to attempt to handle getting unstuck |

## Fellowship & Leadership

| Variable | Description |
|---|---|
| HBLeader | Leader to announce things to. Defaults to first character in @HBCharacterList and will update when follow commands are issued |
| HBLeaderTracked | Leader tracked characters |
| HBLeaderId | Leaders Id |
| HBLeaderRange | Leader Range settings |
| HBLeaderCheckDistance | Distance the leader needs to be within to leave LeaderCheck |
| HBMaxFellowshipSize | Maximum fellowship size |
| HBFellowNearbyRecruitDistance | Distance to recruit nearby players with `#fellow nearby` |
| HBStay | Are the followers staying |

## Navigation / Travel

| Variable | Description |
|---|---|
| HBPortalThreshold | Distance to use the nearest Portal |
| HBNPCThreshold | Distance to use the nearest NPC |
| HBTrashDistance | Distance to use nearest trash npc |
| HBOnMeThreshold | Distance away from `#jump on me` issuer to get when considering on them |
| HBUseRynthidWeaponsPortal | Use Rynthid Weapons Portal |
| HBHavenRecallSpell | Recall spell to get to Haven Lifestone Recall=1636, Lifestone Sending=1635 |
| HBAutoUpdateGoArrow | Automatically update GoArrow with coordinates in chat |

## Announcements

| Variable | Description |
|---|---|
| HBAnnounceVRBlue | Announce VR Blue |
| HBAnnounceLootingTimeout | Amount of time to surpress announcing available looting in seconds |
| HBAnnounceGivingTimeout | Amount of time to surpress announcing available giving in seconds |
| HBAnnounceBuffsTimeout | Amount of time to surpress announcing when buffs are low |
| HBDeathMessage | Whether to send a message when you die |
| HBDeathPermit | Whether to permit everyone in your $CharacterList when you die |

## Buffs & Warnings

| Variable | Description |
|---|---|
| HBCheckBuffsSpell | Spell to use to check time remaining on buffs. This cannot be a spell that is in your suit. Only self casted spells will give the correct time remaining. |
| HBWarnBuffsDuration | Amount of time left in buffs duration to warn about low buffs. Defaults to 30 minutes. |
| HBWarnLuminance | Amount of luminance to warn when turning in |

## Timers

| Variable | Description |
|---|---|
| HBAutoTimers | Use Auto Timers |
| HBAutoTimersMetas | AutoTimers setup for running metas at specific times. Hours, Minutes, Seconds, [AM\|PM], list of metas to call without file extension |
| HBTimerWeapons | Automatically start a timer for Rynthid Weapons wave one |
| HBTimerWeaponsMsg | Message to send at the end of automatic Rynthid Weapons timer |
| HBTimerVR | Automatically start a timer for VR Speed Runs |
| HBTimerVRMsg | Message to send at the end of automatic VR Speed Runs timer |
| HBTimerHMD | Automatically start a timer for HMD |
| HBTimerHMDMsg | Message to send at the end of automatic HMD timer |

## Looting & Lockpicking

| Variable | Description |
|---|---|
| HBJumpLoot | If the character should jump when looting |
| HBLockpickDisable | If true do not attempt picking locks |
| HBLockpickSkill | Buffed skill a character needs to lockpick things |
| HBLockpickLimit | Number of tries before stopping lockpicking |
| HBLockpicks | List of lockpicks in order of preference |

## Auto-Give / Turnins

| Variable | Description |
|---|---|
| HBEquipOnTurnin | Equip Item for handin |
| HBAnnounceThreshold | Distance to an NPC to announce auto giving |

## UI Views / Vitals

| Variable | Description |
|---|---|
| HBVitals | Are vitals on or off |
| HBVTOptionAttackDistanceIgnore | Whether to set the VTank option Attack Distance |
| HBViewsActions | Whether the Actions view is open or closed |
| HBViewsJump | Whether the Jump view is open or closed |
| HBViewsStatus | Whether the Status view is open or closed |
| HBViewsLeader | Whether the Leader view is open or closed |

## Storage

Key/value list pairs (UB does not support dictionaries in pvars, so these use two lists instead).

| Variable | Description |
|---|---|
| HBMetaKeys | Metas (UB does not support dictionaries in pvars so using two lists instead) |
| HBMetaValues | Metas (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileKeys | Profiles (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileValues | Profiles (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileLandcellKeys | Profiles landcells (UB does not support dictionaries in pvars so using two lists instead) |
| HBProfileLandcellValues | Profiles landcells (UB does not support dictionaries in pvars so using two lists instead) |