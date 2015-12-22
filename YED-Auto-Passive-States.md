# Yami Engine Delta - Auto Passive States

This pluging allows for some states to function as passives for actors, enemies, skills, and equips.  

##**Introduction**

***

Passive states are states that are automatically active. You can think of them as an extension of traits but with more flexibility. They will always be there as long as the actor or enemy has auto passive state notetags.  

***

##**Notetags**

***

 * Actor, Class, Skills, Weapon, Armor, Enemy Notetags:
   *   `<Passive State: x>`
   *   `<Passive State: x, x, x>`
 *   This will allow the actor or enemy to have state x as a passive state. If placed inside a weapon or armor notebox, the user will have that passive state.

***
 * at event
   *   `<Passive State: x to y>`
 *   This will add the states x through y (in a sequence) for the actor or enemy to have as a passive state. If placed inside a weapon or armor notebox, the user will have that passive state.

