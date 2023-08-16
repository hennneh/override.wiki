Upon login we're greeted by:

```shell
RELRO           STACK CANARY      NX            PIE             RPATH      RUNPATH      FILE
Partial RELRO   Canary found      NX enabled    No PIE          No RPATH   No RUNPATH   /home/users/level03/level03
```

Note that for this level there is a Canary and NX is enabled.

This time we're prompted again for a password that we do not have. Let's decompile the code:

```C
a
```