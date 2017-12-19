By default, pynx584 should create a config.ini file the first time your alarm panel sends information about zone names. If that does not happen you can create the file manually and add/modify the following sample `config.ini` contents:
```
[config]
max_zones = 8
euro_date_format = False

[email]
fromaddr = security@foo.com
smtphost = imap.foo.com

[zones]
1 = Study
2 = Kitchen
3 = Hallway 1
4 = Hallway 2
5 = Pool Room
6 = Front Door
7 = Rear Door
8 = Garage Door
```