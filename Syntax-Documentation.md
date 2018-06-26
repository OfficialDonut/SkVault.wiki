## Summary
  * [Events](#events)
  * [Effects](#effects)
 
## Events
 
### On Vault Request - Balance Deposit (Return: economy response)
Called when Vault requests to deposit into a player's balance
 
```java
on vault deposit request:
    add event-number to {balances::%player%}
    return economy response with amount modified event-number, new balance {balances::%player%}, response type success, and error message "none"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [player] [bal[ance]] deposit request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-number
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
 
### On Vault Request - Balance Withdraw (Return: economy response)
Called when Vault requests to withdraw from a player's balance
 
```java
on vault withdraw request:
    remove event-number to {balances::%player%}
    return economy response with amount modified event-number, new balance {balances::%player%}, response type success, and error message "none"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [vault] [player] [bal[ance]] withdraw request
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-number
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
 
### On Vault Request - Check Balance (Return: boolean)
Called when Vault requests to know if a player's balance is greater than a certain amount
 
```java
on vault check player balance request:
    if {balances::%player%} is greater than event-number:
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
 
### On Vault Request - Player Balance (Return: number)
Called when Vault requests a player's balance
 
```java
on vault player balance request:
    return {balances::%player%}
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

## Effects
 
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