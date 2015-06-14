On this page are plans and mockups for expanded Unit Card functionality and info displays.

My overriding goal is to get rid of the legacy TA command panel and replace it with integrated UI elements. Buildmenus will be covered elsewhere, but here is the place to plan and discuss how to integrate the functions of the command panel into the Unit Card.

Here is a mockup I drew up that will eradicate most if not all legacy command panel functions and integrate them into the Unit Card, at least as far as Units are concerned:

![Hello](http://i.imgur.com/doRAgh9.jpg)  
*Right-click to view image in new tab*

### Step 1

The Mech profile picture will probably need to be made smaller to accomodate the new buttons and displays. I'd rather not make the Unit Cards much bigger if possible, but I did enlarge it at the top to bring the unitname up to make room underneath.

**Special Ability Icons**  
These signify if a Mech has ECM, Beagle Active Probe (BAP), MASC or Jumpjets via obvious visual icons. Generic cellphone reception bars for ECM, an Eye for BAP, running legs for MASC and an arcing arrow for jumpjets. These icons are not interactive, they simply show what equipment the Mech has. 

**Command Buttons**  
I squeezed these to the right of the Mech armor pic but they can also fit underneath it (and that might look better?). I may be missing some, but I could only think of 6: Move, Fight-Move, Attack, Patrol, Defend, and Turn. Originally I thought of having the first letter in the buttons (A for Attack, F for Fight etc) but realized we have new cursors I made for these, that I think look pretty spiffy, so maybe you can just plop a pic of the applicable cursor onto the button (use _1 as _0 tend to be the largest anim frame). Turn doesn't have it's own cursor, it uses Patrol. I could probably rectify this.

It goes without saying that the function of these buttons will be identical to their originals on the legacy TA command panel, so that people can click a command. I don't know if people even still do this in 2015, pretty much everything has a keybind.

**Toggle All Weapons**  
A button to toggle all weapons on/off, but universally applied. By this I mean this button should do one of two things when pressed: Turn all weapons On or turn all weapons Off, *not* simply switch all weapons to the opposite of what they currently are. So for example, if a unit already has a PPC turned off and I press the Toggle button, the PPC should remain off and all other weapons turned off with it -- rather than the Toggle turning off all other weapons and turning the PPC on. I hope you understand what I mean because I can't quite think of the proper words to communicate at the moment.

### Perk Panel

This is the biggest addition. It consists of a 'sliding' panel 'hidden' underneath the Unit Card. In default view only a small sliver of the panel is visible, with small preview pics of the Mech's unlocked Perks, an Arrow to expand the panel, and a Number for how many Perk points the unit currently has (if 0, don't display anything, so players can notice the sudden appearance of a number there).

When the Arrow button is pressed the Panel expands into its full mode, showing full-sized preview pics of each available Perk. 12 slots should be enough, I don't foresee many Mechs even coming close to this amount let alone surpassing it. 

If the unit has no Perk points to unlock Perks with, they should be greyed or darkened out. There should be a number of available Perk Points on the expanded panel as well. Already-unlocked Perks should have a border or highlight of some sort showing they're bought. 

**ALSO: Since the # of available Perk Points will be placed on the Unit Card, we should remove the XP Bar located in the bar window. This can be replaced with something else - MASC. See last section on this page.**

### Lance/Formation Card

A couple of requests for this. First, smaller font for the Mech names please!

Second, I like this mouseover highlight effect but I would like to request it be changed to a selection toggle, ie this highlight shows for any Mechs in the Lance that are selected, rather than it simply being a mouseover thing. Or you can do both, with the mouseover highlight being a different colour than the selected highlight. But the important thing is highlighting which Mechs you have selected.

# I FORGOT SOMETHING, PLEASE READ THIS

The bars underneath the Mech image in the Unit Card needs an addition for MASC. This is already implemented as an over-unit bar, but needs portrayal on the Unit Card. As mentioned above, I suggest replacing the XP bar with MASC if Perk Point # are going to be displayed. Players don't really need to see the minutia of what exact XP level their Mech is at, having a noticeable number showing this is fine. 