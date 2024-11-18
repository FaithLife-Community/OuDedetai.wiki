## Verify That Wine Is Working

A simple test to verify wine is working is to run something like the following.

```
export WINEPREFIX=~/wine-test WINEDLLOVERRIDES='mscoree,mshtml='
Downloads/wine-devel_9.19-x86_64.AppImage notepad.exe
```