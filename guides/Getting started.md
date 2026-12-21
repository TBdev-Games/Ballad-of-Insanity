# Ballad of Insanity
Windows x64 • v1.0.0

Ballad of Insanity connects Circle of the Moon, Harmony of Dissonance and Aria of Sorrow through the Crossroads. Bring your own supported European games. This is an unofficial mod.

## Install

Setup uses the installed [Microsoft Visual C++ x64 runtime](https://aka.ms/vs/17/release/vc_redist.x64.exe). Install the runtime from Microsoft if it is missing.

1. Open **Setup.exe**.
2. Choose one source.
   - **Steam** — In your Library, right-click Castlevania Advance Collection and choose Manage → Browse local files. Select the **Castlevania Advance Collection** folder. Setup reads the EU games and applies **Castlevania Advance Collection - Restored Audio** (v1.0.0) by **DeadSkullzJr** to local copies.
   - **Three European GBA ROMs** — Scan one folder or choose the three unzipped European revision 0 backups individually, each 8 MiB with a .gba or .bin extension. Names do not matter. Patched files and individual Steam extracts are unsupported.
3. Choose a separate writable destination. Review the paths and install. Leave Setup open while it compiles each game. Setup normally needs internet access for the compiler and, for Steam, the audio patches.
4. Open **Play Ballad.exe** in the destination folder. Choose Play and select one of six slots.

## Offline setup

Choose Offline setup and Download all to collect Setup.exe and both downloads on a connected computer. Keep the original archives beside **Setup.exe**. Setup verifies their hashes. Both installation methods need [w64devkit-x64-2.12.0.7z.exe](https://github.com/skeeto/w64devkit/releases/tag/v2.12.0). Steam also needs [Castlevania Advance Collection - Restored Audio (v1.0.0).7z](https://mega.nz/folder/gRgTQSaD#ZOHtgMaveITo_f2o_WtC9Q). Keep the filenames unchanged.

## Campaigns and saves

Each slot holds one campaign. Continue resumes the last saved checkpoint. Choose **Start normal game** or open **Randomizer** to generate or import a seed. Use an empty slot for a new campaign. Deleting a slot also deletes its backups.

See [Controls](Controls.md) and [Randomizer](Randomizer.md) for details. In Shuffle groups, categories with the same number mix together. Off keeps a category out of the shuffle. Copy the full seed code to share settings and placements. Use the same build to reproduce a seed. A pickup may belong to a hero in another game. Check the Journal for ownership.

Use **Crossroads Sigil** in your inventory to save and return. You can also use a save point or walk through the gate. If saving fails, keep playing and retry before quitting.

Before updating, close Ballad and copy the entire **Ballad Saves** folder somewhere safe. Point Setup at your existing installation to keep using its saves. A different destination has its own saves. Avoid running two copies against the same folder.

## Troubleshooting

- Missing games — check region, revision and file size. For Steam, select Castlevania Advance Collection in your Steam library folder.
- Download failure — follow Setup’s instructions for placing the exact required archive beside Setup.exe. Do not unpack or rename that archive.
- Build failure — keep the destination’s .ballad-build.log and note the setup step and source type. Do not send game files.
- Campaign error — note the build, slot, mode, seed if applicable and last action. Preserve the save folder before retrying.

Setup generates the Crossroads spirit from your own Harmony of Dissonance game during installation.

Setup tracks eight installation stages in one window. The compiler is unpacked silently with Windows tar.exe. The progress bar counts stages and compiled files, so it does not estimate time remaining.

## Launcher and updates
Press Play to open the slot menu. Hold Shift while opening Play Ballad.exe to override Skip launcher. Under Settings > Advanced settings > System you can change the launcher and startup update checks. Checks contact GitHub for public stable releases. Play works offline. Downloads require confirmation.

Close the game before you install an update. Select your existing installation and tick Keep previous version if you want to restore it later. Back up Ballad Saves separately. Restoring a build does not roll back save data. To repair, open Setup.exe, choose the original game source and the same destination. For Steam, add Play Ballad.exe as a non-Steam game.

## Crossroads Sigil

Open the hero's menu with Start. Choose **Item Use** in Aria, **Item → Use** in Circle, or **Item** in Harmony. Select **Crossroads Sigil** at the top of the list, press A and confirm **Use Sigil**. The Sigil stays in your inventory. The game saves your purchases and progress at the Crossroads. The next time you enter that castle, you start at its gate. Juste returns to the same castle side. The other heroes keep their positions.

All three heroes have unlimited uses. Leave boss rooms and finish scripted events before using it. **Discard progress** rolls the whole campaign back to the last save.

## Steam library

Exit Steam. Choose **Add to Steam** at the end of Setup or in the launcher. Check the account folder number and choose **Add to library**. Reopen Steam. The shortcut launches Play Ballad.exe. Existing shortcuts and custom art are preserved. Setup backs up an existing shortcut list beside shortcuts.vdf before editing. Manual instructions are available on the same screen.
