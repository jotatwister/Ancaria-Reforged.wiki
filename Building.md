[Castellano](Compilar) · **English**

# Building

The mod is written in C# and built as a native 32-bit DLL with NativeAOT.

## Requirements

- Windows 10/11.
- [.NET SDK 9](https://dotnet.microsoft.com/).
- Visual Studio 2022 with the **"Desktop development with C++"** workload (needed by NativeAOT for x86 and the C
  compiler).

## Steps

From the **"x86 Native Tools Command Prompt for VS 2022"**, in the repository folder:

```bat
mkdir src\SacredFix\obj
cl /nologo /c /O1 /GS- /Zl /W4 src\SacredFix\Native\early.c /Fosrc\SacredFix\obj\early.obj
set "PATH=%PATH%;%ProgramFiles(x86)%\Microsoft Visual Studio\Installer"
dotnet publish src\SacredFix\SacredFix.csproj -c Release
```

1. Creates the folder for the native object.
2. Compiles `early.c`, the DLL's native entry point (it applies some fixes before the game creates its window).
3. Adds the `vswhere.exe` folder to the PATH, which NativeAOT uses to find Visual Studio.
4. Builds. The output is `ddraw.dll`, in the `publish` folder inside `src\SacredFix\bin`.

To test it, copy `ddraw.dll` and `src\SacredFix\SacredFix.ini` into the game folder.

## Code layout

| Folder | Contents |
|---|---|
| `src/SacredFix/Core` | Startup, settings, log and memory utilities |
| `src/SacredFix/Patches` | Executable patches (widescreen, cache, Alt names...) |
| `src/SacredFix/Proxy` | The DLL that replaces `ddraw.dll`: interface, minimap, buffs, keys... |
| `src/SacredFix/Proxy/D9` | The renderer (Direct3D 11 and 9) and the options menu |
| `src/SacredFix/Native` | `early.c` (native entry point) and Windows calls |

The code comments are in Spanish.
