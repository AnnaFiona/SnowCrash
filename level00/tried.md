<!-- this file is for documentation of tried exploits etc -->
ssh level01@192.168.122.1 -p 4242


level01 key: f2av5il02puano7naaf6adaf3a

# solving strategy:

```
> find / -user flag00 2>/dev/null
/home/flag00
/opt/snowcrash/level00/hiro
```

In /opt/snowcrash/level00/ is an executable named hiro. We scp'd it and decompiled it with Ghidra. Inside the decompiled file is a "FUNCTION" section. In that (pretty far down) is a section where you can read all output for commands you can enter inside the shell that opens when you run the program. Among this is the key in plain text.



## leads:
- SGID exploit?
- look at polkit ??? (/url/libexec)

## file permissions in root:
### bin
-rwxr-sr-x  1 root shadow     72184 May 30  2024 chage
-rwxr-sr-x  1 root crontab    39664 Feb 10  2026 crontab
-rwxr-sr-x  1 root shadow     27152 May 30  2024 expiry
-rwxr-sr-x  1 root _ssh      309688 Apr 28  2026 ssh-agent

### bin.usr-is-merged
 -
### boot
 -
### cdrom
 -
### dev
 -
### etc
drwx------   2 flag08 flag08       4096 Jun  9 19:03 blacksun
drwx------   2 flag03 flag03       4096 Jun  9 19:03 burbclave
-rw-r-----   1 root   shadow       1593 Jun  9 19:04 gshadow
-rw-r-----   1 root   shadow       1580 Jun  9 19:04 gshadow-
drwxr-xr-x   2 root   juanita_grp  4096 Jun  9 19:04 juanita
drwxrwxr-x   2 root   landscape    4096 Feb 10  2026 landscape
-rw-r-----   1 root   shadow       3728 Dec  2 11:34 shadow
-rw-r-----   1 root   shadow       3727 Jun  9 19:04 shadow-

### home
packer and fourtytwo ???

### lib
 -
### lib64
 -
### lib.usr-is-merged
 -
### lost+found
 -
### media
 -
### mnt
 -
### proc
### root
 -
### run
drwxrwx---  2 flag08 blacksun   60 Dec  2  2026 blacksun
srw-rw----  1 root   lxd         0 Dec  2  2026 lxd-installer.socket

### sbin
 -
### sbin.usr-is-merged
 -
### snap
 -
### srv
 -
### swap.img
 -
### sys
 -
### tmp
 -
-rw-r--r--  1 flag02 flag02   27 Dec  2  2026 kourier_delivery.tmp
### usr
 -
### var
drwxrwsr-x  2 root staff  4096 Apr 22  2024 local
drwxrwxr-x 13 root syslog 4096 Dec  2  2026 log
drwxrwsr-x  2 root mail   4096 Feb 10  2026 mail
