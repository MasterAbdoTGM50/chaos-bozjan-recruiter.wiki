# Welcome to the chaos-bozjan-recruiter wiki!

- All commands are prefixed with **!cbr**
- Any command that start a DM with the user can be cancelled by just replying with "**cancel**"-

## Main Commands

### event

Starts the event creation process. _[The process is done by asking the user in DM]_

> !cbr event

***

### announce

Announces the event to a channel. _[The process is done by asking the user in DM]_

> !cbr announce EVENT_ID

> !cbr announce XFY9AXEiHrVA1F8i

***

### schedule

Schedules the event to be announced at a later date. _[The process is done by asking the user in DM]_
The bot will ping the allowed roles 20mins before the announcement to give them time to prepare then post the event message at the specified time.

> !cbr schedule EVENT_ID

> !cbr schedule XFY9AXEiHrVA1F8i

***

### unschedule

unschedules the event

> !cbr unschedule EVENT_ID

> !cbr unschedule XFY9AXEiHrVA1F8i

***

### dm

Send a DM to everyone that registered in the event. _[The process is done by asking the user in DM]_

> !cbr dm EVENT_ID

> !cbr dm XFY9AXEiHrVA1F8i

***

### pw

Same behavior as dm however this one will "pin" the message making sure even those that registered later after the initial pw announcement will still get it. _[The process is done by asking the user in DM]_

> !cbr pw EVENT_ID

> !cbr pw XFY9AXEiHrVA1F8i

***

### sheet

The bot will DM the user an excel file with the roles and names of all registered members organized into their respective roles with cells to mark people for attendance.

> !cbr sheet EVENT_ID

> !cbr sheet XFY9AXEiHrVA1F8i

***

### rcount

Counts the unique reactions to a specified message

> !cbr rcount CHANNEL_NAME MESSAGE_ID

> !cbr rcount dr-savage-schedule 819239038200315965

## Editing Commands

### preview 

DMs a non intractable copy of the event just to see how it looks like.

> !cbr preview EVENT_ID

> !cbr preview XFY9AXEiHrVA1F8i

***

### comp

Changes the composition of the event to different party roles depending on the arguments given. When using this command always make sure to accommodate the roles you want reserved for yourself so if u need to go as a tank you would use 11 instead of 12 and so on.

> !cbr comp EVENT_ID TANKS HEALERS MELEES RANGED CASTERS ANY_DPS

> !cbr comp XFY9AXEiHrVA1F8i 12 12 6 6 6 6 //DRS

> !cbr comp XFY9AXEiHrVA1F8i 1 3 3 3 3 11 //DRN

> !cbr comp XFY9AXEiHrVA1F8i 2 2 0 0 0 4 //8 Man party

***

### title 

Edit an event's title. _[The process is done by asking the user in DM]_

> !cbr title EVENT_ID

> !cbr title XFY9AXEiHrVA1F8i

***

### description 

Edit an event's description . _[The process is done by asking the user in DM]_

> !cbr description EVENT_ID

> !cbr description XFY9AXEiHrVA1F8i

***

### date

Edit an event's date. _[The process is done by asking the user in DM]_

> !cbr date EVENT_ID

> !cbr date XFY9AXEiHrVA1F8i

***

### allow

Open event to other roles. _[The process is done by asking the user in DM]_

> !cbr allow EVENT_ID

> !cbr allow XFY9AXEiHrVA1F8i

***

### allowed

Open event to other roles, however unlike allow this one will override the pervious list. Meaning that is role A was the allowed role before the command calling "allowed" for roles B and C will open the event to only [B, C] instead of [A, B, C] _[The process is done by asking the user in DM]_

> !cbr allowed EVENT_ID

> !cbr allowed XFY9AXEiHrVA1F8i

***

### dur

Changes Min/Max Duration of the event. Default is always 2~3. _[The process is done by asking the user in DM]_

> !cbr dur EVENT_ID

> !cbr dur XFY9AXEiHrVA1F8i

***

### remove

Removes players from the event.

Note: User IDs can be gotten when right clicking a user under "Copy ID" when you have developer mode enabled.

> !cbr remove EVENT_ID @MENTIONS_OF_PLAYER

> !cbr remove EVENT_ID ID_OF_PLAYER

> !cbr remove XFY9AXEiHrVA1F8i @[Ragnarok] Abdo Temsah

> !cbr remove XFY9AXEiHrVA1F8i 179631031337484288

***

### forfeits

DMs a list of all people who unregistered from an event either by reacting to cancel or getting removed by a RL.

> !cbr forfeits EVENT_ID

> !cbr forfeits XFY9AXEiHrVA1F8i

## Guide Commands

### fragments

Posts an image Lost fragment locations and their drops.

> !cbr fragments

***

### actions

Posts an image of lost actions & essences needed per role and alliance.

> !cbr actions

***

### knights

Posts an image of the reflector positions in the Queen's Guard fight.

> !cbr knights

***

### minos/minotaurs

Posts an image of the alliance positions and debuffs for the Minotaur fight.

> !cbr minos
> !cbr minotaurs