# Resuming a robot arm without applying a rotation twice

[Code change · PR #233](https://github.com/MacGyvBot/macgyvbot/pull/233) · [Project](https://github.com/MacGyvBot/macgyvbot)

## What went wrong

The previous pick step calculated a wrist target and executed the rotation together. A pause could leave the wrist partway through the movement. Resuming the same step could add the original offset to the new wrist position.

## What I changed

I separated target calculation from motion execution. The calculation step saves an absolute wrist target in the task context. A resumed rotation uses that target again.

## A numerical example

These numbers illustrate the control flow. They are not measurements from a robot.

| State | Recompute relative offset | Restore absolute target |
|---|---|---|
| Initial angle 10°, requested change +30° | 40° | 40° |
| Interrupted at 25° | 25° + 30° = 55° | 40° |
| Interrupted again at 35° | 35° + 30° = 65° | 40° |

The target should remain constant across retries of the same rotation. A new grasp requires a new target.

## Proposed regression checks

- Confirm the same target with no interruption, one interruption and multiple interruptions.
- Verify that starting a new grasp discards the previous target.
- Check the handling of missing task context before attempting a resume.

## Related work

[Drop recovery and queue resumption](https://github.com/MacGyvBot/macgyvbot/pull/222) · [Return failure regression test](https://github.com/MacGyvBot/macgyvbot/pull/253)
