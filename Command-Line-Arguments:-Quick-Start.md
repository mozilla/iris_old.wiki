The full range of command-line arguments for Iris is contained in `parse_args.py`, but this is a quick start if you don't feel like reading that file. These are listed from most to least important.


***


### The most frequently used arguments:

**-t Tests to run**

One or more tests, separated by commas, no spaces. The .py suffix is not necessary.

`iris -t tabs,clear_history,default_zoom_level`



**-d Test directories to run**

One or more package directories, separated by commas, no spaces. 

`iris -d awesomebar,unit_tests`

**-x Tests or directories to exclude**

One or more tests/directories, separated by commas, to exclude from the run. 

`iris -d unit_tests -x mouse_events`

**-f Branch of Firefox to run**

`iris -f nightly`

This defaults to 'beta' but can also be 'release', 'nightly', or 'esr'. Or, you can skip the downloading process and just run Iris with your local build by using 'local'. You can also provide a local file path to a package or build directory to test a local build.

**-l Locale**

Download build from list of supported locales, currently:
'en-US', 'zh-CN', 'es-ES', 'de', 'fr', 'ru', 'ar', 'ko', 'pt-PT', 'vi', 'pl', 'tr', 'ro', 'ja'

`iris -l ro`

**-i Debug level**

`iris -i DEBUG`

Controls the verbosity of logging output. Parameters are 'CRITICAL', 'ERROR', 'WARNING', 'INFO', 'DEBUG'. The default is 'INFO', but choosing 'DEBUG' will generate much more information.


### Less frequently used:


**-c Clean**

When used, delete all old runs and cached builds on disk.

`iris -c`

**-m Mouse speed**

Number of seconds to allow between mouse move operations. Defaults to 0.5. More time will help debug a test but can add artificial errors if a pattern search time has been exceeded.

`iris -m 1.0`

**-n No check for key lock**

Turns off the default check for toggled keys on the keyboard. Iris tests may not function correctly when users have certain keys toggled, but for reasons of speed or compatibility, this check can be disabled.

`iris -n`

**-b Spotlight**

Turn on real-time pattern, region, and location spotlighting on screen. Helpful to debug a test, but can add artificial errors if a pattern search time has been exceeded because of drawing operations.

`iris -b`

**-s Save profile**

Save all profiles used during run to disk. Use only when disk space is not an issue.

`iris -s`

**-r TestRail**

Turn on reporting to TestRail, with credentials provided in config file.

`iris -r`

**-e Email results**

Send summary of results to an email address, using credentials provided in config file.

**-o Override**

Run tests, even if disabled.

`iris -o`

**-p Port**

Port to use for local web server. Defaults to 2000, override if this is a problem for your local Iris use.

`iris -p 2001`


***

### For special use only. Do not use unless you know what you are doing:

**-g Debug image locations**

Debugging feature used to find misplaced patterns in project. Will go away.

**-w Working directory**

Change working directory of project. Support for this may go away.

**-z Resize all images**

Downsizes all high-resolution images in project to normal resolution. Experimental feature, do not use.



