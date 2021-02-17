#### Native DAW options

- Bitwig Studio
- Reaper

#### Mounting & installing Native Instrument .isos

Native Access can be run through Wine.

Installing products through Native Access (in Wine) will fail if it downloads an
.iso and has to mount it (the mount program doesn't work in Wine). In this case,
mount the .iso manually and install it.

```cmd
sudo mount -t udf -o unhide <iso> <mount point>
```

Afterwards, execute the installer exe within to install it.

#### Bridging .dll VST plugins

Options
- linvst
- airwave
- carla (and carla-bridges-win)

`linvst` seems to produce the best results.

```cmd
linvstconvert-cli -i <vst dir>
```

Guitar Rig 5 does not work currently. Thankfully Bitwig Studio has its own amp plugin.