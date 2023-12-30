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
c: 
cls 
@call start 
exit
```

#### F-15 Strike Eagle (1985)

The way the C mount is written is not compatible with the converter

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\f15se` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\f15se\
c:
cls
@boot .\floppy\ega.img -l a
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

#### Kaiser Deluxe (1995)

An extra imgmount command is used which shouldn't be here, as the corresponding cd doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\kaisdlx` of the collection can be fixed like that to pass generation:
```
[autoexec]
@mount c .\eXoDOS\kaisdlx
c:
cls
@cd
@kaiser
exit
```

#### Marble Master (1997)

An extra imgmount command is used which shouldn't be here, as the corresponding cd doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\marbmast` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\marbmast
@c:
cls
@call run
exit
```

#### The New Print Shop Companion (1994)

Several extra mount command are used which can't be converted properly

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXo\!dos\NewPSC` folder of the collection can be fixed like that to pass generation:
```
[autoexec]
imgmount a .\eXoDOS\NewPSC\floppy\INST31.IMA .\eXoDOS\NewPSC\floppy\DATA31.IMA .\eXoDOS\NewPSC\floppy\PROG31.IMA -t floppy
mount c .\eXoDOS\NewPSC
c:
cd NEWPSC
@cls
@psc
exit
```

#### Operation Just Because (1995)

An extra imgmount command is used which shouldn't be here, as the corresponding cd doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\OpJusBec` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\OpJuBec
c:
@cls
@ojb
exit
```
#### TNM 7 Second Edition (2018)

An extra mount command is used which shouldn't be here, as the corresponding file doesn't exist

The `[autoexec]` part of `dosbox.conf` file in the `eXoDOS\eXoDOS\!dos\TNM7SE` of the collection can be fixed like that to pass generation:
```
[autoexec]
mount c .\eXoDOS\TNM7SE
c:
cd TNM7SE
cls
@TNM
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
