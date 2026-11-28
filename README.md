# Cobble Journey modpack

Everything you need to join the Cobble Journey server. Set it up once in Prism Launcher, and it updates itself every time you start the game.

## Set it up (once, about 10 minutes)

1. **Install Prism Launcher** from <https://prismlauncher.org/download/>, then open it and sign in with your Microsoft account (**Accounts** in the top-right corner, then **Manage Accounts**, then **Add Microsoft**).
2. **Make an instance.** Click **Add Instance** (top left).
   - Name it `Cobble Journey`.
   - Pick Minecraft **1.21.1** in the version list.
   - Under **Mod loader**, choose **Fabric**, then pick loader version **0.20.1**.
   - Click **OK**.
3. **Download the updater.** Download `packwiz-installer-bootstrap.jar` from <https://github.com/packwiz/packwiz-installer-bootstrap/releases/latest>.
4. **Put it in the instance folder.**
   1. In Prism, right-click the `Cobble Journey` instance and choose **Folder**.
   2. Open the `minecraft` folder in the window that appears. If you don't see it, look for `.minecraft`.
   3. Move `packwiz-installer-bootstrap.jar` into that folder.
5. **Turn on auto-update.**
   1. Right-click the instance, then choose **Edit**, then **Settings**, then the **Custom commands** tab.
   2. Tick **Custom commands**.
   3. Paste this into **Pre-launch command**, exactly as shown:
      ```
      "$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/TalmagePotts/cobble-journey-pack/main/pack.toml
      ```
   4. Click **Close**.
6. **Start it.** Double-click the instance.
   - The first time, a small window downloads the mods. That takes a minute.
   - When Minecraft opens, go to **Multiplayer**, then **Add Server**, and enter the address you were given.

## Afterwards

Just start the instance. If the server has been updated, the small window appears for a few seconds and fetches the new mods before the game opens.

## Handy in game

- **Wear your backpack:** hold it and right-click to open it, then press **Equip Backpack**. You can also place it on the ground and right-click it. Press **B** to open it while you wear it.
- **Where are your friends?** The bar at the top of the screen has a dot for each of them, in the direction they are. Look toward a dot to see their name and distance.
- **Hunting a Pokémon?** Type `/journey find pikachu` (any Pokémon): the routes and towns where it lives, how rare it is there, and which way to go.
- **Daily requests:** every town has a new request each day from one of its residents, with a good reward. Type `/journey requests` to see who's asking where.
- **Your lead Pokémon:** the one you pick with the arrow keys in the party bar goes out first in trainer and gym battles.
- **A move went missing after a TM?** With four moves already known, the new one goes to the spares: open the Pokémon's summary, go to **Moves**, click a move and pick it.

## Something went wrong?

- **"Mod mismatch" or "missing mods" when joining:** close Minecraft and start the instance again so the updater runs.
- **The updater window never appears:** check that the jar from step 3 is in the folder that contains `mods` and `options.txt`, and that the pre-launch command from step 5 is ticked and pasted exactly.
- **Want extras like Sodium (more FPS) or a recipe viewer?** Add them in Prism (**Edit**, then **Mods**, then **Download mods**). The updater leaves mods it doesn't know about alone.
