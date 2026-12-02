# Lab 06 notes

Name: Filip

## Class

Command used to execute the script:

`python3 scene_report.py` from the Lab06 folder
It stopped at the pandas import because pandas is not installed in this environment

Two report rows I checked against the rules:

D should be ELIGIBLE because cloud_percent is exactly 20 and size_mb is 600
F should be INVALID because size_mb is 0 so the invalid check comes before the cloudy check
These are checks against the input data and rules rather than a saved report

Observed counts at a limit of 20:

The notebook classifier check gave 5 ELIGIBLE and 1 CLOUDY and 2 INVALID
The script report has not been verified yet because the run stopped at the import

My explanation of one loop, return, or repeated record decision:

return results belongs after the loop becuase every scene needs to be checked first
If it was inside the loop the function would stop after the first scene and leave out the rest

Agreed stopping point, if setup or time prevented completion:

No stopping point has been agreed with the instructor
The notebook A1 and A2 are filled in but the script loops in C2 and C3 still need completing
The script also needs pandas available before the saved report can be checked

## At home

Predicted selected labels and sizes at an individual limit of 250 MB, before running:

Observed saved rows, and any explanation of a mismatch:

Prediction and observed result at 100 MB:

One suggestion I accepted or changed and the example that checked it, or my own check if I used no LLM:
