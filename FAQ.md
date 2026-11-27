### `AuthError`

The token is dead, logging out of SKPORT ends it for example. Get a new one, see [[Getting Started]].

### `NoRoleError`

No Endfield account is bound to that SKPORT login, or the `uid` you passed isn't one of them. `await client.roles()`
lists what's there.

### `UnknownCharacter`

That operator isn't on the account. It also suggests a name if you made a typo.

### Pulls take forever

SKPORT gives five pulls a page. Save the history and use `since=` after that, see [[Pull History]].

### My old pulls disappeared

The server stops listing old pulls after a while. Keep a saved file and top it up, it keeps everything you've
fetched.

### `AlreadyCheckedIn` but I didn't check in

Something else did, like the SKPORT app or another script. It only shows up when today is really claimed.

### Enka only shows 4 operators

That's the in-game showcase, it's all Enka can see. Use a SKPORT card for everyone, see [[Enka and Final Stats]].

### `MissingGameData` after a patch

Enka hasn't added the new stuff yet. It fixes itself when they do.

### Can I get SKPORT's raw json?

`raw=True` on any method.

### Logging requests

`akef.Client(token, debug=True)` logs every request (path, status, time) to the `akef` logger. Query strings are
never logged since they can hold tokens.

### Found a bug?

[Open an issue](https://github.com/ShresthVaibhav/akef/issues) with what you called and the error.
