Windows installer build on top of the NSIS. Like other applications, installers made by NSIS return error levels as a result of their execution. Checking the error level can be useful if you call an NSIS installer from another application or installer.

    0 - Normal execution (no error)
    1 - Installation aborted by user (cancel button)
    2 - Installation aborted by script