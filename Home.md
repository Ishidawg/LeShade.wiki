# LeShade wiki

LeShade is not that big and complex, so this is not that necesary, but I want to include this so important info don't get lost inside of the `REAMDE.md`. That means, redundant information.

[Click here](https://github.com/Ishidawg/LeShade/wiki/Compatibility) if you are looking for games compatibility list.

## Download and Installation
This is pretty simple, you have a couple of options bellow, just choose you favorite and install. You can download the **AppImage** or **Flatpak** version on the [release page](https://github.com/Ishidawg/LeShade/releases).

**AppImage Instructions:**
1. Select `LeShade-x86_64.AppImage` that you have downloaded
2. Right click > Properties > Permissions > **Check: Allow executing file as program** _(or likely)_
3. Done!

**Flatpak Instructions:**
1. Open the terminal
2. Go to the folder that you have downloaded LeShade in (default: `cd ~/Downloads`)
3. Execute in the terminal: `flatpak install ./LeShade-x86_64.flatpak`
4. Done!

### Arch Linux instructions:
The `leshade-git` package that always gets the latest commit and the `leshade-bin` that gets the latest release _(not commit)_.

**Leshade-bin:**
1. Open the terminal
2. `paru -S leshade-bin` or `yay -S leshade-bin`
3. Done!

**Leshade-git:**
1. Open the terminal
2. `paru -S leshade-git` or `yay -S leshade-git`
3. Done!

### Gentoo Linux instructions:
Available in [GURU](https://wiki.gentoo.org/wiki/Project:GURU).

**games-util/leshade:**
1. Open the terminal
2. Add the GURU repository as described in [Project:GURU/Information for End Users](https://wiki.gentoo.org/wiki/Project:GURU/Information_for_End_Users)
3. `emerge --ask games-util/leshade`
4. Done!

### Fedora instructions:
Build to _Fedora copr_ with the latest release of LeShade.

**Leshade:**
1. Open the terminal
2. ```sudo dnf copr enable ishidaw/leshade```
3. ```sudo dnf install leshade```
4. Done!

## Specific settings
**Direct3D 8.0 instructions:**
If you are installing ReShade on a game that uses Direct3D 8.0, you **must** add the environment variables on your game launcher *(Steam, Heroic Games Launcher, Lutris, Faugus Launcher)*. Here are two examples of how you can set those on Steam and Heroic.
<div align="center">
		<h3>Steam launch options</h3>
    <img alt="Steam launch options" src="https://i.imgur.com/HEq7U4X.png" width="800" />
</div>
<div align="center">
	<h3>Heroic launch options</h3>
    <img alt="Heroic games launcher" src="https://i.imgur.com/Ymj68nY.png" width="800" />
</div>

**Vulkan instructions:**
If you are installing ReShade on a game that uses Vulkan, you **must** add the environment variables on your game launcher *(Steam, Heroic Games Launcher, Lutris, Faugus Launcher)*. Here are two examples of how you can set those on Steam and Heroic.
<div align="center">
		<h3>Steam launch options</h3>
    <img alt="Steam launch options" src="https://i.imgur.com/MZE0a6k.png" width="800" />
</div>
<div align="center">
	<h3>Heroic launch options</h3>
    <img alt="Heroic games launcher" src="https://i.imgur.com/lJnpCPo.png" width="800" />
</div>