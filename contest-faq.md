---
layout: default
title: Contest FAQ
nav_order: 5
---

# Contest FAQ

**Updated: 6 December 2026.**

This FAQ answers common questions about the contest environment for the Individual Contest and the Team Contest. If it conflicts with a task statement, the [Contest Rules](contest-rules.md), or the [Technical Appendix](technical-appendix.md), those documents prevail.

Each task has its own folder in your VS Code workspace, such as `~/workspace/task_name`. The task folder contains the task statement notebook (`task_name.ipynb`), the starter `solution.py`, and a `data/` folder with the public data.

## 1. Verdicts

### 1.1. What do the verdicts mean?

| Verdict | Meaning |
| --- | --- |
| OK | The solution ran and was scored. |
| Runtime Error (RE) | The code had a syntax error, raised an exception, or exited unexpectedly. |
| Time Limit Exceeded (TLE) | The evaluation run exceeded its wall-clock limit of 15 minutes, unless the task statement states otherwise. The limit includes training, model loading, preprocessing, and inference. |
| Memory Limit Exceeded (MLE) | The code ran out of memory, either CPU RAM or GPU memory. |
| Presentation Error (PE) | `solution.py` or the entry point required in the task statement is missing, the code imports a package that is not available, or the output did not have the type, shape, or format required by the Solution section of the task statement. |
| Wrong Answer (WA) | Used only where a task statement says so. |
| Crash | A failure on the contest side, often shown with 0 ms running time. |

A submission that receives RE, TLE, MLE, PE, or WA, or produces a non-finite metric, gets the worst score.

### 1.2. How is a submission run?

Every submission runs on a small pre-validation set first. If it fails there, nothing else is graded, it gets the worst score, and it still counts as one of your submissions.

| Run | Data | Shown to you |
| --- | --- | --- |
| Pre-validation | A small pre-validation set | Verdict, score, error messages, stack traces, and exact time and memory |
| Validation | Validation data (`public` score) | Verdict, raw validation metric, and approximate time and memory |
| Test | Hidden test data (`private` score) | Nothing during the contest. It runs after the contest on your final submissions. |

The pre-validation score does not count toward your ranking. Validation time and memory are rounded up to the next 10 seconds and 256 MB, so they are approximate. The time and memory shown for the whole submission are the larger of the two runs.

### 1.3. What should I do if my submission receives Crash?

Platform-side failures are corrected and rerun without using another submission. If Crash verdicts persist, raise the technical assistance card.

## 2. Common Runtime Errors

The grader does not run your notebook. It imports `solution.py` in a new Python process and calls the functions or classes named in the task statement, so code that works in your notebook can fail during grading. Before submitting, restart the notebook kernel and run the self-check in the Local testing section of the task notebook. Error messages are shown only for the pre-validation run.

### 2.1. Missing imports or helpers

```text
NameError: name 'torch' is not defined
ModuleNotFoundError: No module named 'my_helpers'
```

`solution.py` uses something that was imported or defined only in your notebook. A `NameError` gives RE. A missing module gives PE. Put every import and helper that `solution.py` needs in `solution.py` itself, or in a file you commit with it.

### 2.2. CUDA tensors converted to NumPy

```text
TypeError: can't convert cuda:0 device type tensor to numpy
```

Move the whole expression to the CPU before converting it:

```python
# Wrong: only (c == d) is moved to the CPU
mask = (a == b) & (c == d).detach().cpu().numpy()

# Right
mask = ((a == b) & (c == d)).detach().cpu().numpy()
```

### 2.3. Wrong return types

A Presentation Error, or an error such as the following, means your code returned values of the wrong type:

```text
TypeError: Object of type int64 is not JSON serializable
```

Return the types and shapes given in the task statement. If it asks for Python values, convert NumPy and PyTorch values first:

```python
labels = [int(x) for x in labels]
```

### 2.4. Files not found during grading

```text
FileNotFoundError: [Errno 2] No such file or directory: 'weights.pt'
FileNotFoundError: [Errno 2] No such file or directory: 'data/train.npz'
```

During grading, only the files you committed and pushed are available. Load them relative to `solution.py`:

```python
from pathlib import Path

HERE = Path(__file__).resolve().parent
weights_path = HERE / "weights.pt"
```

Reading files from `data/` in `solution.py` may not work during grading. Your code receives its data from the grader, as described in the task statement. Files that `solution.py` loads, such as model weights, must be committed and pushed with it. Each submission is limited to 10 MB, counted over the whole repository, unless the task statement sets a lower limit.

