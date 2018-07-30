#### Editing config.ini

The configuration file `config.ini` is stored in same folder as your save files. To find the folder on your system simply open the game's settings menu and click 'View Save File'. The folder containing your `save.txt` and `config.ini` will open. You can edit these files using any plain-text editor (e.g. notepad).

By default the config will have only one rule: `skiplogo=0`, which can be changed to `skiplogo=1` to skip the logo animation when the game starts.

You can add additional config rules per the instructions in the various mods. For instance, adding `debug=1` will cause the mods to log  any errors to `harmony.log.txt` on your desktop, making reporting and fixing issues much easier.

Currently supported config.ini settings:

- `skiplogo=[1 | 0]`, `default=0`. Built into the game. Skips the splash screen logo upon game load.
- `debug=[1 | 0]`, `default=0`. If set to `1`, mods will log debug info and errors to the file `harmony.log.txt` on your Desktop.
- `automationdistance=[integer]`, `default=190`. Sets the max distance that automated situations will pull cards from.
- `gamespeed=[integer]`, `default=1`. A multiplier to increase the game speed by. For reference, the built-in fast-forward speed is 3x the regular speed. This multiplier affects both regular and fast-forward, so `gamespeed=2` will result in regular speed becoming 2x and fast-forward becoming 6x. 