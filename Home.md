Welcome to the hgt wiki! This page contains a reference for the variable names.

| Variable Name | Meaning | Notes |
| -------- | -------- | -------- |
| Cumulative*  | Amount of x received in block at this timepoint in the block (e.g., feedback, rating question trials)  | |
| Yes*  | variables beginning with `Yes` indicates this question was given at this timepoint  |  |
| Confidence  | Confidence rating at this trial (normalized to scale from 0-1) |  |
| IsFeedback  | Binary variable indicating whether trial was a feedback trial |  |
| MeanTrialAcc  | Mean accuracy (from 0-1) during grip period | multiply by 2s to get derived time in target |
| Borg  | Perceived exertion rating at this trial (normalized to scale from 0-1)  |  |
| Tired  | Fatigue rating at this trial (normalized to scale from 0-1)  |  |
| Grip Max  | MVC | raw value from dynamometer reading |
| MercLvl  | Average grip force during trial translated to pixel y-coordinate on thermometer  | This was recorded directly during the experiment |
| OvershootPct | Fraction of time spent overshooting target range during trial | |
| UndershootPct | Fraction of time spent undershooting target range during trial | |
| *WhenMissPct | Fraction of time spent * during trial when not in target range | |
| SubIDNum | Subject ID as integer form | |
| zTrialNum_Block | Trial number based on the feedback condition (i.e., 1-99) (z-scored) | |
| zTrialNum_Session | Trial number based on the session (z-scored) | |
| bottomHeight | Y-coordinate corresponding to the minimum of target range | |
| reverseBottomHeight | Top of thermometer minus bottom height | reverse-score bottom height as greater y-coordinate typically mean lower on the screen (by reverse-scoring, higher value now means greater grip force demand required) |
| zDifficulty | Z-score of reverseBottomHeight | |
| topHeight | Y-coordinate corresponding to max difficulty in target range | derived by subtracting 96 from bottomHeight|
| true_center | Y-coordinate of the center of the target range | derived by taking the middle from topHeight and bottomHeight|
| binAccuracy | Accuracy binarized based on whether trialw as success or not (0.75+) | |
| AbsEffort | Average grip force during trial normalized from 0-1 | 1 = max grip |
| FeedbackCondition | Feedback condition (binarized) | 0 = positive feedback condition|
| ConditionOrder | Whether positive or negative feedback condition was first for this subject | 0 = positive feedback condition first|
|z*| Z-score of variable *| |
|`YCoordMercLvlAfterOffset`, `tMercLvlAfterOffset`| Y-coordinate corresponding to average grip force post offset, while `tMercLvlAfterOffset` reverse codes this | derived post-experiment; should default to `MercLvl` for effort during trial |
|FBRatio| Ratio of negative to positive feedback trial count | |
|NegMinusPosFBCount| Difference of of negative vs positive feedback trial count| |
|FBCoverageProp| Pct of feedback trials given over complete number of feedback trials | 1 = complete feedback, <1 = % of completeness|
|FBDiffProp| Pct of difference in negative vs positive feedback trial count, out of complete number of feedback trials| |

Note that the current dataset released reflects the most up-to-date accurate and cleaned version of the dataset used for analyses, with redundant or incorrectly coded variables dropped (their corresponding, correctly coded variable is present here, though may have a differing name). 