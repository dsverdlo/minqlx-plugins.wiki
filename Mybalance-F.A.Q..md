##### Q: There is a player on my server that should not be allowed to be there
A: This could be explained by any of the following:
- Their steamID is present in the exceptions file (located in the fs_homepath dir)
- They have high enough permission level (as set by 'qlx_mybalance_perm_allowed')
- They don't have enough games played (as set by 'qlx_elo_games_needed')
- Their kick got prevented by an admin and the !nokick command
- They joined while the plugin was not/un-loaded
- Their skill rating got bumped by the elobump cvar (disabled by default)
- qlstats.net returned a weird error (check the minqlx.log for error traceback)
  
   If none of the above applies, please check if you have the latest version:
    
    `!v_mybalance`
    
 If it says outdated, update the plugin and see if the problem still persists:
    
    `!update mybalance `     (command only available for versions v0.54.3+)
    
 If none of this applied to your situation, feel free to write me an email or contact me on IRC.


##### Q: How do I 'remove' the upper glicko limit?
A: set qlx_elo_limit_max "9999"


##### Q: What does 'qlx_elo_games_needed' stand for and what is the minimum I should set it to?
A: This cvar states the amount of games a player should have played, before his skill rating becomes reliable enough to kick them for it. Everyone starts at 1500 glicko, and this will oscillate a lot during the first match recordings. The higher this cvar is, the more accurate the player's skill ratings will be. That is why it should be at least 5 at the minimum (default is 10). If you want a 'strict' server, that does not allow players who don't have enough games played, then you must set 'qlx_mybalance_exclude' to '1'.