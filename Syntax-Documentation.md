## Summary
  * [Events](#events)
  * [Effects](#effects)
 
## Events
 
### On Vault Request - Balance Deposit (Return: economy response)
Called when Vault requests to deposit into a player's balance
 
```java
on vault deposit request:
    add event-number to {balances::%event-offlineplayer%}
    return economy response with amount modified event-number, new balance {balances::%event-offlineplayer%}, response type success, and error message "none"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [player] [bal[ance]] deposit request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
event-number
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Balance Withdraw (Return: economy response)
Called when Vault requests to withdraw from a player's balance
 
```java
on vault withdraw request:
    remove event-number from {balances::%event-offlineplayer%}
    return economy response with amount modified event-number, new balance {balances::%event-offlineplayer%}, response type success, and error message "none"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [player] [bal[ance]] withdraw request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
event-number
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Check Balance (Return: boolean)
Called when Vault requests to know if a player's balance is greater than a certain amount
 
```java
on vault check player balance request:
    if {balances::%event-offlineplayer%} is greater than event-number:
        return true
    else:
        return false
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] check [player] bal[ance] request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
event-number
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Create Account (Return: boolean)
Called when Vault requests to create a player economy account
 
```java
on vault create player account request:
    set {balances::%event-offlineplayer%} to 0
    return true
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] create [player] [eco[nomy]] account request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.1.5</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Currency Decimal Places (Return: number)
Called when Vault requests the number of decimals in the currency
 
```java
on vault currency decimals request:
    return 2
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [(number|amount) of] [currency] decimal[s] [places] request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
none
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Economy Enabled Status (Return: boolean)
Called when Vault requests the enabled status of the economy
 
```java
on vault enabled status request:
    return true
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [eco[nomy]] enabled [status] request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
none
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Economy Name (Return: string)
Called when Vault requests the economy name
 
```java
on vault economy name request:
    return "Cool Economy"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [eco[nomy]] name request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
none
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Format Number As Currency (Return: string)
Called when Vault requests a number to be formatted as currency
 
```java
on vault format currency request:
    return "$%event-number%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] format [[number as] currency] request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-number
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Has Account (Return: boolean)
Called when Vault requests to know if a player has an economy account
 
```java
on vault player has account request:
    if {balances::%event-offlineplayer%} is set:
        return true
    else:
        return false
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [player] has [eco[nomy]] account request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.1.5</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Player Balance (Return: number)
Called when Vault requests a player's balance
 
```java
on vault player balance request:
    return {balances::%event-offlineplayer%}
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [player] bal[ance] [value] request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Plural Currency Name (Return: string)
Called when Vault requests the plural currency name
 
```java
on vault plural currency name request:
    return "dollars"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] plural [currency] name request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
none
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Vault Request - Singular Currency Name (Return: string)
Called when Vault requests the singular currency name
 
```java
on vault singular currency name request:
    return "dollar"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] singular [currency] name request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
none
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>

## Effects
 
### Vault Automatic Linking - Currency Decimal Places
Sets currency decimal places for automatic Vault linking
 
```java
set automatic vault linking currency decimals to 2
```
<details><summary>Syntaxes</summary><p>
 
```java
set auto[matic] [vault] (linking|hooking) [currency] decimal[s] [places] to %number%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
</table>
 
---
 
### Vault Automatic Linking - Currency Format
Sets currency format for automatic Vault linking
 
```java
set automatic vault linking currency format to "$%%number%%"
```
<details><summary>Syntaxes</summary><p>
 
```java
set auto[matic] [vault] (linking|hooking) [currency] format to %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
</table>
 
---
 
### Vault Automatic Linking - Disable
Disables automatic Vault linking
 
```java
disable automatic vault linking
```
<details><summary>Syntaxes</summary><p>
 
```java
disable auto[matic] [vault] (linking|hooking)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
</table>
 
---
 
### Vault Automatic Linking - Economy Name
Sets economy name for automatic Vault linking
 
```java
set automatic vault linking economy name to "Cool Economy"
```
<details><summary>Syntaxes</summary><p>
 
```java
set auto[matic] [vault] (linking|hooking) eco[nomy] name to %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
</table>
 
---
 
### Vault Automatic Linking - Enable
Enables automatic Vault linking
 
```java
enable automatic vault linking with balance variable {balances::%player%}
```
<details><summary>Syntaxes</summary><p>
 
```java
enable auto[matic] [vault] (linking|hooking) (with|using) [bal[ance]] [var[iable]] %objects%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
</table>
 
---
 
### Vault Automatic Linking - Plural Currency Name
Sets plural currency name for automatic Vault linking
 
```java
set automatic vault linking plural currency name to "dollars"
```
<details><summary>Syntaxes</summary><p>
 
```java
set auto[matic] [vault] (linking|hooking) plural [currency] name to %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
</table>
 
---
 
### Vault Automatic Linking - Singular Currency Name
Sets singular currency name for automatic Vault linking
 
```java
set automatic vault linking singular currency name to "dollar"
```
<details><summary>Syntaxes</summary><p>
 
```java
set auto[matic] [vault] (linking|hooking) singular [currency] name to %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0.5</td>
</table>
 
---
 
### Vault Request - Return Economy Response
Returns an economy response to a request from vault
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
return [a] [new] eco[nomy] response [with] [amount [modified]] %number%, [new] [bal[ance]] %number%, [[response] type] (0¦success|1¦failure|2¦not implemented), [and] [error [message] %string% [to [the] [vault] request]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Vault Request - Return Value
Returns a value to a request from vault
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
return [value] %object% [to [the] [vault] request]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>