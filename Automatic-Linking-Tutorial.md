Automatic linking allows simple automatic handling of Vault requests to your economy. It is adequate for most users but if you would like full control over requests from Vault use [manual linking](https://github.com/OfficialDonut/SkVault/wiki/Manual-Linking-Tutorial).

Automatic linking is disabled by default so you must enable it using the enable effect:  
`enable auto[matic] [vault] (linking|hooking) (with|using) [bal[ance]] var[iable] %string%` 
 
The balance variable you define will be the variable that Vault gets players' balances from. The only expressions that can be used in the variable are `%player%`, `%player's uuid%`, and `%uuid of player%`.  

For example:
```
on script load:
    enable automatic vault linking with balance variable "{balances::%%player%%}"
```
After doing this, you're done! Requests from Vault will now be handled automatically using the variable you set. Plugins will be able to hook into your economy and Skript will also hook into your economy so you can use the `player's balance` expression within your own script instead of the variable you linked.

Optionally there are a couple more values you can define:  
`set auto[matic] [vault] (linking|hooking) eco[nomy] name to %string%`  
`set auto[matic] [vault] (linking|hooking) singular [currency] name to %string%`  
`set auto[matic] [vault] (linking|hooking) plural [currency] name to %string%`  
`set auto[matic] [vault] (linking|hooking) [currency] format to %string%`  
`set auto[matic] [vault] (linking|hooking) [currency] decimal[s] [places] to %number%`  

Full script example:
```
on script load:
    enable automatic vault linking with balance variable "{balances::%%player%%}"
    set automatic linking economy name to "Cool Economy"
    set automatic linking singular currency name to "dollar"
    set automatic linking plural currency name to "dollars"
    set automatic linking currency format to "$%%number%%"
    set automatic linking currency decimals to 2
```

If at any point you want to disable automatic linking use the disable effect:  
`disable auto[matic] [vault] (linking|hooking)`