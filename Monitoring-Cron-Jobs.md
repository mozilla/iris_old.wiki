An Iris run can be tracked through our cron job setup that executes all the Iris tests everyday at 5:30 PM GMT+2 time and can be analyzed through our [email report](https://github.com/mozilla/iris_old/wiki/Generating-email-reports).

## Tracking tests

We need to ensure that test failures are properly tracked and addressed in a timely manner and that means we need to know each day if we have new failures comparative with the last run.

For that our reporting system should look like this:

`Tests: Total 150, Skipped 35 (10 Blocked), Failed 7 (3 Errors), Passed 108` 

where **Skipped** section plays a very important role because here we can determine after each run if we have failures that are in progress to be fixed.

This [document](https://docs.google.com/spreadsheets/d/1Rh22zyPJYhrAUeyqLwcEgSogNDC1VOaJ8DsMFDLlavY/edit#gid=0) will help us to have a clean failures triage.

### Process explained

Each day cron jobs will be analyzed and the document mentioned above will be filled with the new information provided by the cron job.

Consider this cron job status `Tests: Total 150, Skipped 35 (10 Blocked), Failed 7 (3 Errors), Passed 108` for example, first mandatory step to be performed is to access the [Iris Cron Job Monitoring](https://docs.google.com/spreadsheets/d/1Rh22zyPJYhrAUeyqLwcEgSogNDC1VOaJ8DsMFDLlavY/edit#gid=0) document and fill the fields accordingly with the cron results.

For each new **failure** please fill an issue and address it into the document in the specific `Issues No` column. 

If the issue can be fixed right away please do that and move the recorded test inside of the `Passed` column.

In case that multiple failures are encountered these steps should be followed:

* Fill an issue for each encountered failure.
* Determine if the failure is regarding a `Firefox Bug` or an `Iris Bug`. If it is the former, please put "[iris]" in the Details > Whiteboard section of the associated bug. 
* For the failing tests please set the `blocked_by` flag with a bug number for a `Firefox Bug` or if it's an `Iris Bug` set `blocked_by` to the corresponding Iris GitHub issue number.  Also please set the appropriate `exclude` flag inside the Iris run, the `exclude` flag will disabled the test in subsequent runs.
* If the test is failing on Iris side, fix the tests. If the test is blocked by a Firefox bug,  we'll have to monitor the blocking bug progress.  Once the issue/bug is resolved,  re-enable the test case by removing the `exclude` flag from the test case.
* Update the document after each failure is successfully fixed.


### Short Notice

Please consider editing only the categories that correspond to `Date` when the fixes are made.