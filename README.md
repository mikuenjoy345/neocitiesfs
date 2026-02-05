# NeoCitiesFS
This allows one to mount their neocities account and access it with their terminal or window manager!
( https://jjakke.neocities.org/ )

## Prerequisites
* Perl
* Your OS can do Fuse

### Debian/Ubuntu
```
apt install libfuse-perl libjson-perl libfile-slurper-perl libmojolicious-perl
```

### Other distros
```
idk lol
```

## Install
```
git clone git clone https://dev.jjakke.com/jjakke/neocitiesfs.git
```

## Usage
```
cd neocitiesfs/
./neocitiesfs.pl
```

### Ideal way to run this program
```
./neocitiesfs.pl -c config.json -m mnt/ &> /dev/null &
```

### Command line flags
* --user -u:       Your username
* --pass:          Your password
* --api  -a:       Your api
* --mountpoint -m: Your mountpoint
* --config -c:     Your config file
* --paid:          1 or 0 (default 0)

Paid flag tells the program "actually, I spend $5/month on a good product, therefore I have 50GB allocated to me *instead* of 1GB."  Since this is perl, any number that isn't 0 is considered true, boolean wise.

### Security Considerations with --pass
It is probably not a good idea to have --pass in your history or process name (eg when using htop).  Using --config should work to 'hide' your password (which is now stored in a json file.  Much much better...  Assuming root user isn't hostile to you and you've change the DAC perms to 600.  And your account never gets compromised...)


## Help! I can't access the directory that I mounted to but killed the script??
```
sudo umount /path/to/mountpoint
```
or
```
fusermount -u /path/to/mountpoint
```

## Help!! My user can't run the mounting script!
Convince your admin to set 
```
user_allow_other
```
in /etc/fuse.conf
