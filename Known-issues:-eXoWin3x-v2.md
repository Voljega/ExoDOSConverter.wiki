**Titanic: A Mysterious Undersea Adventure (1998)**

The generation autodetects some error which might prevent the the game from running fine.

The [autoexec] part of dosbox.conf file in the eXoDOS\eXoWin3x\!win3x\TitMyst of the collection can be fixed like that to pass generation:

```
[autoexec]
@echo off
mount c .\eXoWin3x\TitMyst
mount d .\eXoWin3x\TitMyst\cd\ -t cdrom 
d: 
path=C:\;z:\;c:\windows\ 
@cls
@win titanic
exit
```