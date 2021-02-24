**Titanic: A Mysterious Undersea Adventure (1998)**

The generation autodetects some error which might prevent the the game from running fine.

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoWin3x\!win3x\TitMyst` of the collection can be fixed like that to pass generation:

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

**Harpoon Classic (1995)**

The generation autodetects an error which should not prevent the game from running fine.

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoWin3x\!win3x\HarpC95` of the collection can be fixed like that to pass generation:

```
[autoexec]
mount c .\eXoWin3x\HarpC95 
c: 
path=C:\;z:\;c:\windows\ 
@cd winharp
@cls 
@win runexit winharp
exit
```

**King's Quest VII - The Princeless Bride (1994)**

The generation autodetects an error which should not prevent the game from running fine.

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoWin3x\!win3x\KQ73x` of the collection can be fixed like that to pass generation:

```
[autoexec]
mount c .\eXoWin3x\KQ73x\
imgmount d .\eXoWin3x\KQ73x\cd\King's_Quest_7_v2.00b.cue -t cdrom
d: 
path=C:\;z:\;c:\windows\;d: 
@cd sierra\kq7
echo off
cls 
echo.
echo After you begin the game you can change the video size to "full" in
echo the options (click the red gem).
echo.
pause
cls
@win
exit
```