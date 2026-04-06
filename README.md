# pawn-plus-hooks

[![sampctl](https://shields.southcla.ws/badge/sampctl-pawn--plus--hooks-2f2f2f.svg?style=for-the-badge)](https://github.com/AGraber/pawn-plus-hooks)

## Installation

Simply install to your project:

```bash
sampctl package install AGraber/pawn-plus-commands
```

Include in your code and begin using the library:

```pawn
#include <PawnPlusCMD>
```

## Usage

In order to have each hook have his own unique name, you need to include the library everytime you're hooking a same callback again, for example:

>![WARNING]  
> You will not receive an error if you hook the same callback twice without including the library again, but only one hook will be executed.  
> You will also not receive an error if you don't use the exact same hook signature, be careful to use the correct one for each callback.

```pawn
#include <pp-hooks>
hook OnPlayerEnterDynArea(playerid, areaid)
{
    new string[145];
    format(string, sizeof string, "You entered area id %d", areaid);
    SendClientMessage(playerid, -1, string);
}


#include <pp-hooks>
hook OnPlayerEnterDynArea(playerid, areaid)
{
    printf("playerid %d entered areaid %d", playerid, areaid);
}

hook native SetPlayerPos(playerid, Float:x, Float:y, Float:z)
{
    // Not recursive: calls next hook or the native
    return SetPlayerPos(playerid, x, y, z + 1.0);
}

hook ret OnPlayerUpdate(&ret, playerid)
{
    if(IsPlayerCheating(playerid))
    {
        // set return to 0 to desync
        ret = 0;
        // return non-zero to use that ret value
        return 1;
    }
}
```

You can change the default hook method (used by the `hook` and `hook public` macros) by defining `PP_DEFAULT_PUBLIC_HOOK_METHOD` to the desired method.

If the hook returns a non-zero value, the following hooks and the base callback won't be executed and that value (or the one at ret if it's a `ret` hook) will be returned.

### Migrating from y_hooks

For y_hooks users, the main difference is how returned values are used. In y_hooks, you could use Y_HOOKS_CONTINUE_x and Y_HOOKS_BREAK_x to control the flow of hooks.  
In pawn-plus-hooks, when you return 0 it continues, when you return 1 it breaks, and you have to use `ret = x` + `return 0`  in order to emulate Y_HOOKS_CONTINUE_x or `ret = x` + `return 1` to emulate Y_HOOKS_BREAK_x.

Example:

**Y_HOOKS_CONTINUE_0:**

```c
hook ret function(&ret, args)
{
  ret = 0;
  return 0;
}
```

**Y_HOOKS_CONTINUE_1:**

```c
hook ret function(&ret, args)
{
  ret = 1;
  return 0;
}
```

**Y_HOOKS_BREAK_0:**

```c
hook ret function(&ret, args)
{
  ret = 0;
  return 1;
}
```

**Y_HOOKS_BREAK_1:**

```c
hook ret function(&ret, args)
{
  ret = 1;
  return 1;
}
```

## Thanks

- Y_Less: YSI macros used for reference
- IllidanS4: PawnPlus
