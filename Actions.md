### Should this action check status effects
> This means that this actions provides a status to the target. If that target
> already has the status provided by the selected, RSR will not cast it.
> Some statuses can be stacked together, like damage over time actions,
> and RSR will take that into account and only check if you are its source.

### Number of GCDs before the DoT is reapplied
> The minimum amount of GCDs that you can cast before the damage-over-time
> action is re-applied to the target. If your cast time is of 2.5 seconds,
> setting this to "2" would re-apply the damage-over-time action within 5
> seconds before it falls off.

### Number of targets needed to use this action
> Set the minimum number of targets that the specified action should hit
> for it to be considered in the rotation.

### Time-to-kill threshold required for this action to be used
> Minimum time-to-kill on the target for this action to be considered enabled in the rotation and used.

### HP ratio for automatic healing
> The maximum HP percentage the target must be before at for this action
> to be considered in the rotation. If it is set to "80%", then it will
> not heal the target if they are at 81% HP. It will heal them at 80% and below.
> This setting works in conjunction with
> [
> Automatic Healing Thresholds ](Auto#automatic-healing-thresholds).

### Enabled (Action Name)
> Enable or disable the usage of a skill. Turning this option off prevents RSR from using it completely.

