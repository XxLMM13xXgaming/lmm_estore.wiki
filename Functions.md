Code: `LMMESTOREUserSubscription(target_ply)` 
            
Purpose: Check if a player has a active subscription to the eStore

Args: `target_ply` the player to test

Returns: true or false (true = player has subscription | false = player has no subscription)

---------------------------------------------------------------------------------------------------------

Code: `LMMESTOREUserBanned(target_ply)`  
            
Purpose: Check if a player is banned from the eStore

Args: `target_ply` the player to test

Returns: true or false (true = player is banned | false = player is not banned)

---------------------------------------------------------------------------------------------------------

Code: `LMMESTOREUserSubscriptionTime(target_ply)`
              
Purpose: Checks the experation date for a player sub

Args: `target_ply` the player to test

Returns: time in os code form

---------------------------------------------------------------------------------------------------------

Code: `LMMESTOREBanUser(calling_ply, target_ply)`

Purpose: Ban a target

Args: `calling_ply` the player thats banning `target_ply` player to ban

Returns: Bans a player for the set time (in config)

---------------------------------------------------------------------------------------------------------

Code: `LMMESTOREUnBanUser(target_ply)`

Purpose: UnBan a target

Args: `target_ply` the player to unban

Returns: Unbans a player

---------------------------------------------------------------------------------------------------------

Code: `LMMESTOREUnSubuser(target_ply)`

Purpose: Remove the sub from a users account

Args: `target_ply` the player to unsub

Returns: Unsubs a player

---------------------------------------------------------------------------------------------------------

Code:`LMMESTORESubscribeToStore(target_ply)`

Purpose: Subs a user to the store

Args: `target_ply` the player to sub

Returns: subs a player

---------------------------------------------------------------------------------------------------------

Code: `LMMESTORECreateBotSale(botsalenum)`

Purpose: Create a bot sale from the config

Args: 'botsalenum' the index number from the config (USE 0 FOR RANDOM)

Returns: Makes a bot sale

---------------------------------------------------------------------------------------------------------

Code: `LMMESTOREGetEscapedString(string)`

Purpose: Get the escaped string

Args: `string` the string to escape

Returns: Escaped string

---------------------------------------------------------------------------------------------------------

Code: 'LMMESTOREdb'

Purpose: Call the connected database

Args 'nil' nil

Returns: Connected database to run qureys with or run tmysql thing

---------------------------------------------------------------------------------------------------------
