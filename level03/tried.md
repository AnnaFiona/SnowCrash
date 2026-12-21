<!-- this file is for documentation of tried exploits etc -->


# solution:
We found CMakeList.txt in /opt/snowcrash/level03/.
Since we didn't have the rights to execute it in the folder we tried executing it in /home/level03 which worked.
We got errors that it couldn't find build.cmake so we looked if it existed somewhere but it didn't, so we tried to make it in the /var/lib/burbclave/staging directory which worked.
We wrote a tiny script in the build.cmake that reads /home/flag03/flag and prints the contents into a file in the tmp folder so we can read it. The contents of that file is the key for the next level. Systemctl runs CMakeList.txt periodically (look at /etc/systemd/system/burbclave.timer).

# burbclave files:


There is also a folder with burbclave permissions: 
"/var/lib/burbclave"
it has an empty directory 'staging' inside.
```bash
level03@snowcrash:/var/lib/burbclave$ ls -la
total 12
drwxrwxr-x  3 root burbclave 4096 Jun  9  2026 .
drwxr-xr-x 46 root root      4096 Dec  2 11:17 ..
drwxrwxr-x  2 root burbclave 4096 Jun  9  2026 staging
```
