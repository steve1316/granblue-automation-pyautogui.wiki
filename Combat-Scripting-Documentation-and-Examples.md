# Combat Scripting Documentation and Examples
So you want to create your own combat script to use in specific situations like in certain quests and raids? Then you have come to the right place!

You can make your own custom combat scripts in order to tell the program specifically what to do during Combat Mode. This comes with the expectation that the user knows the details of the mission that they selected to farm in.

## Supported combat script keywords and what they do
The following are the supported keywords that you can use to craft your own combat script.

<ins>Keywords are case-insensitive. Just make sure to not misspell them.</ins>

``` 
Turn 1:
    // Commands for Turn 1 go here.
end

Turn 5:
    // Commands for Turn 5 go here.
end
```
* `#` or `//` are recognized as comments in the scripts and will not interfere with the flow of the application.

* `Turn #:` "Turn" followed by a number indicates what turn number the Combat Mode needs to be at in order to execute the following commands in the block that is closed off by the keyword, `end`.

* `end` Closes the "Turn" block and signals to the program that the commands encapsulated by the keyword, `Turn #:`, should be taken in that turn only. It does this by attacking to end the current turn.

```
Turn 3:
    character1.useSkill(2)
    character4.useSkill(4).useSkill(3).useSkill(1)
end
```
* `character#` Choose the target character in positions 1, 2, 3 or 4 that will perform the action following after it.
* `character#.useSkill(#)` The targeted character will use their skill in positions 1, 2, 3 or 4.
* `character#.useSkill(#).useSkill(#)...` The targeted character will use their skills in order from left to right. So in the example above, character 4 will use their 4th skill, then their 3rd skill, and finally their 1st skill.

```
Turn 2:
    summon(6)
    character2.useSkill(1)
end
```
* `summon(#)` Envoke the summon in positions 1, 2, 3, 4, 5 or 6.

```
Turn 10:
    character1.useSkill(4)
end

exit
```
* `exit` Signal the program to leave the Raid without retreating. Used commonly while farming multiple Raids.

```
Turn 5:
    character1.useSkill(2)
    enableFullAuto
end

Turn 6:
    character1.useSkill(1)
end
```
* `enableFullAuto` Enables Full Auto for the rest of the fight. Note that every command after `enableFullAuto` will be ignored as the program will let the game's logic take over from here. The program will now wait until the user reaches the Quest Results Screen or the party is wiped.

```
Turn 1:
    requestBackup
    tweetBackup
end
```
* `requestBackup` Requests backup without Twitter.
* `tweetBackup` Requests backup via Twitter.

## Common Use Cases

* I want to one-punch raids in Turn 1 and then leave in order to continue looking for more Raids.
```
Turn 1:
    // Keep the Turn 1 block empty in order to just tell the program to attack.
end

exit
```

* I want to execute character actions only on certain turns.
```
Turn 1:
    character2.useSkill(1)
    summon(6)
    character4.useSkill(2)
end

// The program will now keep clicking the "Attack" button until it reaches Turn 7.

Turn 7:
    character2.useSkill(4)
end

// Again, the program will now keep clicking the "Attack" button until it reaches Turn 15.

Turn 15:
    summon(4)
end
```

* I want to use one skill each turn as I know that these skills and/or Summon will eliminate the wave in one hit.
```
Turn 1:
    character1.useSkill(4)
end

Turn 1:
    summon(6)
end

Turn 1:
    character2.useSkill(1)
end
```

* I want to turn on Full Auto after I set my skills on Turn 1.
```
Turn 1:
    summon(6)
    character1.useSkill(4).useSkill(3).useSkill(2)
    character3.useSkill(3)
    character2.useSkill(1).useSkill(4)
    character1.useSkill(1)
    character3.useSkill(1)
    enableFullAuto
end
```