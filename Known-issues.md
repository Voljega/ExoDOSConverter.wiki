A few games in eXoDOS v4 have some conversion issues with this tool.

#### The 11th Hour (1995)

The generation autodetects some error but the game actually should run fine.

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\11thHour` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\
@imgmount d ".\eXoDOS\11thHour\discs\1.cue" ".\eXoDOS\11thHour\discs\2.cue" ".\eXoDOS\11thHour\discs\3.cue" ".\eXoDOS\11thHour\discs\4.cue" -t iso
cd ..
@c:
@echo off
cls
echo.
echo Press Ctrl-F4 when prompted to switch CD's.
echo.
pause
@call run
exit
```

#### Pim-Pam-Pum (1992)

The archive of the game contains some strange file with a special character at the beginning which seems to be unused by the game.
Unzip the `Pim-Pam-Pum (1992).zip` archive, suppress the file (named eihter `_EC.SAM` or some variation with a special character instead of `_`).
Then recompress folder `PimPam` and rename the zip as `Pim-Pam-Pum (1992).zip`

#### BAT 2 - The Koshan Conspiracy (1992).zip

This floppy version uses the CD of the CD version

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\KCDFlop` of the collection can be fixed like that to pass generation:
```
[autoexec]
cd ..
@cd ..
@mount c .\eXoDOS\
@c:
cls
@cd kcdflop
@koshan.com
exit
```

#### Sooty and Sweep (1992)

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\SootySwe` of the collection can be fixed like that to pass generation:
```
[autoexec]
@mount c .\eXoDOS\SootySwe
c:
@imgmount a sooty.img -t floppy
a:
sooty
exit
```

#### Enterprise (1989)

An extra imgmount command is used which shouldn't be here

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\Enterp89` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\Enterp89
c:
@cls
@boot ENTERPRI.IMG -l a
exit
```

#### Zombieville (1997)

The game is fine but the cue file are not properly recognized by the converter
Unzip the `Zombieville (1997).zip` archive, and modify the first lines of the two cue files.
For `Zombieville.Cd1Of2.cue` : `FILE "Zombieville.Cd1Of2.bin" BINARY`  
For `Zombieville.Cd2Of2.cue` : `FILE "Zombieville.Cd2Of2.bin" BINARY`

Then recompress folder `zombvill` and rename the zip as `Zombieville (1997).zip`


#### Das Hexagon-Kartell

Typo in the `dosbox.conf` for the game

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\DasHexag` of the collection can be fixed like that to pass generation:
```
[autoexec]
echo off
mount c .\eXoDOS\DasHexag
imgmount d ".\eXoDOS\DasHexag\CD\HEXAGON_CD1.iso" ".\eXoDOS\DasHexag\CD\HEXAGON_CD2.iso" -t cdrom
c:
@cd HEXAGON
cls
echo.
echo This game spans 2 CDs. Press Ctrl+F4 when prompted to switch to the next disc.
echo.
pause
cls
@call HEXAGON
exit
```


#### Mathology (1993)

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\matholog` of the collection can be fixed like that to pass generation:
```
[autoexec]
@mount c .\eXoDOS\matholog
@imgmount a .\floppy\Disk1.IMA -t floppy
c:
cls
SBFMDRV.COM
cd mathlogy
cls
@call math
exit
```


#### Orion Burger (1996) (Linux only)

One of the paths in `dosbox.conf` of the game doesn't use the right case.  
However, the converted game should run fine in DOSBox

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\burger` of the collection can be fixed like that to pass generation:
```
[autoexec]
@mount c .\eXoDOS\BURGER
imgmount d .\eXoDOS\burger\cd\DBURGER.cue -t cdrom
@c:
cd burger
cls
@call run
exit
```

#### Touchdown Football (1984) (Linux only)

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\Touchdow` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\Touchdow
c:
cd Touchdow
cls
@boot "TPCJR.img" -l a
exit
```

#### Panoplia: The Full Armor of God (1991) (Linux only)

One of the paths in `dosbox.conf` of the game doesn't use the right case.  
However, the converted game should run fine in DOSBox

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\panoplia` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\Panoplia
imgmount a .\eXoDOS\panoplia\floppy\panoplia.ima -t floppy
c:
cd panoplia
@cls
@panoplia
exit
```
