Firefox has the ability to auto-update itself. Iris has the ability to test this mechanism via two types of update tests: **manual** and **background**.

* The **manual update test** simulates the update process when a user visits the "About Firefox" menu, when an update is available.

* The **background update test** simulates the process when an update is available upon launch of Firefox.

The update tests are included in the Iris test repository, but are disabled by default to avoid interfering with other types of tests. Therefore, running them requires specific configuration of Iris in two steps: editing the project's `config.ini` file, and passing in custom runtime parameters.

<hr>

### Editing the config file

The `config.ini` file is found in the root of the Iris repo. It contains various default entries that can be used by test cases, as well as Iris itself. 

The update tests rely on customized entries in this file. This is because the logic for update rules can change between Firefox releases, and must be entered manually. For more specific information on the latest update rules, use the `#releaseduty` IRC channel.

Below is an example of update rules from the `config.ini` file that have been used to test Firefox. 

```
[Update]
[{'channel': 'beta', 'os': 'win,linux,osx', 'starting_condition': '<56.0b3', 
'steps': '56.0b3,latest'},
{'channel': 'beta', 'os': 'win,linux,osx', 'starting_condition': '>=56.0b3', 
'steps': 'latest'}]
```

**Properties:**

* The `channel` is equal to the desired Firefox channel you wish to test. This can be `beta`, `release`, `dev`, or `esr`.

* The `os` is used to specify up to three supported platforms that the test can be run on, which can be `win`, `linux`, and/or `osx`, separated by commas, with no spaces.

* The `starting_condition` is the full version string of the desired Firefox build to begin from, prefixed with a combination of desired operators `>`, `<`, and/or `=`.

* The `steps` are used to indicate which, if any, intermediate versions of Firefox are to be validated during the update process, and what the expected final version of Firefox should be.

In the above example, `beta` is the desired channel to be run, and it is supported on all three platforms indicated. The next properties `starting_condition` and `steps` define the actual update rule. If the starting version is < 56.0b3, Firefox will be updated to 56.0b3 and after that to the latest available version. Otherwise, if the starting version is >= 56.0b3, Firefox will directly update to the latest available version. 

Note that there are actually two items within this one config file entry above. Each one is a rule and is applied to your update run. There is no validation provided for potentially conflicting rules, so use caution. 

<hr>

### **Running the update tests**

Choose the version of Firefox to test by using the `-f` flag, equal to the specific version number of the build you wish to begin updating from. 

Choose the desired locale by using the `-l` flag, equal to any of the following values: `en-US, zh-CN, es-ES, ja, de, fr, ru, ar, ko, pt-PT, vi, pl, tr, ro`.

Since the update tests are considered disabled by default - to avoid being accidentally run alongside other tests - we use the override flag `-o` when running them. 

**Examples:**

```
iris -t manual_update -f 55.0b3 -l ro -o
iris -t background_update -f 60.0 -l ja -o
```

The first example runs the manual update test with the beta build Firefox 55.0b3, Romanian locale.

The second example runs the background update test using the release build of Firefox 60.0, Japanese locale.

Once again, the `-o` flag must be added to run these tests.

## **Running the update tests for a batch of builds**
In the `tools` folder you will find a bash script for running a update tests against multiple builds. 

The script is designed to meet the requirements of the Release QA Firefox sign-off process and therefore defaults to running the `manual update` and `background update` plus the `default search code` tests for each `locale`:`version` pairing specified.

It should be noted that some of the default search code tests will be skipped depending on the locale/region.

**Usage:**
```
./tools/run_update_suite.sh:

    -l | --locales=comma separated list of locales to test [eg. en-US,fr,de,etc]
    -v | --versions=comma separated list of versions to test [eg. 64.0b10,65.0,etc]
    -u | --channel=update channel to test [release,beta,beta-cdntest,etc]
    -t | --tests=comma separated list of additional tests/test-groups to run [eg. clear_recent_history,bookmarks,etc.]
```

**Example:**
```
./tools/run_update_suite.sh --locales=en-US,fr,de --versions=64.0b10,65.0b11,63.0b5 --channel=beta-cdntest --tests=clear_all_history
```
The above example will test `64.0b10 en-US`, `65.0b11 fr`, and `63.0b5 de` updates on the `beta-cdntest` channel, running the `clear_all_history` test after the update and search code tests have been performed.