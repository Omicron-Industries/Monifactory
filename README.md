<p align="center"><img src="https://github.com/Omicron-Industries/Monifactory/assets/70342772/4ac1d5e7-0610-4f44-bfed-b3b2022eecc0" height="250" alt="Logo"></p>
<h1 align="center">Monifactory</h1>
<p align="center"><b><i>A Remaster and Port of <a href="https://github.com/Nomi-CEu/Nomi-CEu"> Nomifactory CEu</a>, using <a href="https://github.com/GregTechCEu/GregTech-Modern"> GregTech CEu Modern</a> and other mods</i></b></p>
<h1 align="center">
    <a href="https://github.com/Omicron-Industries/Monifactory/blob/main/LICENSE.md"><img src="https://img.shields.io/github/license/Nomi-CEu/Nomi-CEu?style=for-the-badge&logo=github" alt="License"></a>
    <img src="https://img.shields.io/github/actions/workflow/status/Omicron-Industries/Monifactory/build_pr.yml?branch=main&style=for-the-badge&label=Dev%20Build" alt="GitHub Actions Workflow Status">
    <!-- <a href="https://discord.gg/4jch9Rs2Cq"><img src="https://img.shields.io/discord/927050775073534012?style=for-the-badge&logo=discord&color=5865F2&labelColor=grey&label=+" alt="Discord"></a> -->
    <br>
    <a href="https://www.curseforge.com/minecraft/modpacks/Monifactory"><img src="https://cf.way2muchnoise.eu/monifactory.svg?badge_style=for_the_badge" alt="CurseForge"></a>
    <a href="https://www.curseforge.com/minecraft/modpacks/Monifactory"><img src="https://cf.way2muchnoise.eu/versions/For%20MC_Monifactory_all.svg?badge_style=for_the_badge" alt="MC Versions"></a>
    <a href="https://github.com/Omicron-Industries/Monifactory/releases"><img src="https://img.shields.io/github/downloads/Omicron-Industries/Monifactory/total?style=for-the-badge&labelColor=grey&logo=github&label=+" alt="GitHub Downloads"></a>
</h1>

## Features
- [Plenty of changes throughout the entire pack, from new multiblocks, to new mods, to new progression](CHANGELOG.md)
- A complete overhaul of UV+ progression from Nomifactory CEu
- Draconic Evolution and Avaritia have been replaced with new mechanics involving Sculk
- A new, Expert difficulty mode for returning Nomi CEu Hard Mode players
- A retexturing of everything to fit the modern style
- Optional compatibility with various mods, such as Create or XNet

