> Last updated November 21, 2021

# Combat Scripting Documentation and Examples
So you want to create your own combat script to use in specific situations like in certain quests and raids? Then you have come to the right place!

You can make your own custom combat scripts in order to tell the program specifically what to do during Combat Mode. This comes with the expectation that the user knows the details of the mission that they selected to farm in.

## Supported combat script keywords and what they do
The following are the supported keywords that you can use to craft your own combat script.

<ins>Keywords are case-insensitive. Just make sure to not misspell them.</ins>

``` 
Turn 1:
    // Commands for Turn 1 go here.
    character1.useSkill(2).useSkill(1)
    character3.useSkill(2)
    summon(6)
    targetEnemy(2)
    character1.useSkill(3)
    character3.useSkill(3).target(1)
end

Turn 5:
    # Commands for Turn 5 go here.
    summon(5)
    reload
end

Turn 10:
    quickSummon
    exit
end
```
* `#` or `//` are recognized as comments in the scripts and will not interfere with the flow of the application.

* `Turn #:` "Turn" followed by a number indicates what turn number the Combat Mode needs to be at in order to execute the following commands in the block that is closed off by the keyword, `end`.

* `end` Closes the "Turn" block and signals to the program that the commands encapsulated by the keyword, `Turn #:`, should be taken in that turn only. It does this by attacking to end the current turn.

* `character#` Choose the target character in positions 1, 2, 3 or 4 that will perform the action following after it.

* `character#.useSkill(#)` The targeted character will use their skill in positions 1, 2, 3 or 4.

* `character#.useSkill(#).useSkill(#)...` The targeted character will use their skills in order from left to right. So in the example above, character 4 will use their 4th skill, then their 3rd skill, and finally their 1st skill.

* `character#.useSkill(#).target(#)` Choose the targeted character at positions 1, 2, 3, 4, 5 or 6 starting from left to right, top to bottom. Useful for characters like Noa and Andira.

* `summon(#)` Invoke the summon in positions 1, 2, 3, 4, 5 or 6.

* `quickSummon` Invoke your summon that is set to be your "Quick Summon".

* `targetEnemy(#)` Choose the targeted enemy at positions 1, 2 or 3 on the screen. Useful for farming Xuanwu during ROTB by selecting the 2nd target.

* `reload` This command will press the "Attack" button and will wait until the "Cancel" button to disappear. Once it does or after 10 seconds has passed, bot will reload the page.

* `exit` Signal the program to leave the Raid without retreating. Used commonly while farming multiple Raids at the same time.

```
Turn 5:
    requestBackup
    tweetBackup
    enableFullAuto // Or enableSemiAuto
end

repeatManualAttackAndReload
```
* `enableFullAuto` Enables Full Auto for the rest of the fight. Note that every command after `enableFullAuto` will be ignored as the program will let the game's logic take over from here. The program will now wait until the user reaches the Quest Results Screen or the party is wiped. In the event that it failed to enable Full Auto, it will fallback to enabling Semi Auto instead.

* `enableSemiAuto` Enables Semi Auto for the rest of the fight. The same logic that applies to `enableFullAuto` applies for this command as well. In the event that it failed to enable Semi Auto, it will fallback to enabling Full Auto instead.

* `requestBackup` Requests backup without Twitter.

* `tweetBackup` Requests backup via Twitter.

* `repeatManualAttackAndReload` Bypasses the bot's automatic attempt at enabling Full/Semi Auto at the end of reading the combat script and will proceed to manually press the Attack button and reload (if the mission supports it) until combat ends. This command can be placed both inside the Turn block or outside.

```
// Farming VH Slimes
Turn 1:
    character1.useSkill(1) // Awaken Purity Blade
    back
end

Turn 2:
    character4.useSkill(3) // Sarasa
end
```
* `back` Bot clicks the Back button to move to the next wave. This expedites farming VH Slimes where the MC awakens Purity Blade on Turn 1, hits the Back button, then Sarasa uses her 3rd skill to end the battle. `Note: "back" advances the internal Turn Number by 1 so any further commands needs to be placed in the next subsequent Turn block.`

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

* I want to farm VH Slimes very quickly.
```
// Farming VH Slimes
Turn 1:
    character1.useSkill(1) // Awaken Purity Blade
    back
end

Turn 2:
    character4.useSkill(3) // Sarasa
end
```