### 2.5. Can my code read the hidden data?

No. Test data and the reference answers for validation and test data are hidden. Reading the grader's files, such as hidden labels, or interfering with grading is cheating under Section 2.10 of the [Contest Rules](contest-rules.md).

## 3. Opening a Terminal

In VS Code, open the menu icon (☰) and choose `Terminal → New Terminal`, or press `` Ctrl+` ``. The terminal opens in a task folder. To go to another task folder:

```bash
cd ~/workspace/task_name
```

## 4. Git and Submitting

### 4.1. How do I submit?

1. Save `solution.py` and any files it loads.
2. Open the Source Control view in the left sidebar (`Ctrl+Shift+G`) and find the task by name.
3. Under Changes, hover over `solution.py` and click the Stage Changes icon (+). Do the same for any files it loads. Do not click the Discard Changes icon (↶) next to it.
4. Enter a commit message in the box under that task's name and click Commit.
5. Click the blue Sync Changes button under the message box, and confirm with OK. If the button does not appear, for example because another file still has changes, open the More Actions icon (…) and choose Push.
6. On the task page of the contest platform, click Submit. The dialog shows the commit that will be tested. If it is not your latest commit, click the refresh icon (↻), then Submit.

The commit shown in the Submit dialog is tested. To see output or errors, open the submission and click the arrow on its test row.

### 4.2. Which files are submitted?

`solution.py`, together with any small files it loads that you commit and push. The task statement may require other files. Changes to the statement notebook do not affect grading.

### 4.3. The platform says "You've already submitted this solution". What should I do?

Each commit can be submitted only once. This message means the commit was already submitted, so it is not tested again and does not use one of your submissions. Change something, then commit, push, click the refresh icon (↻) in the Submit dialog, and click Submit again.

### 4.4. My commit appears in VS Code but is not tested. Why?

The commit has probably not been pushed. The Submit dialog then shows your last pushed commit instead. Push, click the refresh icon (↻) in the dialog, check the commit, then click Submit.

### 4.5. Git says I am not in a repository. What should I do?

Go to the task folder in the terminal (see Section 3). If the Source Control view shows no repository, open the task folder with `File → Open Folder`. If the problem continues, raise the technical assistance card.

### 4.6. How do I keep earlier versions of my solution?

Each pushed commit is a saved version. You can also keep copies:

```bash
cp solution.py solution_v1.py
```

The grader imports only `solution.py`. To submit an earlier version, copy it back to `solution.py`, then commit, push, and click Submit:

```bash
cp solution_v1.py solution.py
```

Edits that are not committed and pushed are not submitted. Later edits do not change a submission that has already been made.

## 5. Restoring Original Files

The first commit of each task repository contains the starting files. **Back up your work before restoring anything. Restoring permanently replaces your current version, and lost work is your responsibility.**

### 5.1. How do I restore the original `solution.py`?

In a terminal in the task folder:

```bash
cp solution.py solution_backup.py
git checkout $(git rev-list --max-parents=0 HEAD) -- solution.py
```

Then commit and push to submit it.

### 5.2. How do I restore other original files?

Use the same command with the file or folder path:

```bash
git checkout $(git rev-list --max-parents=0 HEAD) -- data
git checkout $(git rev-list --max-parents=0 HEAD) -- data/train.npz
```

### 5.3. What if Git cannot restore a file?

Raise the technical assistance card.

## 6. Local Testing and Debugging

### 6.1. How do I test my solution locally?

Run the self-check in the Local testing section of the task notebook. It loads the public data and calls `solution.py` in the same way as the grader. Restart the kernel first so that it imports your latest `solution.py`.

### 6.2. Why does my local score differ from my validation score?

The self-check uses public data, and the validation score uses validation data with hidden reference answers. A large gap often means overfitting to the public data, or that your code does not match how the grader calls it.

### 6.3. Can I use `print()` for debugging?

If a task uses stdout to communicate with the grader, extra output there can cause a Presentation Error. Print debugging output to stderr:

```python
import sys
print("debug message", file=sys.stderr)
```

### 6.4. Can I check GPU usage?

Yes, for example with `nvidia-smi` in a terminal. Do not change system or environment settings.

### 6.5. Should my solution be deterministic?

Fix random seeds if randomness affects your output, so that validation and test results are reproducible.

## 7. Libraries, Models, and Tools

### 7.1. Which libraries can I use?

The packages listed in the [Technical Appendix](technical-appendix.md), the Python standard library, and any tools provided with a task, unless the task statement restricts them.

### 7.2. Can I install packages with pip?

No. Installing packages during the contest is prohibited, and there is no internet access.

### 7.3. Which pretrained models can I use?

Only models supplied with a task as part of its data and described in its task statement.

### 7.4. Can I use an AI assistant?

No. LLM-based assistance is prohibited, including chat assistants, copilots, browser assistants, and AI coding agents, whether local or remote. If a task provides an LLM, you may use that model for help with any task in the same contest.

### 7.5. Where does my code run?

VS Code runs in the browser on a GPU machine allocated to you or your team. The laptop has no GPU.

### 7.6. Where is the documentation?

Offline documentation for the listed packages is available through DevDocs.

## 8. Scores, Leaderboards, and Final Selection

### 8.1. What do the `public` and `private` scores on the platform mean?

`public` is the score on the validation data. It is used for the Validation Leaderboard and for choosing submissions. `private` is the score on the hidden test data. It is not shown during the contest and determines official rankings, medals, and awards.

### 8.2. How are scores normalized?

Each task is scored from 0 at the baseline to 100 at a target based on the Scientific Committee solution or the best participant score. See Section 2.8 of the [Contest Rules](contest-rules.md).

### 8.3. Where can I find the baseline score?

The task description on the contest platform states the baseline score. The baseline scores 0 normalized points.

### 8.4. Are Scientific Committee scores shown?

No.

### 8.5. Why has the leaderboard stopped changing?

The Validation Leaderboard is frozen from one hour before the scheduled end of the contest until after the closing ceremony. During the freeze, your submissions show their evaluation status and raw validation metrics, but not normalized scores.

### 8.6. Which submissions count for final scoring?

You may select up to two submissions per task before the deadline, including submissions that are still queued or running.

| Selected by you | Evaluated on test data |
| --- | --- |
| Two | Both selected submissions. |
| One | That submission and your other submission with the best validation score. |
| None | Your two submissions with the best validation scores. |

If validation scores are tied, the newest submission is chosen.

Your task score is the higher normalized test score of the two.

## 9. Submission Queue

### 9.1. Why has my submission been pending for a long time?

The queue can be long, especially near the deadline. A pending submission is normally waiting for a runner and has not started. Submit well before the deadline.

### 9.2. Are submissions made before the deadline evaluated after it?

Yes.

### 9.3. Can I submit again while a submission is pending?

Yes. Several submissions can be queued at once, and you can keep editing, committing, and pushing.

### 9.4. Can I cancel or reprioritize a pending submission?

No.

### 9.5. Do failed submissions count toward the limit?

- **Yes**, if the failure is caused by your code.
- **No**, if the failure is on the organizers' or platform's side. The submission is rerun without using another submission.

## 10. Where to Ask

| Issue | Channel |
| --- | --- |
| Task details, rules, or grading | A clarification request through the contest platform, written in English. Answers may be limited to yes or no, or a reference to the documents. |
| Laptop, network, keyboard, mouse, VS Code, or platform problems | The technical assistance card, raised as instructed by the organizers. Technical staff do not answer task questions. |

### 10.1. What should I do if VS Code disconnects or stops responding?

Reload the browser page. If the problem continues, raise the technical assistance card.

## 11. Technical Issues and Extra Time

### 11.1. What should I do if I have a technical problem?

Raise the technical assistance card at once. While you wait, keep working on other tasks if you can. Staff record the problem and how long it affected you.

### 11.2. Will I get extra time?

The Scientific Committee decides extra time case by case for substantial technical problems, before or after the scheduled end. Report problems as soon as they occur (Section 2.9 of the [Contest Rules](contest-rules.md)).

### 11.3. What if I have a problem just before the end?

Report it at once, even in the last minutes. Stop at your current deadline and stay at your seat. If an extension is granted, the organizers announce when work resumes and the new deadline, which also applies to submission selection.

## 12. Logistics

### 12.1. Can I leave early?

No. Stay in the hall until the contest ends. When it ends, stop at once and wait for instructions before leaving your desk. If you have reported a technical problem that is not yet resolved, stay at your seat.

### 12.2. Can I write intermediate files?

Yes, in the task folder or a temporary directory. Files outside your submission are not available during grading.

### 12.3. How does the Team Contest differ?

The three teammates share one laptop and have the same GPU allocation, submission limit, and evaluation limits as one individual contestant. Teammates may talk to each other, and otherwise only to contest staff.
