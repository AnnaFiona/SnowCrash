
# Leads

## gargoyle

The user 'flag01' has one process runnging
See with `htop -u flag01`
PID: 676
CMD: /opt/snowcrash/level01/gargoyle kooda7puivaav1idi4f57q8iq0

With `find / -user flag01 2> /dev/null` you can see many files that seem all related to that process.

# Solution

The argument with which the gargoyle deamon is started is the flag.
