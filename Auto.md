# Action Usage and Control
### What kind of AoE moves to use
> - Full: Use all available AoE actions.
> - Cleave: Use only single-target AoE actions.
> - Off: Do not use any AoE actions.

### Gemdraughts/Tinctures/Pots Usage
> Sets whether to use damage-boosting potions and in which duty. You also need to enable the specific
> potion in the `Actions` tab, under `Items`.

### Cleanse all dispellable debuffs
> Enabling this setting will force the usage of Esuna on all target that are affected by a
> cleansable debuff.

### Disable hostile actions if something is casting an action on the Gaze/Stop list
> This setting is linked with the [Gaze/Stop list.](List#gazestop)

### Melee Range action using offset
> Additional buffer in yalms where ranged attacks will be used for melee classes. For example,
> if you are playing as Samurai and this setting is set to `1`, Enpi will only be used starting
> at 4 yalms.
> 
> This is because the default "overflow" for the melee range is 3 yalms, which means you can cast
> melee attacks 3 yalms outside the enemy's hitbox. This setting (the offset) takes max melee range and
> adds the value you set.
> 
> This setting exists to leave you time to approach and enter in melee range of the enemy without wasting
> a GCD.

### The HP% for tank to use invulnerability
> The threshold to automatically use your tank invulnerability action when falling below the HP percentage set.

# Healing Usage and Control
### Use healing abilities when playing a non-healer role
> Allow usage of healing abilities when not playing as a healer (such as Vercure, Bloodbath, etc.)

### Use beneficial ground-targeted actions when moving
> Enable to allow the usage of ground AoE actions while moving, such as Earthly Star (AST), Sacred Soil (SCH), etc.

### Only heal self when not a Healer
> When enabled and not a healer, skills that can target someone and heal will only target you.

### How early before next GCD should RSR use swiftcast for raise
> If your cast a GCD and your cooldown is of 2.5 seconds, if a teammate dies when your cooldown starts, the Swiftcast action will wait
> the specified amount of time before your cooldown ends to cast Swiftcast. This is to prevent using your Swiftcast too early and waste it
> if your co-healer manages to raise your target within your global cooldown period.

### Random delay range for resurrecting players
> In order to not make is so obvious that you use RSR, casting a raise action will be delayed by a random amount of seconds
> between the two values.

## Auto-use oGCD abilities
> Whether to use oGCD abilities or not at all.

### Auto True North
> Whether to cast True North when playing as a melee DPS when you do not have the right
> positional on the enemy.

## Automatic Healing Thresholds
> When enabled, you can customize the healing thresholds for when healing will be cast occur on target(s).

### HP threshold for AoE healing oGCDs (Heal-over-time)
> Relates to **oGCD** AoE healing abilities **when they have a heal-over-time already applied to them, by you or a teammate**.
> 
> This is calculated with the [standard AoE healing deviation](Extra#hp-standard-deviation-for-using-aoe-heal).
> 
> Use the button this setting to calculate your preferred values.

### HP threshold for AoE healing GCDs (Heal-over-time)
> Relates to **GCD** AoE healing abilities **when they have a heal-over-time already applied to them, by you or a teammate**.
> 
> This is calculated with the [standard AoE healing deviation](Extra#hp-standard-deviation-for-using-aoe-heal).
> 
> Use the button this setting to calculate your preferred values.

### HP threshold for AoE healing GCDs (No heal-over-time)
> Relates to **oGCD** AoE healing abilities.
> 
> This is calculated with the [standard AoE healing deviation](Extra#hp-standard-deviation-for-using-aoe-heal).
> 
> Use the button this setting to calculate your preferred values.

### HP threshold for AoE healing GCDs (No heal-over-time)
> Relates to **GCD** AoE healing abilities.
> 
> This is calculated with the [standard AoE healing deviation](Extra#hp-standard-deviation-for-using-aoe-heal).
> 
> Use the button this setting to calculate your preferred values.

### HP threshold for single-target healing oGCDs (Heal-over-time)
> Relates to **oGCD** single-target healing abilities **when they have a heal-over-time already applied to them, by you or a teammate**.

### HP threshold for single-target healing GCDs (Heal-over-time)
> Relates to **GCD** single-target healing abilities **when they have a heal-over-time already applied to them, by you or a teammate**.

### HP threshold for single-target healing oGCDs (No Heal-over-time)
> Relates to **oGCD** AoE healing abilities.

### HP threshold for single-target healing GCDs (No Heal-over-time)
> Relates to **GCD** single-target healing abilities.

