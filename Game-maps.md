# Game maps

### Generating game maps
Here we will use Dosbox and TED5 to generate some maps for Cub3d.


### Install
> DOSBox emulates an Intel x86 PC, complete with [sound](https://www.dosbox.com/wiki/Sound), [graphics](https://www.dosbox.com/wiki/Display), [mouse](https://www.dosbox.com/wiki/Input), [joystick](https://www.dosbox.com/wiki/Input), [modem](https://www.dosbox.com/wiki/Connectivity), etc., necessary for running many old MS-DOS [games](https://www.dosbox.com/wiki/GAMES) that simply cannot be run on modern PCs and operating systems

> TED5 (Tile Editor v5.0 (TED5)) is a 16-bit DOS game level editor written by [John Romero](https://keenwiki.shikadi.net/wiki/John_Romero). It was originally used for making levels for the Keen: Galaxy trilogy, Bio Menace and Rise of the Triad.

1. [wolf3d.net](https://beta.wolf3d.net/)
2. [dosbox](https://www.dosbox.com/)
    * to [enable dosbox](https://www.youtube.com/watch?v=SqCW6MrfjMw) look for it in your OS software manager
    *  in home press `CTRL + h` to see hiden files
    *  open ~/.dosbox/dosbox-0.74-3.conf or any other version
    *  add [`mount disk /path/to/TED5`: to mount map manager folder; `disk:`: to change to the mounted directory] at the end of file
3. [TED5](https://keenwiki.shikadi.net/wiki/TED5#Installing)
