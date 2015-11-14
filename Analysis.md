# Analysis Software

## Overview
Flipit's analysis software is a series of scripts that combine injection site, source code, and runtime
injection information to generate graphs about the fault injection campaign.
The scripts read the compiler log files and run output files to store key
information into a database that is used when visualizing the fault injection
campaign.

Such graphs include:
- Classification of injections based on instruction type
- Percent of injections based on function (includes type information
- Signals generated
- Trials with detection (includes bit locations and types)
- Latency of detection
- Trials that unexpectedly terminate (includes bit locations and types)

The scripts are extensible with user defined functions placed in 'custom.py'.
The user can collect information from the run output files being parsed,
e.g. application progress, SDC detector performance, by extending the
database's tables or creating their own, and visualize their data, or
combine data that is already collected into new visualizations.

### Usage

These scripts depend on 'numpy', 'matplotlib', and 'sqlite3'.
To use these scripts:

1. modify 'analysis_config.py'
1. run `python main.py`

## Example
Visualization of Jacobi.

TODO: Show code additions for custom logging, and example runner script

## Adding customization

The file `$FLIPIT_PATH/scripts/analysis/custom.py` allows for visualization of custom data. The function

```python
def customInit(c):
```

is intended for the user to add/modify tables to store information that is outputted during an application run. For example, if we are running an iterative application and use the function `FLIPIT_SetCustomLogger` to display the current iteration when an injection occurs. We can add the following code to `customInit` to alter the trials table with a column for iteration in which an injection occurs.

```python
c.execute("ALTER TABLE trials ADD COLUMN iter int")
```

We now turn our attention to `customParser` which gets called for each line in the output file from a run. We extend this function with the following code to log the iteration number.

```python
if numIterationMessage in l:
          iter = int(l.split(" ")[-1])
          c.execute("UPDATE  trials SET  iter = ? WHERE trials.trial = ?", (iter, trial)
```
The variable `numIterationMessage` is a string that has a snipit of the message that is logged with `FLIPIT_SetCustomLogger`. We can define this variable in  the file `$FLIPIT_PATH/scripts/analysis/anlysis_config.py`.


To visualize our logged data, we need to write plotting functions. We can create these functions inside `visualize.py` and make use of some of the wrappers around matplotlib's `'piechart` and `barchart`. Database queries are required to retrieve the data for visualization.

TODO: Add function queries for example.
