# Audio Discrimination Battery

English · [日本語の使い方](https://github.com/Ryuya-dot-com/Audio_Discrimination#readme)

## Overview

Listen to three sounds and decide whether the first or the third differs from the other two. Each task adjusts the difference based on your answers to estimate how small a difference you can detect.

## Run online

**[Start all four tasks in the full battery](https://ryuya-dot-com.github.io/Audio_Discrimination_English/)**<br>
Complete the tasks in one session, then select **Download results** to save one CSV file for all four tasks.

**Run a single task**<br>
The CSV download starts automatically when the task ends.

| Single task | Instructions and settings |
| --- | --- |
| [Start Task 1](https://ryuya-dot-com.github.io/Audio_Discrimination_English/pitch_discrimination/) | [Task 1 guide](https://github.com/Ryuya-dot-com/Audio_Discrimination_English/blob/main/pitch_discrimination/README.md) |
| [Start Task 2](https://ryuya-dot-com.github.io/Audio_Discrimination_English/formant_discrimination/) | [Task 2 guide](https://github.com/Ryuya-dot-com/Audio_Discrimination_English/blob/main/formant_discrimination/README.md) |
| [Start Task 3](https://ryuya-dot-com.github.io/Audio_Discrimination_English/duration_discrimination/) | [Task 3 guide](https://github.com/Ryuya-dot-com/Audio_Discrimination_English/blob/main/duration_discrimination/README.md) |
| [Start Task 4](https://ryuya-dot-com.github.io/Audio_Discrimination_English/risetime_discrimination/) | [Task 4 guide](https://github.com/Ryuya-dot-com/Audio_Discrimination_English/blob/main/risetime_discrimination/README.md) |

To keep the task names hidden from participants, share **only the full battery link**. The individual task URLs, browser tab titles, task guides and researcher notes below reveal the task names.

## How to use

1. **Enter your participant ID.** For the full battery, select **Set order and continue**, check the order and select **Start first task**. For a single task, select **Go to instructions**.
2. Select **Start practice**. Listen to all three sounds. When the buttons become available, select **1** if the first sound differed or **3** if the last sound differed. Each task has five practice trials with feedback after each answer.
3. Press **Space** or select **Start main task** (**Start main run** in a single task). Respond in the same way as in practice. The main trials show no feedback or trial count.
4. **Save the results.** In the full battery, select **Next task** after each of the first three tasks. After the fourth, select **View results** → **Download results**. If a single task does not download the CSV automatically, select **Download results**.

**Check that the CSV has been saved before closing or reloading the page.** Unsaved results will be lost. Entering the same ID again does not resume a session.

## Reading the results and CSV

Each task displays an estimated threshold when it ends. The full battery also shows all four estimates together at the end. The CSV contains **one row per main trial** and excludes practice trials.

- **Full battery (18 columns)** — For participant `S01`, the filename is `S01_audio_discrimination.csv`. Read `threshold_estimate` for each `task_id`. Every row for a task carries its final estimate.
- **Single task (13 columns)** — The filename follows the pattern `<participant_id>_<task_id>_discrimination.csv`. Read `mean_reversal_so_far` in the last row for the final estimate.

A reversal occurs when the direction of the step adjustment changes. The threshold is the mean stimulus step at these reversals, excluding the first. It is blank if there were fewer than two reversals.

<details>
<summary>View all CSV fields</summary>

| 13 fields shared by both versions | Meaning |
| --- | --- |
| `subject_id` | Participant ID entered at the start |
| `trial` | Main trial number, starting at 1 within each task |
| `stimulus_step` | Step of the different sound presented on this trial |
| `odd_position`, `correct_answer` | Position of the different sound and the correct button, both 1 or 3 |
| `response`, `correct` | Button selected and whether it was correct (1 for correct, 0 for incorrect) |
| `rt_ms` | Milliseconds from when the buttons become available until the participant responds |
| `step_before`, `step_after` | Step before and after the adjustment for this response |
| `step_size_used` | Step size set for this trial. The actual change can be zero. |
| `num_reversals_after` | Cumulative reversal count after this response |
| `mean_reversal_so_far` | Running mean of reversal steps, excluding the first reversal |

| 5 additional fields in the full battery | Meaning |
| --- | --- |
| `task_id`, `task_label` | Task identifier and full task name |
| `task_order` | Position of the task in this participant’s session (1–4) |
| `stimulus_requested_step` | Step requested by the program |
| `threshold_estimate` | Final threshold for the task, rounded to two decimal places |

</details>

## Task design and measurement

<details>
<summary>View task names and settings for researchers</summary>

| Participant label | Task ID | Task name |
| --- | --- | --- |
| Listening Task 1 | `pitch` | Pitch discrimination |
| Listening Task 2 | `formant` | Formant discrimination |
| Listening Task 3 | `duration` | Duration discrimination |
| Listening Task 4 | `risetime` | Rise time discrimination |

For example, participant `S01` receives `S01_formant_discrimination.csv` after completing Listening Task 2 on its own.

- **Task order** — The same participant ID gives the same order in the full battery. Different IDs can produce the same order. The number in the participant label identifies the task. For example, if Listening Task 2 comes first, `task_id` is `formant` and `task_order` is `1`.
- **Practice** — The standard sound uses step 1 and the different sound uses step 100.
- **Main trials** — The different sound starts at step 51. Responses adjust the step within the range 2–101. The step size decreases from 10 to 5, then 2 and finally 1 as reversals accumulate. Each task ends after 75 trials or 7 reversals, whichever comes first.
- **Timing** — The program waits 500 ms between sounds, 500 ms after the third sound before enabling responses and 1,000 ms after each response.

</details>

## Run locally

1. On GitHub, select **Code** → **Download ZIP** and extract the entire repository.
2. For the full battery, open the top-level `index.html` in a browser. For a single task, open `index.html` inside that task’s folder.
3. Keep the file names and folder structure intact so the audio can load. Each task folder contains its own script and 101 audio files.

```text
Audio_Discrimination_English-main/
├── index.html
├── script.js
├── pitch_discrimination/
│   ├── index.html
│   ├── pitch_discrimination.js
│   └── Stimuli/  (1.flac … 101.flac)
├── formant_discrimination/
├── duration_discrimination/
└── risetime_discrimination/
```

## Practical notes

- Use a study ID in place of a name. The ID appears in both the CSV filename and the data.
- Check audio playback and CSV downloads on the device and browser you plan to use.
- If you hear no sound, check that the tab is unmuted and the intended output device is selected. Check your connection if running online, or the task’s `Stimuli` folder if running locally.
