Manual linking is for users who want to be able to fully control what happens when Vault requests something from their economy. It is still very simple but requires more setup than automatic linking. Manual linking is enabled by default but if you enabled automatic linking previously in the script make sure to disable it using the disable effect:  
`disable auto[matic] [vault] (linking|hooking)`

Manual linking revolves around listening for Vault request events and returning something to the requests. The format of your setup will be 
```
on vault <something> request:
    return <something> to the request
```

There are two types of Vault request events: one type expects you to return a simple value to the request (such as a number) and the other type expects you to return an _economy response_ to the request. An economy response gives Vault information about the actions you took upon receiving a request. 

**Events with simple value returns:**  
On the syntax page, these events will have (Return: number/boolean/string) in their title. The syntax for returning a value in these events is `return [value] %object% [to [the] [vault] request]`  
For example:
```
on vault player balance request:
    return {balances::%player%}
```

**Events with economy response returns:**  
On the syntax page, these events will have (Return: economy response) in their title. The syntax for returning a value in these events is `return [a] [new] eco[nomy] response [with] [amount [modified]] %number%, [new] [bal[ance]] %number%, [[response] type] (0¦success|1¦failure|2¦not implemented), [and] [error [message] %string% [to [the] [vault] request]`  
For example:
```
on vault balance deposit request:
    add event-number to {balances::%player%}
    return economy response with amount modified event-number, new balance {balances::%player%}, response type success, and error message "none"
```

The complete list of request events is available on the syntax page. If a plugin tells Vault to request something that you have not setup a request event for, an error is sent to console (e.g. you don't listen to the balance request event and a plugin tries to get a player's balance). Do not panic! Simply look for this line in the error:
```
#!#! Stack trace:
#!#! java.lang.UnsupportedOperationException: BalanceRequest
```
It will tell you what request was made that you did not have an event for, in this case, `BalanceRequest`. To prevent the error from showing up again simply add the event.

If you feel that this is too complicated head over to the [automatic linking tutorial](https://github.com/OfficialDonut/SkVault/wiki/Automatic-Linking-Tutorial) 