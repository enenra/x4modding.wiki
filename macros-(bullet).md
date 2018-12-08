# Overview
These macros are what control the stats of physical projectiles that are fired by the various guns/turrets. This is only the stats for the bullets themselves, these do not affect the guns/turrets themselves (such as turn rate or health). Also, this does NOT affect missiles.

## General Macro Structure
```XML
<?xml version="1.0" encoding="utf-8"?>
<macros>
  <macro>
    <component>
    <properties>
      <ammunition>
      <bullet>
      <heat>
      <reload>
      <damage>
      <effects>
        <impact>
        <launch>
      </effects>
      <weapon/>
    </properties>
  </macro>
</macros>
```
## Elements and their Attributes
<ul>
<details><summary>macros</summary>
  <ul>
    <li>base node for the file, has no attributes
</details>
<details><summary>macro</summary>
  <ul>
    <li><b><u>name</u></b>: string <br>should match the name of the file, used as a reference by other files
    <li><b><u>class</u></b>: string <br>should always be "bullet" for bullet macros
</details>
<details><summary>component</summary>
  <ul>
    <li><b><u>ref</u></b>: string <br>name of the component that fires this bullet 
</details>
<details><summary>properties</summary>
  <ul>
    <li>has no attributes of its own
    <li>contains the following sub-elements:
      <ul><li>ammunition
          <li>bullet
          <li>heat
          <li>reload
          <li>damage
          <li>effects
          <li>weapon
      </ul>
</details>
<details><summary>ammunition</summary>
  <ul>
    <li><b><u>value</u></b>: integer <br>how many projectiles can be fired before a "reload"
    <li><b><u>reload</u></b>: double <br>time (in seconds) for a reload to happen. This property causes weapons to have a "magazine" which has a reload after a number of rounds has been fired.
</details>
<details><summary>bullet</summary>
  <ul>
    <li><b><u>speed</u></b>: integer <br>distance a projectile can move in a single second (m/s)
    <li><b><u>lifetime</u></b>: double <br>how long the projectile lasts (in seconds)
    <li><b><u>range</u></b>: integer <br>distance a beam projectile reaches (in meters)
    <li><b><u>amount</u></b>: integer <br>number of projectiles fire with a single trigger pull
    <li><b><u>barrelamount</u></b>: integer <br>number of barrels this projectile can fire from
    <li><b><u>icon</u></b>: string <br>icon that will show up in the ui
    <li><b><u>timediff</u></b>: double <br>time it takes (in seconds) between pulling the trigger and a projectile being fired<br>REQUIRES MORE TESTING
    <li><b><u>angle</u></b>: double <br>spread (in degrees) at which bullets exit the barrel<br>useful for shotgun-type weapons (or creating inherent inaccuracy)
    <li><b><u>range</u></b>: integer <br>how long a beam projectile reaches (in meters)
    <li><b><u>maxhits</u></b>: integer <br>how many times this projectile can impact before it dissipates
    <li><b><u>ricochet</u></b>: double <br>chance for a projectile to bounce off an object (0.5 is 50% chance) <br>if set to 0 AND maxhits is greater than 1, projectiles can pierce (REQUIRES MORE TESTING)
    <li><b><u>restitution</u></b>: double <br>percentage of speed that is maintained when a projectile ricochets<br> numbers greater than 1.0 will actually cause a projectile to speed up when ricocheting
    <li><b><u>scale</u></b>: ?integer? <br>REQUIRES MORE TESTING (setting to anything other than 1 seems to break visuals on bullets that use this setting)
    <li><b><u>attach</u></b>: integer <br>0 or 1 (on or off)<br> decides if the projectile will stay attached to the ship when fired<br>should really only be on(1) for beam weapons
    <li><b><u>chargetime</u></b>: double <br>time it takes (in seconds) for a projectile to fully charge<br>firing before charge is complete causes less damage<br>this also has the effect of making a projectile semi-automatic (only fires once fire-button has been released)
</details>
<details><summary>heat</summary>
  <ul>
    <li><b><u>initial</u></b>: integer <br>initial heat generated on pressing the fire button
    <li><b><u>value</u></b>: integer <br>heat generated per damage tick
</details>
<details><summary>reload</summary>
  <ul>
    <li><b><u>value</u></b>: double <br>number of rounds fired in 1 second of holding the trigger down<br>NOTE: some weapon sfx may sound sound off when changing this value (IE: the Bolt/Gatling gun has a sound for holding down the trigger, not for each individual bullet)
</details>
<details><summary>damage</summary>
  <ul>
    <li><b><u>value</u></b>: integer <br>damage done to both hull and shield (not simultaneously)
    <li><b><u>hull</u></b>: integer <br>damage done to hull (bypasses shields)
    <li><b><u>shield</u></b>: integer <br>damage done to shields only (IE: ion cannon)
    <li><b><u>repair</u></b>: integer <br>repairs hull damage
</details>
<details><summary>effects</summary>
  <ul>
    <li><b><u>impact</u></b>: string <br>name of the effect to be used when projectile impacts an object
    <li><b><u>launch</u></b>: string <br>name of the effect to be used as the "muzzle flash" when projectile is fired
</details>
<details><summary>weapon</summary>
  <ul>
    <li><b><u>system</u></b>: string <br>gimbaled weapons get "weapon_standard"<br>turreted projectiles get "turret_*"<br>NEEDS MORE TESTING
</details>

</ul>

## Notes
* Projectile effective range can be found by taking speed and multiplying by lifetime <br>(ie: speed=1000, lifetime=10, then the effective range will be 10000, or 10km).