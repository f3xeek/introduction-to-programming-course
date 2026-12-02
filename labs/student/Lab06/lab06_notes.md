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

H1 at 250 MB then H3 at 150 MB then the second H1 at 100 MB
The first H1 is exactly at both limits so it should be included
H2 should be excluded because 800 MB is above the size limit even though its cloud percentage is low

Observed saved rows, and any explanation of a mismatch:

The saved CSV had H1 at 250 MB then H3 at 150 MB then H1 at 100 MB which matches the prediction
Both H1 records stayed in the result and H2 was excluded
The script ran using the sP environment and the saved report had the columns scene_id and size_mb

Prediction and observed result at 100 MB:

I expect only the second H1 at 100 MB to remain
H3 should be excluded because 150 MB is above the new limit
The saved report had only H1 at 100 MB as expected
I restored the size setting to 250 MB and ran the script again so the final report has all three selected records

One suggestion I accepted or changed and the example that checked it, or my own check if I used no LLM:

I used an LLM to help write the loop and accepted its suggestion to check ELIGIBLE and the size limit together
The first H1 with cloud_percent 20 and size_mb 250 checked that equality is allowed
Keeping both H1 records also checked that repeated labels are treated as seperate records
