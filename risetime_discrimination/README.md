# Listening Task 4 (Rise time discrimination)

English · [日本語の使い方](https://github.com/Ryuya-dot-com/Audio_Discrimination/blob/main/risetime_discrimination/README.md) · [Full battery guide](https://github.com/Ryuya-dot-com/Audio_Discrimination_English#readme)

## Overview

This task measures how well you can hear differences in rise time, or how quickly a sound builds up at the start. Listen to three sounds in sequence and decide whether the first or the third differs from the other two.

## Run online

**[Open Listening Task 4 on its own](https://ryuya-dot-com.github.io/Audio_Discrimination_English/risetime_discrimination/)**

The task runs in your browser. A CSV download starts automatically at the end.

The URL and browser tab title identify the sound feature being tested. To run all four tasks without disclosing their names, share the [full battery link](https://ryuya-dot-com.github.io/Audio_Discrimination_English/) with participants.

## How to use

1. Enter your **Participant ID** and select **Go to instructions**.
2. Select **Start practice**. Listen to all three sounds. When the buttons become available, select **1** if the first sound differed or **3** if the last sound differed. You get feedback after each of five practice trials.
3. After practice, select **Start main run** or press **Space**. Respond in the same way as in practice. The main trials show no feedback or trial count.
4. At the end, check the estimated threshold on screen and look for the CSV in your browser’s downloads. If the download does not start, select **Download results**.

**Check that the CSV has been saved before closing or reloading the page.** Unsaved results will be lost. Entering the same ID again does not resume the session.

## Reading the results and CSV

For participant ID `S01`, the filename is `S01_risetime_discrimination.csv`. The CSV contains **one row per main trial** and excludes practice trials.

**The value in the last row of `mean_reversal_so_far` is the estimated threshold.** The results screen shows the threshold in stimulus steps, rounded to two decimal places. If there were fewer than two reversals, the estimate is unavailable and the field is blank.

<details>
<summary>View all 13 CSV fields</summary>

| Field | Meaning |
| --- | --- |
| `subject_id` | Participant ID entered at the start |
| `trial` | Main trial number, starting at 1 |
| `stimulus_step` | Step of the different sound presented on this trial |
| `odd_position` | Position of the different sound (1 or 3) |
| `correct_answer` | Correct button number (1 or 3) |
| `response` | Button selected by the participant (1 or 3) |
| `correct` | 1 for a correct response, 0 for an incorrect response |
| `rt_ms` | Milliseconds from when the buttons become available until the participant responds |
| `num_reversals_after` | Cumulative reversal count after this response |
| `step_before` | Step before the adjustment for this response |
| `step_after` | Step after the adjustment |
| `step_size_used` | Step size set for this trial. The actual change can be zero. |
| `mean_reversal_so_far` | Running mean of reversal steps, excluding the first reversal |

</details>

## Task design and measurement

<details>
<summary>View stimulus settings, stopping rules and threshold calculation for researchers</summary>

- **Practice** — The standard sound uses step 1 and the different sound uses step 100. The different sound occurs in position 1 or 3.
- **Main trials** — The different sound starts at step 51. Responses adjust the step within the range 2–101. The step size decreases from 10 to 5, then 2 and finally 1 as reversals accumulate.
- **Stopping rule** — The task ends after 75 trials or 7 reversals, whichever comes first.
- **Threshold** — A reversal occurs when the direction of the step adjustment changes. Starting with the second reversal, the program averages the step numbers of the sounds presented on reversal trials, before the adjustment for each response.
- **Timing** — The program waits 500 ms between sounds, 500 ms after the third sound before enabling responses and 1,000 ms after each response.

</details>

## Run locally

1. In the [English repository](https://github.com/Ryuya-dot-com/Audio_Discrimination_English), select **Code** → **Download ZIP** and extract the archive.
2. Open the `risetime_discrimination` folder and launch its `index.html` in a browser. The top-level `index.html` launches the full four-task battery.

To move this task to another computer, copy the entire folder with its contents.

```text
risetime_discrimination/
├── index.html
├── risetime_discrimination.js
└── Stimuli/  (1.flac … 101.flac)
```

## Practical notes

- Use an assigned study ID. It appears in both the filename and the CSV data.
- Test playback and CSV downloads on the device and browser you plan to use.
- If you hear no sound, check whether the tab is muted and which output device is selected. For the online version, check your connection. For local use, check the location of the `Stimuli` folder and its 101 audio files.
