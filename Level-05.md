```C
int __cdecl main(int argc, const char **argv, const char **envp)
{
  int result; // eax
  char v4[100]; // [esp+28h] [ebp-70h] BYREF
  unsigned int i; // [esp+8Ch] [ebp-Ch]

  i = 0;
  fgets(v4, 100, stdin);
  for ( i = 0; i < strlen(v4); ++i )
  {
    if ( v4[i] > 64 && v4[i] <= 90 )
      v4[i] ^= 0x20u;
  }
  printf(v4);
  exit(0);
  _libc_csu_init();
  return result;
}
```

```shell
                                               -134415680
whoami
level06
cat /home/users/level06/.pass
h4GtNnaMs2kZFN92ymTr2DcJHAzMfzLW25Ep59mq
```