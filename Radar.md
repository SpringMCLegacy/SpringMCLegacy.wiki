Radar details.

### Standard Radar

1500 range, standard engine radar. Affected by terrain but less than current (more akin to BAP).

Vs RADAR ON: Can detect out to maximum range as a radar blob.

Vs RADAR OFF: Can not detect at all.

Vs ECM: Can not detect at all.

Vs Stealth Armor: Can not detect at all.

### BAP

1500 range.

Vs RADAR ON: Sees as normal radar blob.

Vs RADAR OFF: Sees as normal radar blob.

Vs ECM: Can see ECM field/effect but not detect Mechs inside.

Vs Stealth Armor: Can not detect at all.

### ECM

Anything inside ECM is not detected by normal radar. BAP can see that there is ECM (either seeing the field itself or some other way) but will also not see anything inside it on radar.

### Stealth Armour

Like a personal ECM that is undetectable to BAP, so in other words without the field (if the BAP can only see the field and not the Mech). 

### TAG

TAG will cancel out the effect of being inside a friendly ECM when a unit is hit by it. It doesn't need to apply its own special mechanic that could interfere with other mechanics; it can just make the target 'immune' to friendly ECM effect. 

### Narc

Narc should be cancelled out by ECM. It should be a RPS to TAG; Narc just needs to hit once and broadcasts for awhile no matter where the target goes, but can be neutralized by ECM, while TAG needs to always be being fired on the target but is not affected by ECM. Tradeoffs.


***


### ECCM

This is something I want to do as an Upgrade but doesn't really affect the above, except that any enemy ECM that gets within your own ECM range (when you have ECCM upgrade) will be neutralized (and also your own ECM will be too; they cancel each other out).

### Angel ECM

A further upgrade on ECCM, this cancels the self-neutralizing aspect of ECCM (and also makes you immune to ECCM, but NOT other Angel ECM upgrades. So in linear fashion, Angel > ECCM > ECM). 


I think the key here is consistent behaviour that is easily recognized. There shouldnt be cases of "why cant i see the enemy", there should always be clear indication of what mechanic is in play. If you can't see an enemy on radar but can see it with BAP its because its radar off; if you can't see an enemy on radar but can see ECM field with BAP its because its in ECM; if you cant see an enemy on radar or on BAP its because its stealth.

Unfortunately terrain and the way engine radar interacts with it in Spring causes some inconsistency, or at least unintuitive and confusing behaviour, which is why I'm okay with making radar simply ignore terrain. 

## Sector View

IMHO Sector view shouldn't rely on something being on radar to see. It should also have less range than radar, ie LOS-Sector-Radar should be at 1:2:3 ratio. It seems to be the most consistent in behaviour (when it isnt being overruled by other mechanics inadvertantly) because it uses a weapon check and I like that.

Sector view should however be affected by terrain, which it should inherently be as a weapon check mechanic right?

### LOS

For lack of a better term an "autodection" radius around every unit (like in World of Tanks) that should see anything that gets within a certain range, possibly not even affected by terrain (like WoT).

### "Scanning"

I've brought it up many times but I like this mechanic. Scanned vs Unscanned would basically be the difference between showing info on the unit (health/name/effects) and not. If implemented this would change some things:

* Any target picked up by sector view will be scanned, but targets 'behind' or in the default "autodetect" LOS bubble will not be;
* BAP will cause ANY _visible_ target to be show up as scanned even those in the autodetect radius of a different Mech (as long as its in BAP's radar range).