## Credits
- Original pack by [Exaxxion](https://github.com/Exaxxion).
- Nomifactory CEu pack by [Tracer4b](https://github.com/tracer4b).
- README.md adapted from [GregTech CEu](https://github.com/GregTechCEu/GregTech).
- Meowni (mascot) by [Mutso](https://bsky.app/profile/did:plc:pgazjc76vpn6mr7rldk56ugq).
- Certain new quests from [GregTech Community Pack](https://github.com/GregTechCEu/GregTech-Community-Pack).
- Unique multi code for the Creative Multiblocks from [CosmicCore](https://github.com/Frontiers-PackForge/CosmicCore), with Ghosti's gracious permission.
- Coremod (Moni Labs) by [NegaNote](https://github.com/NegaNote), with help from other contributors, especially [Withers](https://github.com/WithersChat) and [Raine](https://github.com/AE2-Enthusiast).
- Blood texture from [Tinkers' Construct](https://www.curseforge.com/minecraft/mc-mods/tinkers-construct)

Thank you!

## Hard/Expert Mode
Is Monifactory not Greggy enough for you? Or do you simply want a challenge? Try Hard Mode (or even Expert Mode, if you're not faint of heart!)

Highlights include:

- Forced Peaceful Mode
- The Steam Age
- No Hostile Neural Networks for easy infinite resources
- Monicoins can't be spent
- Harder processing lines for Platinum and Naquadah
- More focus on GregTech Power Generation

Expert Mode is a modifier for Hard Mode, and takes things a step further by:

- Disabling RF -> EU conversion, making GT power generation required
- LaserIO is disabled
- GT5u-style machine explosions
- Various other nerfs

## Installation:

### Hard/Expert Mode Installation:
You can switch pack modes **in the main menu**, just click the text that shows your pack mode, select the pack you want, click yes, and then restart your game!

If you want to switch the pack mode on a dedicated server, follow these instructions.
  - Open Command Prompt and type in this:
    ```
    java -jar <SERVER DIR>\mods\monilabs-*.jar <MODE>
    ```
  - You'll need to replace `<SERVER DIR>` with the path to your server, i.e. the folder which contains the `mods` folder inside of it. E.g. ``C:\MonilabsServer`` or ``/var/opt/moniserver/``. Keep in mind these are most likely **not** be the path of your Monifactory server, open your preferred shell/command interface, find your folder in explorer, and copy the path from the address bar at the top.
  - `<MODE>` is the name of the mode you want to switch to, one of: normal, hard, expert.

### Addon Mods (AKA Optional Compats)
To spice up your Monifactory experience, you can add any of the following mods to your ``minecraft/mods`` folder for their recipes and config files to be automatically altered for compatibility with Monifactory progression.
1. [Create](https://www.curseforge.com/minecraft/mc-mods/create)
    1a. [Create: Steam and Rails](https://www.curseforge.com/minecraft/mc-mods/create-steam-n-rails)
    1b. [Create Deco](https://www.curseforge.com/minecraft/mc-mods/create-deco)
2. [ComputerCraft: Tweaked](https://modrinth.com/mod/cc-tweaked)
    2a. [Advanced Peripherals](https://www.curseforge.com/minecraft/mc-mods/advanced-peripherals)
3. [Tempad](https://www.curseforge.com/minecraft/mc-mods/tempad)
4. [XNet](https://www.curseforge.com/minecraft/mc-mods/xnet)
5. [Flux Networks](https://www.curseforge.com/minecraft/mc-mods/flux-networks)
6. [Modular Routers](https://www.curseforge.com/minecraft/mc-mods/modular-routers)
7. [Compact Machines](https://www.curseforge.com/minecraft/mc-mods/compact-machines)
8. [Architect's Palette](https://www.curseforge.com/minecraft/mc-mods/architects-palette)
9. [Integrated Dynamics](https://www.curseforge.com/minecraft/mc-mods/integrated-dynamics) and [Integrated Tunnels](https://www.curseforge.com/minecraft/mc-mods/integrated-tunnels) (Needs both installed)
10. [Advanced AE](https://www.curseforge.com/minecraft/mc-mods/advancedae) (When installing, make sure to uncheck AE2 itself, as AE2 is already in MoniLabs!)

### Dedicated Server Installation:
1. Download a server.zip file from the releases page.
2. Download the ``47.4.13`` forge installer from [here](https://files.minecraftforge.net/net/minecraftforge/forge/index_1.20.1.html).
3. Create a folder for the server (``mkdir MonifactoryServer``, name doesn't matter)
4. Move the server.zip and forge installer into your server directory. The rest of the guide assumes your current directory is the server directory.
5. Run the forge installer and install the forge server, this can be done with the command ``java -jar TheForgeInstallerName.jar --installServer``
6. ``unzip server.zip``
7. If you have already or will install ProjectRed Illumination as an optional dependency for clients, you must remember to manually copy the mod ``ProjectRed-VERSION-illumination.jar`` from your client mods folder to the server mods folder to avoid crashes. Note: GTMolDraw is purely client side and thus does not need to be copied as well.
8. On Monifactory versions 0.12.X and older, move the contents of the overrides folder (from server.zip) into the server directory, this can be done with the command ``mv overrides/* .``
9. Use ``./run.sh`` to generate the eula.txt and accept it.
10. Add `enforce-secure-profile=false` to the server.properties file. You may also change the port if necessary.
11. Run ``./run.sh`` again to start the server.

To upgrade an existing Monifactory server, see [FAQ.md](FAQ.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

The AGENTS.md file is included specifically as a method of harm-reduction to make sure people see the AI policy. Please do not use AI if you can help it.

## Frequently Asked Questions

See [FAQ.md](FAQ.md)

## Known Issues

See [KNOWN-ISSUES.md](KNOWN-ISSUES.md)
