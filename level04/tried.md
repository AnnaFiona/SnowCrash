<!-- this file is for documentation of tried exploits etc -->

# leads:
- there is a script that runs periodically ```systemctl status babel```
- there are some hidden files in /home/level04 that look like they get called by the babel script that run periodically, maybe we can use that. (didn't check if they actually get called)
- the babel script is in /opt/snowcrash/level04/

- The script uses m4 template files to generate nginx conf. The template folder and file is writable!
```
level04@snowcrash:/opt/snowcrash/level04$ id
uid=1005(level04) gid=1007(level04) groups=1007(level04),987(babel),1001(levelgroup)
level04@snowcrash:/opt/snowcrash/level04$ ls -la /var/lib/babel/templates/
total 16
drwxrwxr-x 2 root   babel 4096 Jun  9  2026 .
drwxr-xr-x 3 flag04 root  4096 Jun  9  2026 ..
-rw-rw-r-- 1 root   babel 4763 Jun  9  2026 template.m4
```

# Solution

Use `include()` in the m4 template to read the flag file:
1. Replace the file at `/var/lib/babel/templates/template.m4` with the version in this repo.
2. Wait until the services runs again.
3. Read `/var/lib/babel/output.conf`
