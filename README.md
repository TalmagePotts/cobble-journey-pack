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
- **Out of room?** Sneak and use any PC (every Pokémon Center has one) to open your **Item Box**: your own storage with several pages, the same at every PC. Its bottom row turns the page, puts away everything in your bag (not your hotbar) and tidies the page.
- **Bigger backpack:** the Poké Marts sell backpack tier upgrades (Iron from 2 badges, then Gold, Diamond and Netherite). Fit them in order from the backpack's own screen. Shulker boxes are in every Mart from 3 badges.
- **Pockets full of cobblestone?** Sneak and talk to a Mart clerk to sell all your junk (cobblestone, dirt, bones, string...) in one go.
- **Legendary Pokémon:** type `/journey legends` to see which ones you can find, roughly where, and what's in the way (badges, or trainers guarding them). Walk up to its altar and it appears just for you. Catch it and it's yours; knock it out and it comes back the next day. Bring Ultra Balls!
- **Whirl Island:** ten trainers in a row up the island's path, with no healing in between. Lose one, or leave the island, and you start again from the first.
- **Where are your friends?** The bar at the top of the screen has a dot for each of them, in the direction they are. Look toward a dot to see their name and distance.
- **Hunting a Pokémon?** Type `/journey find pikachu` (any Pokémon): the routes and towns where it lives, how rare it is there, and which way to go.
- **Daily requests:** every town has a new request each day from one of its residents, with a good reward. Type `/journey requests` to see who's asking where.
- **Food in towns:** right-click a ripe crop in a town garden to pick it (it replants itself). Berry and Apricorn trees, sweet berries, and melons or pumpkins growing on their stems are free to pick too. You can put your sleeping bag or backpack down in town and pick it up again.
- **Training Dojo** (Stonepass, Cinderport, Frostpeak): leave up to two Pokémon with the Dojo Master. They train while you're away, even offline: about 1.5 levels an hour, never past your level cap, plus EVs in a stat you choose. You pay when you pick them up ($100 plus $100 a level).
- **People with something for you:** traders who swap a Pokémon for their nicknamed one, Sal's $500 Magikarp in Tidewater, a fossil from the Stonepass museum after your first badge, a Hitmonlee or Hitmonchan in Dustmesa, a Lapras from Captain Nils and a Togepi from Wisteria after their first favours. Pokédex aides (Stonepass, the Psychic town, Cinderport) reward you as you catch more kinds of Pokémon, up to a Master Ball. Move tutors (Voltcrest, the Psychic town, Frostpeak) teach moves no TM gives.
- **Items on the routes:** Poké Balls lying along the routes are items for you to pick up: walk onto one. Some are hidden and only sparkle when you're right next to them. Everyone gets their own.
- **Rematches:** sneak and talk to a route trainer you've beaten for a rematch, once a day: stronger, and they pay again. Once you're Champion, gym leaders take rematches with their full teams.
- **Trainer Card:** `/journey card` shows your badges, Pokédex, money and play time (`/journey card <name>` for a friend's). `/journey halloffame` lists the teams that beat the Champion.
- **Your lead Pokémon:** the one you pick with the arrow keys in the party bar goes out first in trainer and gym battles.
- **A move went missing after a TM?** With four moves already known, the new one goes to the spares: open the Pokémon's summary, go to **Moves**, click a move and pick it.

## Something went wrong?

- **"Mod mismatch" or "missing mods" when joining:** close Minecraft and start the instance again so the updater runs.
- **The updater window never appears:** check that the jar from step 3 is in the folder that contains `mods` and `options.txt`, and that the pre-launch command from step 5 is ticked and pasted exactly.
- **Want extras like Sodium (more FPS) or a recipe viewer?** Add them in Prism (**Edit**, then **Mods**, then **Download mods**). The updater leaves mods it doesn't know about alone.
