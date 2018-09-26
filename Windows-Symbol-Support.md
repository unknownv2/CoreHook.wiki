
## Downloading Symbols Automatically With a Debugger

You can use a debugger such as Visual Studio or WindDbg to automatically download symbol files (PDBs) to your specified cache folder.

## Downloading Symbols Manually
You can also download the **PDB** files for a **DLL** or **EXE** manually using the **SymChk** tool.

An example on how to download the symbols for the `kernel32.dll`:

```
symchk C:\Windows\System32\kernel32.dll /s C:\SymbolCache /v
```

To download symbols for the entire directory, you can run:

```
symchk /r C:\Windows\System32\ /s srv*C:\SymbolCache*https://msdl.microsoft.com/downloads/symbols
```
The `/v (verbose output mode)` switch gives you more information about the downloaded file.

## Suggested Readings and References

* https://docs.microsoft.com/en-us/windows-hardware/drivers/debugger/using-symchk
* https://docs.microsoft.com/en-us/windows/desktop/dxtecharts/debugging-with-symbols