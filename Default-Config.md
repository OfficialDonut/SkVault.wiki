```
#Set automatic linking to true for simple automatic handling of Vault requests to your economy
#Set automatic linking to false if you want to be able to handle what happens when Vault requests something from your economy
#Skript uses the currency name and format while parsing your script so they must be predefined here
currency_name_singular: dollar
currency_name_plural: dollars
currency_format: $%number%
enable_automatic_linking: true
automatic_linking:
  balance_variable: '{balances::%player%}'
  economy_name: Cool Economy
  currency_decimal_places: 2
```