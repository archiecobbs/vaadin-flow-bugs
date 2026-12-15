# vaadin-flow-bugs
Reproducer for https://github.com/vaadin/flow/issues/28055

Reproducer for this issue: https://github.com/vaadin/flow/issues/28055

How to run this and reproduce the bug (MacOS only):

1. Verify Tomcat installed via homebrew as "tomcat"; if not edit `run.sh` and change `TOMCAT_NAME`
1. Verify you are OK with the log file `${HOME}/vbug.log` being created
1. Run the shell script `run.sh` and notice the error logged
