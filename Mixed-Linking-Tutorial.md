As of SkVault v1.1, request events will still be called when you have automatic linking enabled. This makes it possible to have automatic linking handle some events while other events are handled manually.

If automatic linking is enabled, listening for a request event manually will override the automatic linking for that event only. For example, you could have automatic linking handle everything except balance deposit requests:
```
#enable automatic linking
on script load:
    enable automatic vault linking with balance variable {balances::%player%}

on vault balance deposit request:
    add event-number to {balances::%player%}
    send "$%event-number% was deposited into your account!"
    return economy response with amount modified event-number, new balance {balances::%player%}, response type success, and error message "none"