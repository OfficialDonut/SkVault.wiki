Automatic linking allows simple automatic handling of Vault requests to your economy. It is adequate for most users but if you would like full control over requests from Vault then set this to false to in the config.

To setup automatic linking simply go to the SkVault config and set `enable_automatic_linking` to true (it is by default). Next set `balance_variable` to the variable you would like the registered economy to be linked with. Note: the only expressions that can be in the linked variable are %player%, %player's uuid%, and %uuid of player%. After setting that up, you're done! Plugins can now hook into your skript economy. Skript will also hook into your economy so you can use the `player's balance` expression within your own script instead of the variable you linked. 

With automatic linking you also have the option to set `economy_name` and `currency_decimal_places`

If you want more control over Vault requests to your economy head over to the [manual linking tutorial](https://github.com/OfficialDonut/SkVault/wiki/Manual-Linking-Tutorial)