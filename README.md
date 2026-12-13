# Zyxel-NAS326
Ständiges peepen deaktivieren

Per SSH drauf und:

```buzzerc -s && rm /sbin/buzzerc```

Verbinden per SSH
```ssh -o HostKeyAlgorithms=+ssh-rsa root@192.168.1.40```

