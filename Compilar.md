**Castellano** · [English](Building)

# Compilar

El mod está escrito en C# y se compila como DLL nativa de 32 bits con NativeAOT.

## Requisitos

- Windows 10/11.
- [.NET SDK 9](https://dotnet.microsoft.com/).
- Visual Studio 2022 con la carga de trabajo **«Desarrollo para el escritorio con C++»** (la necesitan NativeAOT
  para x86 y el compilador de C).

## Pasos

Desde **«x86 Native Tools Command Prompt for VS 2022»**, en la carpeta del repositorio:

```bat
mkdir src\SacredFix\obj
cl /nologo /c /O1 /GS- /Zl /W4 src\SacredFix\Native\early.c /Fosrc\SacredFix\obj\early.obj
set "PATH=%PATH%;%ProgramFiles(x86)%\Microsoft Visual Studio\Installer"
dotnet publish src\SacredFix\SacredFix.csproj -c Release
```

1. Crea la carpeta para el objeto nativo.
2. Compila `early.c`, el punto de entrada nativo de la DLL (aplica algunos arreglos antes de que el juego cree su
   ventana).
3. Añade al PATH la carpeta de `vswhere.exe`, que NativeAOT usa para encontrar Visual Studio.
4. Compila. El resultado es `ddraw.dll`, en la carpeta `publish` dentro de `src\SacredFix\bin`.

Para probarlo, copia `ddraw.dll` y `src\SacredFix\SacredFix.ini` en la carpeta del juego.

## Estructura del código

| Carpeta | Contenido |
|---|---|
| `src/SacredFix/Core` | Arranque, configuración, registro y utilidades de memoria |
| `src/SacredFix/Patches` | Parches del ejecutable (panorámico, caché, nombres con Alt…) |
| `src/SacredFix/Proxy` | La DLL que sustituye a `ddraw.dll`: interfaz, minimapa, buffos, teclas… |
| `src/SacredFix/Proxy/D9` | El motor gráfico (Direct3D 11 y 9) y el menú de opciones |
| `src/SacredFix/Native` | `early.c` (punto de entrada nativo) y llamadas a Windows |
