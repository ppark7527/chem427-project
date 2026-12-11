# 008: A Skill for One Calibration Slope

- **Status:** done
- **Created:** 2026-12-09
- **Updated:** 2026-12-10
- **Due:** 2026-12-09 11:59pm

## Goal
The skill `/calibrate-slope` gives the notebook cell for any one of the 15 calibrations, and reproduces the first analysis (benzaldehyde on the 2.50 min gradient, 294.6 ± 2.5 mAU s/mM).

## Steps
1. Read `.claude/skills/calibrate-slope/SKILL.md` and change anything that does not match your method.
2. In a new Claude Code conversation, run `/calibrate-slope ba 250`. Paste and run the cell it gives, and compare the slope with 294.6 ± 2.5.
3. Run `/calibrate-slope nme2 050`, and compare it with the table of 15 slopes (596.8 ± 14.2).
4. Keep that cell and its output in the notebook, under "Output of the `calibrate-slope` skill".

## Done when
The known answer is reproduced, and the second output is in the notebook.

## Checks to do myself (for the judgment log)
- [x] Does `/calibrate-slope ba 250` give 294.6 ± 2.5 mAU s/mM from 7 standards? Write down what it gave, and any line of `SKILL.md` you had to change.

## Progress log
- 2026-12-09: the assistant drafted `SKILL.md`. It has not been run yet.
- 2026-12-10:

known output: matched, /calibrate-slope ba 250 printed 294.6 ± 2.5 mAU s/mM with 7 standards

second output: /calibrate-slope nme2 050 printed 596.8 ± 14.2 mAU s/mM with 8 standards


## Outcome
Outputs matched, and no changes to skill were made.
