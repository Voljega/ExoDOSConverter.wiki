A few games in eXoDOS v6 have some conversion issues with this tool.

#### Airlines (1994)

An extra mount command is used which shouldn't be here, as the corresponding floppy doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\Airlines` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\Airlines
# mount a .\eXoDOS\Airlines\floppy -t floppy
c:
cd Airlines
cls
@call AIRLINES
exit
```

#### Bible Adventures (1994)

An extra mount command is used which shouldn't be here, as the corresponding floppy doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\BibleAdv` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\BibleAdv
# mount a .\eXoDOS\BibleAdv\floppy -t floppy
imgmount d .\eXoDOS\BibleAdv\cd\Bible_Adventures.cue -t cdrom
c:
cd biblea
cls
@biblea
exit
```

#### brixII (1990)

An extra imgmount command is used which shouldn't be here, as the corresponding cd doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\brixII` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\brixII
# imgmount d .\eXoDOS\brixII\RLOFT2.ISO -t cdrom
c:
TURBOKEY A1
@cls
@BRIX2
exit
```

#### Drakkar (1989)

The configuration part seems to reference the wrong game.

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\Drakk89` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
@echo off
mount c .\eXoDOS\Drakk89
imgmount a .\eXoDOS\Drakk89\disk.img -t floppy
c:
@cls
call run.bat
exit
```

#### Escape from Mars (1984)

An extra imgmount command is used which shouldn't be here, as the corresponding cd doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\EscMars` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\EscMars
# imgmount d .\eXoDOS\WolfROTT\cd -t cdrom
c:
@cls
@call MARS-ESC
exit
```

#### Extreme Velocity (1995)

An extra imgmount command is used which shouldn't be here, as the corresponding cd doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\ExtVelo` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\ExtVelo 
# imgmount d .\eXoDOS\ExtVelo\cd -t cdrom 
c: 
cls 
@call start 
exit
```

#### F-15 Strike Eagle (1985)

An extra mount command is used which shouldn't be here, as the corresponding floppy doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\f15se` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\f15se\
c:
cls
@boot ega.img -l a
exit
```

#### Full Metal Planet (1990)

An extra mount command is used which shouldn't be here

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\fullmeta` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\fullmeta
# mount a .\eXoDOS\fullmeta\floppy -t floppy
c:
cd fmp
cls
@fmp
exit
```

#### Phantasmagoria (1995)

The `imgmount` line in the `dosbox.conf` is missing a space and there a extra space between the two first cds

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\Phantasm` of the collection can be fixed like that to pass generation:
```
[autoexec]
echo off
mount c .\eXoDOS\Phantasm
imgmount d ".\eXoDOS\Phantasm\CD\Phantasmagoria_CD1.iso" ".\eXoDOS\Phantasm\CD\Phantasmagoria_CD2.iso" ".\eXoDOS\Phantasm\CD\Phantasmagoria_CD3.iso" ".\eXoDOS\Phantasm\CD\Phantasmagoria_CD4.iso" ".\eXoDOS\Phantasm\CD\Phantasmagoria_CD5.iso" ".\eXoDOS\Phantasm\CD\Phantasmagoria_CD6.iso" ".\eXoDOS\Phantasm\CD\Phantasmagoria_CD7.iso" -t cdrom
c:
cls
echo.
echo This game spans 7 discs. When prompted to change CD's, press
echo Ctrl-F4. Each time you press these keys, it will load the next
echo disc in order. Disc 1 is already loaded, so it will change to
echo disc 2, then disc 3, etc...
echo.
pause
@call run
exit
```

#### Pim-Pam-Pum (1992)

The archive of the game contains some strange file with a special character at the beginning which seems to be unused by the game.
Unzip the `Pim-Pam-Pum (1992).zip` archive, suppress the file (named eihter `_EC.SAM` or some variation with a special character instead of `_`).
Then recompress folder `PimPam` and rename the zip as `Pim-Pam-Pum (1992).zip`


#### Spheroids (1993)

The archive of the game contains a `SPHEROID.BAT` file with some bad characters in it.  
Unzip the `Spheroids (1993).zip` archive, replace the content of `SPHEROID.BAT` with this :
```
echo off
cls
if exist PSMCFG2.DAT goto play_game
psmcfg2
if exist PSMCFG2.DAT goto play_game
echo
echo Please execute "PSMCFG2.EXE" to configure soundcard
echo
goto end_of_batch
:play_game
ssprog %1 %2 %3 %4 %5 %6 %7 %8 %9
:end_of_batch

```
Then recompress folder `Spheroid` and rename the zip as `Spheroids (1993).zip`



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

#### Zombieville (1997)

The game is fine but the cue file are not properly recognized by the converter
Unzip the `Zombieville (1997).zip` archive, and modify the first lines of the two cue files.
For `Zombieville.Cd1Of2.cue` : `FILE "Zombieville.Cd1Of2.bin" BINARY`  
For `Zombieville.Cd2Of2.cue` : `FILE "Zombieville.Cd2Of2.bin" BINARY`

Then recompress folder `zombvill` and rename the zip as `Zombieville (1997).zip`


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
