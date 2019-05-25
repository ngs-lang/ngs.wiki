# NGS Use Case: Testing Command Line Tools

Run your command line tool(s) one step at a time, checking the output. Exit codes are checked automatically and exceptions are thrown whenever an exit code is "bad", failing the tests. (Parallel testing is work in progress).

* See also [all use cases](Use-Cases)

## Pre-flight checks

Before running your tests, you might want to assert certain assumptions about the environment.

### Check that Environment Variable is Unset

    if 'BEAME_DIR' in ENV {
        throw Error("BEAME_DIR environment variable must be unset for tests")
    }

    # or shorter alternative
    'BEAME_DIR' in ENV throws Error("BEAME_DIR environment variable must be unset for tests")

Output would be the following message or nothing:

    ...
    +--------------------------------------------------------+
    | BEAME_DIR environment variable must be unset for tests |
    +--------------------------------------------------------+

Exit code will be 240 (exception) in case of the message above.

### Check that Environment Variable is Set

    ENV.MY_VAR

Output would be the following message or nothing:

    ...
    +-------------------------------------------+
    | Environment variable 'MY_VAR' is not set. |
    +-------------------------------------------+

Exit code will be 240 (exception) in case of the message above.

### Check that a File Exists

Here the file is the CLI tool to be tested. Can't test if it's not there.

    BEAME_BIN = '../../src/cli/beame.js'
    if not(File(BEAME_BIN)) {
       die("Could not find beame binary. Please make sure you are running this script from the tests/cli_tests directory")
    }

Output would be the following message or nothing:

    ...
    +-------------------------------------...
    | Could not find beame binary. Please ...
    +-------------------------------------...

Exit code will be 1 in case of the message above.

## Run a Command, Parse JSON Output

	token = ``$BEAME_BIN token create --fqdn $BEAME_AUTH_FQDN --data NONE --format json``

`token` is a data structure parsed from the JSON that `$BEAME_BIN` external program returns.

## Assert things
