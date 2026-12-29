# Marea changelog

## 2.0.1

**Studio overhaul, Creatures, My outfits, SG2 Share, duplicate vehicles and the Marshall APC turret.** This update brings back the missing Marea 0.9 Studio features, adds full hex/hash search and Save Garage SG2 codes, fixes early-story save edge cases and adds live 3D weaponized turret previews in the Garage.

### Studio

- **Full clothing catalog & Designs:** Shop, Trials and all 24,000+ Mission & NPC pieces are visible by default, grouped into Designs with inline variant and wear-state pickers, Grid / List view toggle, a merged **NPC outfits** toggle, an expandable category bar and head-to-toe sorting.
- **Chains, Masks, Badges, Beards & Creatures:** Dedicated **Chains** (570+ chains and pendants, including 3 experimental archive chains), **Masks** and **Badges** categories, Jason's 36 barber beards and all 72 3D Creature presets plus the 5-slot creature mixer.
- **My outfits & Community carry-over:** Local saved outfits are back across all saves using stable 32-bit game hashes (auto-remapping retired 0.9 IDs and flagging slots that exceed the game's 23-entry NPC draw cache). Carry individual pieces or full outfits between Community and your own slots.
- **Unified Share hub:** Replace **Import XML** with **Share** for Save Garage **SG2 codes** (import/export), **XML** outfit import/export and **Community** publishing.
- **Full hex search & 1-click hash copying:** Search any item by `0x` hex, decimal, wear state or `#ID` (accepting `O` for `0` and allowing unlisted 32-bit custom hex items), copy any single hash or an entire outfit's hashes with one click, and view clean non-overlapping status notices in the footer.

### Garage

- **Multiple versions of the same vehicle:** Add multiple copies or trims of the same car model (for example a Standard Granger alongside Police, Sheriff or Unmarked Grangers), each with its own GUID, save key, serial and plate.
- **Vapid Marshall · APC Missiles & rockets (experimental):** New monster truck build fitted with the APC rear missiles & rockets turret (`0x7D49571E`) in the truck bed.
- **Live 3D turret previews:** Mounted turrets now render in the 3D Garage bay for the Marshall turret, APC, Patriot, Brigade and Buzzard weaponized builds.
- **Cleaner vehicle browser:** Inline version pickers in **Garage → Add a vehicle**.

### Saves & quality of life

- **Local SARC export & Chives folders:** Export a decrypted `SARC` copy directly from the editor footer without sending to PS5, and open Chives decrypted `sdimg_SAVEDATASARCxxxx` folders directly.
- **Early-story save fixes:** Fixed saving after clearing **Worn now**, replacing your only owned street vehicle in one save, restricting **Full fuel** to owned vehicles and showing clearer early-story Buckme bank limits.
- **Tactile UI click sounds** (with mute toggle in the titlebar) and tuned **Potato mode** visuals.

### Good to know

- **Keep your own backup** and test experimental builds (such as the Marshall APC turret and archive chains) on a spare save first.
- **Trophies are permanent.** Loading a save with edited progress can unlock them.

## 2.0.0

**Introducing Marea Neo.** Marea is rebuilt from the ground up: a new design, live 3D in every workspace, and a download of 57 MB instead of 314 MB.

![A police Coquette D10 under the Marea neon sign in the new Garage](https://raw.githubusercontent.com/Offset32/Marea/main/assets/neo/garage.webp)

### Garage

- **A real garage.** Your cars roll in under the neon sign, and paint, liveries, wheels and parts show on the car as you pick them.
- **More to choose.** 89 paint finishes, wheels in 3D, custom license plates and more than 800 vehicle versions.
- **Full fuel** for every vehicle with one button.

### Studio

![Lucia in a leather jacket, with her outfit slots on the left and clothes on the right](https://raw.githubusercontent.com/Offset32/Marea/main/assets/neo/studio.webp)

- **Drag and drop.** Drag clothes onto the figure, or take a piece off with one click. All ten outfits sit beside the figure.
- **The Salon.** Hair, make-up, nails and tattoos in 3D, including those of NPCs.
- **Peds.** Play as one of more than 2,400 characters from the game, or wear their clothes.
- **Hashes.** Show, copy and search the game's own item IDs.

### Armory

![A gold Girardi ES9 with its special versions](https://raw.githubusercontent.com/Offset32/Marea/main/assets/neo/versions.webp)

- **Special versions side by side,** with parts, finishes, camouflage and ammo one click away.
- **Experimental:** put your own parts and finishes on a special version.

### Unlocks and Community

- **Everything on one screen:** collectibles, challenges, the map, shop clothing, pockets and phone cases.
- **Try shared builds together.** See a shared outfit next to a shared car, then add either one to your save.

![A shared outfit and a shared car together in Community](https://raw.githubusercontent.com/Offset32/Marea/main/assets/neo/community.webp)

### Updating from 0.9

- Choose **Updates** in Marea. Your backups in **Marea files** stay where they are.
- Your old version is kept next to the new one, as `Marea.exe.v0.9.6.bak`. To go back, rename it to `Marea.exe`.
- Marea Neo needs **Microsoft Edge WebView2**, which is part of Windows 11 and most Windows 10 PCs.

### Not in Neo yet

- Creatures.
- Outfits you saved inside Marea 0.9. They stay on your PC, but Neo doesn't show them. Outfits in your game save are there.
- Separate beards, the mask wheel, the car radio and vehicle XML files.

Need one of these today? Keep a copy of [0.9.6](https://github.com/Offset32/Marea/releases/tag/v0.9.6).

### Good to know

- **Keep your own backup** and try changes on a spare save first. Not every option has been checked in the game on a PS5.
- **Trophies are permanent.** Loading a save with edited progress can unlock them.

## 0.9.6

**Uniforms, weapon versions and an unmarked SUV.** There are 50 new task force, military and police outfits. You can now choose which version of a weapon you add, and two builds by TheThunderkid are in.

![Jason in LTF raid gear with helmet and vest, next to the list of LTF outfits](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/forces.webp)

### 50 new uniforms

- **LTF:** 11 outfits, from full raid gear with helmet and vest to a plain agent look.
- **Tactical teams:** 12 outfits for the police of Capri, Vice-Dale and the counties of Kelly, Leonard, Lummox and Mariana.
- **Coast Guard and Navy:** 16 outfits, including boat crews, pilots, combat gear and the Navy dress uniform.
- **Police pilots, private security and Army** make up the other 11.
- **For both characters:** 44 outfits for Jason and 6 for Lucia.
- **Easy to find:** open **Wardrobe → Outfits → Forces**. The older SWAT, police and army outfits are there too.

![Jason in the Navy dress uniform](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/navy.webp)

### Choose your weapon version

![Add weapons with the versions menu of the Hillinger M306 TMR open: the base version can be added, the Black Eagle Import is owned](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/weapon-versions.webp)

- **Fixed:** if you only owned a special version, such as the **Black Eagle Import M306 TMR**, Marea said you already had the base weapon and you could not add it. Now you can.
- **A versions menu:** in **Armory → Add weapons**, weapons with special versions have a small menu. Add the base version, a special one or both.
- **One gun, all its versions:** a new version is added to the gun you have. You keep the others and switch between them under **Finishes**.
- **Search by version:** type “black eagle” and you find the weapons that have it.

Special versions need the **Experimental** switch.

### By TheThunderkid

![The Vapid Montagne in Add vehicle with the new Unmarked SUV version](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/unmarked-suv.webp)

- **Unmarked SUV:** a new version of the Vapid Montagne with 149 parts. Find it in **Garage → Add vehicle**.
- **Vicki, Biker:** Vicki in a biker jacket and dress pants, for Lucia. Find it in **Unlocks → Ped models** and search for “thunderkid”. Two small pieces of the original could not be included.

### Good to know

- **Not tested on a PS5 yet:** the new outfits, weapon versions and both builds passed our checks on a PC. Please tell us on [Discord](https://discord.gg/mhE7ta8Wx8) what you see in the game, and keep a separate backup.
- **Switch on Experimental** for the new outfits and for Vicki.
- **No 3D preview yet** for the Unmarked SUV and Vicki, Biker.

## 0.9.5

**The big Wardrobe update.** Lucia and Jason have new 3D figures that move, with real hair, light and shadow. More than 2,300 pieces now show their own print, 183 clothes are new, and almost everything has a name you can search for. Outfits are also saved more reliably, and Marea looks harder for your PS5.

![Lucia in the new Wardrobe with a Vice City tank top: her outfit on the left, all clothes on the right](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/wardrobe-lucia.webp)

### New Lucia and Jason

- **New 3D figures:** smooth, detailed bodies without visible seams.
- **They move like in the game:** put on a shirt, trousers, shoes or a hat and the figure plays the clothing shop animation that goes with it.
- **Light and shadow:** new studio lighting, so clothes and faces look less flat. The Garage and Armory have it too.
- **Hair with its real colors:** every hair color now comes from the game, and both start with brown hair. Long hair and pendants move a little.
- **Hair and headwear fit together:** hair stays under hats, hoods and masks and off your glasses. Chains lie on top of shirts, not through them.
- **Fixed:** the brown patches on Lucia’s temples, and the bare spot above the forehead on four of her hairstyles, such as **High Loose Bun & Wavy Framing**.

![Lucia’s loose bun up close in the 3D Wardrobe](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/hair.webp)

### Prints on your clothes

![The back of a biker vest with a large patch, shown on Jason in 3D](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/prints.webp)

- **What you pick is what you see:** more than 2,300 printed pieces from NPCs and missions now show their real print, both on the figure and on their card. Think of jerseys, band shirts, biker vests and caps.
- **Shop clothes repaired:** some shop clothes showed only half of their pattern in 3D. That is fixed.
- **Football helmets** now have their own 3D shape.

### More clothes, and easy to find

![Jason in an Adorn cross top and skeleton gloves, with a search for jerseys](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/wardrobe-jason.webp)

- **183 new printed clothes**, marked **Trial**.
- **Police patches, badges, medical dressings and story clothes** you could not pick before.
- **Real names:** more than 2,000 pieces are now named after their print or shape. Search for “chrome jeans”, “skeleton gloves” or “football helmet” and you find them.
- **Special pieces:** a new filter that shows only the unusual items.
- **Smarter search:** if a piece belongs to the other character, Marea says so and takes you there. Searching by hash works too, also when you type the letter O instead of a zero.

### Your outfit on one screen

- **The one-screen Wardrobe is back**, and it is the default again: your outfit on the left, the figure in the middle, all clothes on the right.
- **Three layouts:** choose one screen, large 3D or a list with the icons at the top. Marea remembers your choice.
- **Empty outfit** and **Empty all** clear your outfits so you can build new ones. You can undo it.
- **Potato mode:** one button turns off lights, shadows and movement in every 3D view, for slower PCs.

### Outfits that stay complete

We looked closely at reports of clothes that went missing in the game, most often on Jason.

- **Missing pieces after loading:** Marea now stores NPC pieces in a way that should also survive the first load after you start the game.
- **NPC looks and outfits together:** outfit pieces were sometimes left out when a character also wore a full NPC look. They now get their place, and Marea tells you when there is no room left.
- **Prints are checked:** we compared every printed piece in a saved file with the game’s own data. If another tool left out a print, changing that character’s outfits in Marea adds it.
- **Items for both characters in one save** no longer get the same number.
- **Already have an outfit with missing clothes?** Open the save in 0.9.5, save it again and send it to your PS5.

### Finding your PS5

- **A better search:** Marea calls several times, checks your whole home network and remembers where your PS5 was.
- **Up-to-date details:** the address and system version of your PS5 are refreshed while Marea waits. An old address could stop a transfer before.
- **Marea says what is in the way:** if the PS5 does not show up, you see the likely reason, such as a firewall, a VPN or a different network.
- **A better log file:** `marea-log.txt` now covers pairing, the network, your changes and the whole transfer. Names, addresses, account numbers and keys are left out. If you ask for help, send us this file.

### Good to know

- **Not tested on a PS5 yet:** the outfit fixes, the new clothes and the new PS5 search passed our checks on a PC. Please tell us on [Discord](https://discord.gg/mhE7ta8Wx8) what you see in the game, and keep a separate backup.
- **Room for NPC pieces:** the game has 23 places per character for these pieces, and about 11 are safe while you play. Don’t fill every outfit with them.
- **3D is a guide.** Colors and fit can differ a little from the game. About 30 color and print combinations still have no visible print in 3D.
- **First view:** Marea downloads a 3D piece the first time you look at it and then keeps it on your PC.

## 0.9.4

**The biggest update to how Marea looks and works so far.** Garage, Armory and Wardrobe now open in 3D, with a clean list next to it. Every weapon can be viewed from all sides, there are 101 more car builds and liveries, and sending to your PS5 is more reliable.

![The new Garage: your vehicles on the left, the selected car in 3D](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/garage-list.webp)

### A new layout

- **3D first:** open Garage, Armory or Wardrobe and you see your car, weapon or outfit right away, with your own list beside it.
- **Room to work:** buttons such as **Paint & parts**, **Finishes** and **Clothes** open a full view with only what you need. Close it with **X** or **Esc** and you are back at your list.
- **The same everywhere:** all three sections work the same way. Learn one and you know them all.
- **Prefer the old way?** Switch to **List** or **Photo** at the top.

### Armory in 3D

![A gold Duke 1922 with a suppressor in the new 3D Armory](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/armory.webp)

- **118 weapons in 3D:** turn them, zoom in and see parts, finishes, camos and gold before you save.
- **Browse every weapon:** look at any weapon in the game and try its finishes, without changing your save.
- **Cleaner ammo screen:** the ammo your weapons use comes first, with a bar that shows how full it is.

### Garage

- **101 more builds and liveries** on 63 vehicles, from tuned street cars to vans with full livery. Two are film tributes on the Penumbra FF, in orange and in lime.
- **7 boats you can now add:** Dibnah, CB69, Predator L20S, Torlan, Azure, Tao and Rhode. That makes 262 vehicles.
- **Simpler Add vehicle:** a calmer screen with less in the way.
- **Browse every model:** view any vehicle in 3D and try paint and builds, without changing your save.

### Wardrobe

![Lucia in the new Wardrobe, with what she wears on the left and all clothes on the right](https://raw.githubusercontent.com/Offset32/Marea/main/assets/readme/clothes.webp)

- **Clothes and pieces in one view:** what your character wears is on the left, everything you can add is on the right. No more switching back and forth.
- **Drag clothes off:** click a piece on the figure and drag it away to take it off, or press **Delete**.
- **Hair & tattoos** have their own view, one click away.

### Clear messages

- **Everything that needs attention in one place:** warnings and errors now sit behind one icon. Each one says what is wrong and what to do, and takes you to the right screen.
- **Log file:** Marea now keeps `marea-log.txt` in **Marea files**. It shows where opening, saving or sending went wrong. Your name, addresses, account numbers and keys are left out. If you ask for help, send us this file: **Show log file** opens it for you.

### Sending to your PS5

- **Fewer failed transfers:** Marea asks GarlicSaves for the transfer key faster and tries again on its own when the service is briefly busy.
- **Error NW-102254-4 explained:** Marea now tells you why your PS5 stopped and what to do next.
- **Limited accounts:** when GarlicSaves limits your account, Marea says so and waits, instead of using up more tries.

### Good to know

- **GarlicSaves limits some free accounts at the moment.** Marea cannot lift that. If you see this message, wait at least 30 minutes and then try once. Your edited save stays safe on your PC.
- **Still on 0.9.1 or older?** Please update. Those versions save through our server, which can fail with error 503 on heavy saves. Since 0.9.2 Marea edits on your own PC.
- **3D views are a guide.** Colors, parts and fit can differ a little from the game.
- The new builds, boats and the changes to sending passed our checks, but have not been tested on a PS5 yet. Keep a separate backup before editing.

## 0.9.3

This update fixes two reports from players: large inventories that Marea called damaged, and PS5 saves from other regions that it refused.

### Large inventories

- **No more “inventory doesn't add up” for a full inventory:** a save with more than 5,470 items lost its garage, clothing and outfit edits, even when nothing was wrong with it. You can now edit everything already in it.
- **Save anyway works:** it now lets you add clothes above 5,470 items, up to 9,000. More than 5,470 items has not been tested in the game, so keep a backup.
- **New vehicles and weapons** still need free room. Remove some items first.

### Saves from every region

- **Japan, Australia and New Zealand:** PS5 saves from these versions of the game now open. Before, Marea said they were from another game.
- If Marea still refuses a save, the message now shows its game ID. Please send us that ID.

### Good to know

- The Japanese version was checked with test files, not yet with a player's own save.

## 0.9.2

Marea now edits your saves on your own PC. Before, every save went through our server.

### Saves

- **SARC files work offline:** open, edit and save a decrypted file without internet, an account or a daily limit. The file never leaves your PC.
- **PS5 saves:** GarlicSaves still unlocks your save and locks it again. Everything in between now happens in Marea, so a problem with our server can no longer stop you from editing.
- **No more expired sessions:** leave a save open as long as you like.
- **Faster:** most saves open and save in less than a second.

### Also on your PC now

- Item lists and item IDs.
- XML import and export with game hashes.

### Fixed

- Drop a SARC file on the Marea icon to open it. Before, Marea started without your save.

### Good to know

- Community, updates and 3D models you haven't viewed yet still need internet.
- This version passed checks on many saves, but not yet a full round trip to a PS5. Keep a separate backup before editing.

## 0.9.1

This update fixes the Wardrobe search and helps the outfit you wear stay complete while you play.

### Wardrobe search

- **Searching for a type of clothing now finds that type:** “belt” shows belts and belt gear. Before, it also showed glasses, gloves and shoes, because Marea searched the names of outfits and NPCs the pieces came from.
- **Whole words count:** “bag” no longer finds strappy sandals, “ring” no longer finds ringer tees and “boots” no longer finds bootcut jeans.

### NPC outfits

- **Clothes that vanish while you play:** when you take off a hat, glasses, a mask or headphones, the game can overwrite the data of another NPC piece. Marea now keeps the NPC pieces you wear away from the places where that happens.
- **NPC counter:** it now turns orange above 12 pieces. The limit is still 23, but above 12 some pieces can be overwritten while you play.

### Good to know

- Switch or edit an outfit in Marea and save once to get this protection.
- For the best result, use one full NPC outfit per character. Outfits you don’t wear can still lose pieces above 12.
- Is a piece missing? Open the save in Marea, change anything and save again. This works as long as the counter is at 23 or lower.
- The outfit fix passed checks on test saves, but has not been tested on a PS5 yet.
- Keep a separate backup before editing.

## 0.9.0

This update fixes NPC outfits that lost parts in the game, such as police uniforms that only showed the hat and belt. It also raises the save limits.

### NPC outfits

- **Complete outfits:** Marea now saves the data for NPC pieces in a way that fits what the game can draw. Before, shirts, trousers and badges could stay invisible, most often in saves with several NPC outfits.
- **Automatic repair:** save any change and Marea also repairs NPC outfits with missing parts, as far as there is room. You no longer have to edit the outfit itself.
- **The outfit you wear goes first**, then the outfits you just changed. If space is tight, Marea completes whole outfits before it starts on the next one.
- **NPC counter:** Wardrobe shows how much room is used, such as **NPC 16/23**, and marks outfits that will miss pieces.
- **Motorcycle helmets** no longer take up room or give a false warning.

### Wardrobe

- **Outfit names:** more outfits in your slots now show their name from the game, such as Crime Spree and Hunting Gear.
- **Damaged saves:** if Marea can’t edit outfits because the inventory in a save is damaged, the message now says so.

### Higher save limits

| Per person | Before | Now |
|---|---:|---:|
| Saves per day | 30 | **300** |
| Opens per day | 75 | **150** |
| Opens and saves per hour | 10 | **60** |

The total for everyone together goes from 5,000 to 10,000 a day. These limits also apply if you still use an older version.

### Good to know

- The game draws at most 23 different NPC pieces per character, for all outfits together. That is about three full NPC outfits. Marea can’t raise this limit, so keep the counter at 23 or lower.
- To repair a save from 0.8.8 or 0.8.9, open it, change anything and save. Wear the outfit you want to see first.
- These fixes passed checks on many save files, but have not been tested on a PS5 yet.
- Keep a separate backup before editing.

## 0.8.9

Clothes in the 3D Studio now look much closer to the game. This update also adds story outfits and phone cases, gives every NPC piece a name, and makes sending a save and bulk unlocks safer.

### 3D Studio

- **Detailed clothes:** more than 5,100 shop items for Lucia and Jason now show their own fabric, colors, seams, prints and logos. Before, most pieces were one flat color.
- **GOAT outfits:** police badges and the SHERIFF and POLICE labels on vests and caps are now visible.
- **NPC pieces:** 1,610 more 3D shapes. All but 14 of the 24,546 NPC pieces now have a picture and a 3D model.
- **Small downloads:** Marea only fetches the detail for the pieces you look at and keeps it on your PC. The first time you open a piece can take a moment.

### Wardrobe

- **Story outfits:** 96 looks from the story, 54 for Lucia and 42 for Jason. Find them under **Presets → Story** and turn on **Experimental outfits** first. Their names mention story missions.
- **Every NPC piece has a name:** “Shoes 01” and similar labels now say what the piece is, such as Track jacket or Pendant necklace.
- **No more “Unnamed item” in outfits:** 177 pieces now have a name, and 55 of them have a new picture. Tattoos, hair, make-up and other parts of a character’s look are marked **Look**, so you can tell them apart from clothes.
- **Watches** set to the right wrist now show on the right wrist.

### Phone cases

- **44 phone cases**, 22 for each character, under **Unlocks → Phone cases**. Click a case to use it. **Add all** adds the rest and keeps the case you use now.
- The small phone pictures are drawings. Patterned and branded cases look different in the game.

### Safer edits

- **Sending a save to your PS5:** if **Console Settings** is ticked in Data Transfer, Marea now stops the transfer. Earlier versions could answer with blank settings. Leave only **User data** ticked.
- **Adding clothes in bulk:** 71 pieces that may get in the way of missions or activities are now left out. You can still add them one by one in Wardrobe.
- **Tattoos:** the button that added all body art at once is gone, because too many can stop the tattoo shop, barber and salon from working. You can still add them one by one.

### Good to know

- Hair, beards and a few accessories keep the simpler 3D look. Colors of some NPC clothes are estimates.
- Story outfits and phone cases passed checks on save files, but have not been tested on a PS5 yet. The 3D Studio is a preview, so an outfit can look different in the game.
- This update does not undo tattoos or clothes you already added in bulk.
- Keep a separate backup before editing.

## 0.8.8

This update works on NPC clothes that disappear in the game, gives vaguely named items real names and colors, and lets you keep your own outfits outside your save.

### NPC outfits

- **NPC pieces that stay invisible:** Marea now saves the extra data the game needs to draw NPC clothing, for more than 25,000 pieces. Earlier versions often left it out. The clothes worn now go first.
- **Repair older saves:** change any outfit of Lucia or Jason and save. Marea then rebuilds the old data for that character.
- **Clear warnings:** Marea tells you when a save holds NPC pieces the game can’t draw. Pieces that may stay invisible are marked in the NPCs tab.
- **There is a limit, but it isn’t your inventory:** each character has room for the data of a few NPC outfits. One outfit fits. Many different ones can fill it.

### Wardrobe

- **Better names:** hundreds of items called “Variant”, “Cut” or “Unnamed” now show their type or color.
- **More pictures:** 228 more pieces have their own picture, including tactical rigs, vests, helmets and masks. Cards now show the color first.
- **My outfits:** save an outfit in Marea itself, without using one of the 10 slots in the game.
- **GOAT outfits:** 10 new ready-made outfits for Jason, including Senator Heist, Night Raid and Black Vest Detective.
- **Copy hashes:** right-click an item to copy its hash.
- **Search** finds more of what you type, including earpieces and colors.
- **New experimental items:** a bathrobe, 36 beards, 25 piercings and 10 grillz.
- **3D preview:** added models for pieces that had none. This also restores previews that failed to load in 0.8.7.

### Opening saves

- **Drag and drop** a decrypted save onto the start screen to open it.

### Before editing

Keep a separate backup before editing. The new NPC drawing data and the experimental items passed checks on the save file, but have not been tested on a PS5 yet. For the best chance, wear one NPC outfit at a time.

## 0.8.7

This update makes tactical helmets, gear and combat boots behave properly across outfit slots, lets you apply them directly to **Clothes worn now**, and adds support for local decrypted `ASAV` saves.

### Wardrobe & tactical gear

- **Tactical gear & NPC boots:** added full 3D outfit support for hundreds more NPC helmets, duty belts, holsters, gloves, goggles and combat boots so they apply cleanly and persist across saves.
- **Cleaner layer swaps:** mapped unslotted duty belts, leg holsters, backpacks, gloves and caps to their proper slots, expanded slot-1 vs. slot-3 helmet conflicts (including riot, combat and NPC helmets, without affecting the helmet camera), and ensured NPC single-piece applies swap cleanly within the same layer.
- **Appearance cache cleanup:** replacing a tactical/NPC piece with a shop item or clearing an outfit now removes unused custom definitions when no other outfit shares them.
- **Direct-trial & Studio fixes:** fixed default wear state handling for direct-trial pieces, fixed Studio click handling so direct-trial pieces apply without enabling Experimental NPC mode, and preserved selected wear states when applying items in 2D mode.

### Clothes worn now

- **Active worn slot support:** tactical/SWAT/STF helmets, NPC clothing and Jason’s **Player fit** swap now work directly on **Clothes worn now** across the Catalog, 3D Studio and NPCs tabs, as well as the 10 saved outfit slots.

### Local saves

- **ASAV & JSAV support:** open and edit decrypted local SARC files in GTA VI’s `ASAV` container format alongside raw `JSAV` files. Each file keeps its original container format when saving changes back to disk.

### Before editing

Keep a separate manual backup before editing. Local checks verify save structure and round-trip integrity, and in-game rendering on PS5 still requires testing on console. Mission, cutscene or safehouse wardrobe triggers may still remove headgear from the active outfit in game.

## 0.8.6

Choose how a shirt sits, build a character from individual creature parts, or preview a spoiler before fitting it. Marea 0.8.6 brings more of the edits you make into the 3D preview.

### Wardrobe Studio

- **Wear states** let you compare open, half-open, tucked and rolled styles where available. Left and right gloves now appear on the correct hand. Hidden pieces disappear from the preview.
- **Item search** finds preset pieces as well as shop clothing. Search by name, item number or game hash. Turn on **IDs** to check individual pieces and their wear states.
- **460 outfit presets** include 57 STF sets. Browse individual helmets, body armor, holsters, masks and mission gear.
- **589 additional 3D models** improve previews for more than 14,000 alternate fits. Some states share a model or use an approximate fit.

### Characters

- **Looks** brings hairstyles, hair color and tattoos into Studio. Preview supported styles and choose whether to apply them to the character. Additional options include Jason’s beards and Lucia’s brows and lashes.
- Open **Unlocks → Ped models → Creature studio** to try 72 presets or mix compatible heads and body parts. Keep a separate save before experimenting with character swaps.

### Garage

- Preview more tuning parts in 3D, including spoilers. The new library covers 420 fitted parts across 92 vehicle models.
- Browse new vehicle builds, police and service configurations, the Mucker and the Wheelchair. Older Community builds and XML files keep their original vehicle choices.
- Use the **fuel pump** to refill an eligible vehicle or **Refill all** for the garage. Newly added vehicles start with a full tank.
- Experimental armed builds include the APC, Buzzard, Brigade and Patriot. **Unlock missiles** sets the P-996 Lazer’s missile and machine gun unlocks. Firing and clearance remain unverified on PS5.

### XML and model loading

- Import more custom XML builds, including TheThunderkid’s Flying Boat and the Andrea, Mandy and Viki outfits.
- Download detailed models as needed and reuse verified files from the local cache. Existing 0.8.5 model downloads remain available.

## 0.8.5

Marea now lets you try on an outfit, compare paint colors and share a build before writing changes to your save.

### Wardrobe and characters

- **Wardrobe Studio** lets you rotate and zoom the 3D preview. Click a piece to try it on and click again to remove it. Choose **Apply outfit** when you’re ready.
- **Clothing variants** are grouped by design in both grid and list views. Search by name, color or category. Favorite a specific piece or color on your PC.
- **Outfit slots** now use the correct default numbering for all ten saved outfits on each character. Saved outfits and clothes currently worn stay separate.
- **Presets and NPC looks** group related variations while keeping individual looks selectable. Browse portraits, try individual NPC garments and explore new outfit-only pieces, including Manatees jackets.
- **Character looks** adds experimental body sliders for Lucia and Jason, alongside hair, hair color and body art.

### Garage and 3D previews

- **3D Garage** lets you rotate a vehicle, zoom in and compare primary and secondary paint before applying a color.
- **Vehicle search** groups related vehicles, police liveries and conversions. Pick the exact version you want. New additions include the golden car build.
- **Trunk storage** is set for 155 supported vehicle models when added. Existing vehicles keep their original storage.
- **Studio rendering** improves textures, edge smoothing, wheel placement and model loading. The app includes starter assets, downloads extra detail on demand and verifies and caches it on your PC.

### Community and XML

- **Share a build** publishes a car or outfit with a title and optional display name. Your save file and custom plate text stay out of the post.
- **Discover** lets you explore Lucia, Jason and Cars, sort by newest or most popular, like builds and find a post by number. Preview a build and queue it for a free slot. Manage your own posts under **My posts**.
- **Garage and Wardrobe XML** supports import and export. Use **Marea only** for local exchange or **Game hashes** for compatible Thunderkid files. Hash conversion uses the online service. Review unsupported entries before accepting a partial import.

### Progress and inventory

- **Completion** shows a 100% checklist, activities, challenges and collectibles. Experimental progress edits require confirmation. Story missions still require gameplay.
- **Pocket items** lets you edit eight item quantities separately for each character. Set a count to zero to remove a stack. **Fill all** preserves counts already above the refill target.
- **Unlocks and Armory** have clearer controls for stats, outfits, shooting range progress and cosmetic finishes.

### Opening saves and updating

- **Open folder** lists decrypted SARC saves by date. Check the slot and timestamp before opening a file.
- **PS5 save reuse** reopens a saved local copy without spending another GarlicSaves job before you send it back. If you have played further on the console, check which copy you’re editing.
- **Interface updates** include cleaner navigation and dialogs, improved Community alignment, clearer save actions and optional sound effects.
- **Built-in updates** download the Windows executable from GitHub, verify its SHA-256 and keep a backup of the previous app.

### Before editing

Keep a separate manual backup. Experimental edits have not all been verified on PS5. Loading an edited save can permanently unlock trophies, and a backup cannot undo a trophy unlock. Platinum is not guaranteed. Some NPC pieces may clip or fail to appear, and the 3D previews can differ from in-game paint and fit.

## 0.8.2

- Added radio selection and the experimental **Make bulletproof** option for supported vehicles.
- Updated Wardrobe search, the clothing catalog, presets and saved outfits.
- Expanded NPC choices and improved stats and outfit controls.
- Clarified local and PS5 save actions. Added verified updates with a backup of the previous version.

[Release notes and downloads](https://github.com/Offset32/Marea/releases/tag/v0.8.2)
