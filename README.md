![Gridiron Gamecast](images/banner.jpg)

# Gridiron Gamecast

**College football play-calling for the Steam Deck, shown like a TV broadcast.**

Pick two Big 12 teams, call the plays and the defenses, aim your throws, and watch each play unfold in a
3D stadium with 22 players, broadcast graphics, a roaring crowd and a drumline. You're the coach: guess
the other side's call and your offense breaks a big one. Guess wrong and you're punting.

### [⬇ Download for Steam Deck](https://github.com/chaserpalmer/gridiron-gamecast/releases/latest/download/Gridiron-Gamecast-SteamDeck.tar.gz)

Free. About 35 MB. Runs on the Steam Deck (and other 64-bit Linux PCs). It isn't on the Steam store: you
install it yourself in about five minutes, below.

![Calling a play](images/play-cards.jpg)

## What's in it

- **All 16 Big 12 teams**, rated from their real 2026 seasons, with a team book telling each season's story.
- **Call every play**: runs, screens, short and deep passes, play-action, punts and field goals, and five
  defenses. Plus **trick plays** (flea flicker, reverse, halfback pass, fake punt, fake field goal) that
  work best the first time.
- **Aim your passes**: pick a receiver and a bullet, touch or lob throw, and watch the catch chance change.
  Or let the quarterback throw it.
- **A full game** (about 15 to 20 minutes) or **the Final Drive** (2:00 left, down by 4, about 5 minutes).
- **Rookie or Pro rules**, and a computer coach that learns your habits on Medium and Hard.
- **Two players, no peeking**: with two controllers, each player calls on their own, and nothing on the
  screen shows the call until the snap.

![Aiming a pass](images/throw.jpg)

## Install it on your Steam Deck

1. **Switch to Desktop Mode**: hold the power button, then choose *Switch to Desktop*.
2. **Download the game**: open a web browser (Firefox or Chrome, from the app menu), come to this page and
   click **Download for Steam Deck** above. It lands in your *Downloads* folder.
3. **Unpack it**: open the file manager (the folder icon in the taskbar), go to *Downloads*, right-click
   `Gridiron-Gamecast-SteamDeck.tar.gz` and choose *Extract → Extract archive here*. A *Gridiron* folder
   appears.
4. **Install**: open the *Gridiron* folder and double-click `install.sh`. If it asks what to do, choose
   **Execute** (not *Open*).
5. **Add it to Steam**: when it asks *Add it to your Steam library now?*, say **Yes**.
6. **Play**: go back to Gaming Mode (the *Return to Gaming Mode* icon on the desktop). The game is in your
   library under **Non-Steam**.

Everything installs in your home folder (`~/Games/Gridiron`). Nothing in SteamOS is changed, and system
updates leave it alone.

<details>
<summary>If something doesn't work</summary>

- **Double-clicking `install.sh` does nothing**: open *Konsole* (app menu → System → Konsole) and type
  `sh ~/Downloads/Gridiron/install.sh`
- **The game isn't in Steam**: in Desktop Mode, open Steam, choose *Games → Add a Non-Steam Game to My
  Library…*, tick *Gridiron Gamecast* and click *Add Selected Programs*.
- **Library artwork**: in Steam, right-click the game → *Manage → Set custom artwork*, using the pictures
  in `~/Games/Gridiron/art` (the README there says which is which).
- **Controls feel wrong**: use Steam's default *Gamepad* controller layout for the game.
</details>

**Updating**: download the new version and do steps 1 to 4 again; your Steam shortcut keeps working.
**Removing**: delete the folder `~/Games/Gridiron` and remove the game in Steam.

## Controls

| Where | What to press |
|---|---|
| Menus | D-pad or left stick to move, **A** to pick, **B** to go back |
| Calling a play | Each card shows its button (**A B X Y LB RB RT**): press it to call that play |
| The plays written under the cards | Hold **LT** and press the same button (trick plays, fakes, the field goal) |
| Anytime | **START** opens the menu, **SELECT** calls a timeout |
| Throwing | Left stick aims, **LB / RB** switch receivers, **X** changes the throw, **A** or **RT** throws, **B** lets the QB throw |
| Touchscreen | Tap a card, a choice, or a receiver |

**Two players**: set *PLAYERS* to 2 on the title screen and connect a second controller. The first
controller is player 1, the home team. With one controller, pass it: the offense calls first.

![Two players: one row each, nothing lit](images/two-players.jpg)

![Picking teams](images/team-select.jpg)

## Credits

- Sounds: real recordings released to the public domain (CC0), from Freesound and Kenney; every one is
  credited in `CREDITS.md` inside the download.
- Font: Archivo, under the SIL Open Font License.
- Made with the [Godot Engine](https://godotengine.org) (MIT license). The license notices for Godot,
  its libraries and the font are in the `LICENSES` folder inside the download.

Team names and colors are used only to identify the schools; there are no official logos, and this game
is not affiliated with or endorsed by the Big 12 Conference or any university. The game is free to download
and play; please don't sell or repackage it.
