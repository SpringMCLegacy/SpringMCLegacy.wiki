On this page are plans and mockups for expanded Unit Card functionality and info displays.

My overriding goal is to get rid of the legacy TA command panel and replace it with integrated UI elements. Buildmenus will be covered elsewhere, but here is the place to plan and discuss how to integrate the functions of the command panel into the Unit Card.

Here is a mockup I drew up that will eradicate most if not all legacy command panel functions and integrate them into the Unit Card, at least as far as Units are concerned:

![Hello](http://i.imgur.com/iMEnjDW.jpg)  
*Right-click to view image in new tab*

To start with, the height of the Unit Card needs to increase slightly in order to accommodate the new Command and Ability buttons.

### Command & Ability Buttons

There are 5 basic commands, each with their own cursor in the /anims/ folder:

* Move
* Turn (uses Patrol cursor)
* Fight
* Attack
* Defend

As far as I see it, all others don't need buttons (or need to exist at all). These Command buttons can go in a nice little row underneath the Mech's name in the Unit Card (or alternatively, could be placed underneath the Armour Profile view?). And underneath *them* are the Special Ability buttons. These include:

* MASC (here symbolized by running legs);
* Jump (here symbolized by an arcing arrow-line from one point to another);
* Coolant Flush (here symbolized by a C);

These symbols I just threw together, we don't currently have any for them. (flozi: coolant flush symbol should be a toilet)

**Note: I would like to include a Beagle Active Probe "Active Scan" and an ECM "Jamming Attack" as abilities in the game.** This would mean each having an additional Ability Button in this row. I feel that not only would it be better to have these special abilities actually require player input, but it'd be very cool to have all special abilities shown in this bar.

ALL Mechs will of course have all 5 basic commands, but not all Mechs will have the Special Abilities, so those will need to only appear when relavent.

### Radar Status Display/Toggle Button

We need a small radar status display/toggle button. This shows if a unit's radar is working properly, and should be green by default, and red when being messed with by enemy ECM. Though personally I don't like the ability to turn a unit's radar off (this makes it harder to see), for the moment I can't get Flozi to budge on this, so this should also have the ability to turn the radar off manually (greying it out). But have that toggle part easily removed ;)

### Status Effects

These include ECM Jamming, TAG, Narc and PPC hits, which cause temporary effects and should be displayed somewhere small and out of the way - we'll be including actual FX on the units as well.

### Weapon Toggle

A button to toggle all weapons on/off. This should be overriding and universal and not comparative? By this I mean regardless of their individual states, clicking the Toggle off should result in ALL Weapons being off, and clicking it on should result in ALL weapons being turned on. This is to avoid situations like if one weapon is turned off already and the Toggle is pressed, resulting in all other weapons turning off while that weapon is turned on. 

### Sell Button

When Mechs are at their Dropzone they can be sold. Have this button here, somewhere off to the side on its own but noticeable.

### MASC Bar

We don't need an XP bar if we're going to include a Perk Panel with Perk Point display. This isn't an RPG and players don't need to know the EXACT XP level of their Mechs, only when they've unlocked a new Perk.

## Perk Panel

The biggest addition, I'd like to see a Perk Panel included off the side of the Unit Card. By default the panel will be minimized with only a bit showing, containing an Expand arrow button, an indicator of # of Perk Points available, and a small preview of what Perks the unit already has. There doesn't need to be room for more than 5-6 perks. 

When expanded the Perk Panel will show each Perk in full detail, with their associated picture and if necessary preview text. Unlocked Perks should have a highlight showing they're already purchased. 

I don't think any more than 12 slots is needed. Any more is ridiculous.

### Lance/Formation Card Selection Highlight

I like the mouseover highlight effect on this, but we need a selection highlight as well to show which of these Mechs are selected. Perhaps make the current mouseover highlight into this, or have a different colour of highlight for mouseovers and selection.

Also, please make the unitname text there smaller!

### General Attributes/Info

A place to put a Mech's tonnage, armour type and amount, and speed. 

### Additional things not covered in the mockup

**Range Circles display for Weapons when moused over in Unit Card**. Simply put, when a player mouses over a weapon in the Unit Card, it should show a range circle around the Mech showing the range of that weapon, including any minimum range (applicable to PPCs and LRMs).

**Flash Weapon button when weapon fires**. Might be cool to see when weapons fire by flashing the button. Lasers would use beamtime to keep the button highlighted, while single-shot weapons would just flash for a split-second. *Possibly* even some sort of reload display. For example, when a weapon fires it's button turns grey, and as it reloads, fills up from left to right with colour. 

