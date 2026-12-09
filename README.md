# Toastie mods

Our mods for Toast Flipper.

The current builds are attached to [Releases](../../releases):

- **Attempt Log** 1.5.1: per-level attempts, clears, best, target, deaths and the best 20 replays, saved on this PC.
- **Dark Theme** 1.5.1: a dark theme for every menu, following the game's Dark mode setting.
- **Death Markers** 1.4.1: death hotspots, cause colours and a recap after every death.
- **Frame Stepper** 1.6.1: freeze the simulation and step it one frame at a time; runs that use it are unranked.
- **Hitbox Viewer** 1.5.1: see the collision boxes the game actually uses; boxes shown during a run make it unranked.
- **Personal Ghost** 1.5.1: race your own best run, saved on this PC.
- **Practice Mode** 1.4.1: full-level checkpoints, with no uploads or best times while practice is on.
- **Slow Motion** 1.5.1: slow the whole simulation down for practice, down to 25%.

Each release is tagged `<mod>@<version>` and carries the packed `.tfm` file.
Every mod carries all nine game languages, and its text follows the language
chosen in the game. The About page and the changelog are translated too. Use
Toastie 1.8.0 or newer.

## How to install one

1. Open [Releases](../../releases) and download the mod you want.
2. Put the file in the `mods` folder next to `Toastie.exe`.
3. Start the game from Toastie.

If you have the CLI, `toastie install my-mod.tfm` does step 2 for you.

You can also press **Add a file** on the Mods screen and pick a `.tfm` from
anywhere on your PC. Toastie checks it against the published list before saving
it, and a file that is not on the list says it is not officially tested before
it is saved.

To turn a mod off, open it in the Mods screen and press Disable. To remove it,
press Uninstall there, or delete the file from the `mods` folder.

Your game files are never changed. Starting Toast Flipper from Steam is still the
normal game.

## Something wrong with a mod?

[Open an issue](../../issues) and say which mod it is, what you did, and what
happened.

## Making your own

The [mod docs](https://toastieloader.github.io/docs/mod-api.html) explain how to
write one, and [the mods page](https://toastieloader.github.io/mods.html) lists
the builds we publish.

## Licence

Our mods are closed source, but free to use. See [LICENSE](LICENSE).
