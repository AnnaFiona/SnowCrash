<!-- this file is for documentation of tried exploits etc -->

# Leads

## kourier

- in /tmp is a file named kourier_delevery.tmp that has flag02 as group and user

The user 'flag02' has one process runnging
See with `htop -u flag02`
PID: 661
CMD: /opt/snowcrash/level02/kourier

With `find / -user flag02 2> /dev/null` you can see many files that seem all related to that process.

# Solution

```
cat /tmp/kourier_delivery.tmp
```

