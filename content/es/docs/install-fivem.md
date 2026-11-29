---
title: Legacy FiveM
layout: steps
---

> [!NOTE]
> **Esta versión requiere el nivel de 5 $ de Patreon.** No hay instalador: el paquete se copia a mano, y tiene que ir a **dos** ubicaciones.

## Requisitos

1. **Importante:** si antes instalaste versiones antiguas de CoreFX, tienes que quitar todos los shaders de la carpeta `FiveM.app\citizen\common\shaders\win32_40_final`.
2. Quita cualquier archivo antiguo de ENBSeries o ReShade de la carpeta `plugins` de FiveM *y* de la carpeta raíz de GTA V. Pueden llamarse `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi` o `ReShade.asi`. CoreFX trae su propia versión de ReShade, solo en la carpeta `plugins`. El `d3d12.dll` de CoreFX Singleplayer puede quedarse si juegas a esa versión en el mismo juego.

## Qué hay en el paquete

Una vez extraída, la carpeta `CoreFX` contiene dos carpetas con el nombre del lugar al que va su contenido. No hay nada automático: copias cada una a su destino.
- `FiveM Application Data\`
   - `mods\aa_corefxPack.rpf`: el mod base. Obligatorio.
   - `mods\ao_corefxRoads.rpf`: **Classic Roads, opcional.** Omite este archivo si no quieres las texturas de carretera; es con diferencia el archivo más grande del paquete.
   - `plugins\`: `dxgi.dll`, `CoreFX.addon64`, `CoreFX\`, `reshade-shaders\` y `ReShade.ini`.
- `GTA 5 Root Folder\`: los mismos archivos sin el `dxgi.dll` de ReShade, para tu carpeta de instalación real de GTA V.

## Instalar CoreFX {open}

1. Extrae el paquete descargado.
2. Copia el contenido de `CoreFX\FiveM Application Data\` en tu carpeta **FiveM Application Data**, de modo que `mods\` y `plugins\` se combinen con las que ya hay. (Deja fuera `ao_corefxRoads.rpf` si no quieres Classic Roads).
3. Copia el contenido de `CoreFX\GTA 5 Root Folder\` en tu **carpeta raíz de GTA V**, la que contiene `GTA5.exe`.

> [!WARNING] **Las dos copias son obligatorias.** La carpeta `plugins` de FiveM recibe todo, incluido el `dxgi.dll` de ReShade. La carpeta raíz de GTA V recibe todo excepto esa DLL.

4. Inicia FiveM y pon el brillo del juego en torno al 40-50 %.

> [!WARNING] Es muy importante tener DirectX 11 activado y PostFX y Shader Quality en Ultra en los ajustes del juego, para evitar fallos visuales y activar las nuevas funciones de los shaders. Esto también arregla las noches demasiado oscuras en algunos climas, por cómo interactúa CoreFX con los shaders.

5. En el juego, pulsa **Page Up** para abrir el menú de ReShade y abre la ventana **CoreFX Addon**: ahí están todos los ajustes de CoreFX. Pulsa **Page Down** para activar o desactivar los efectos de ReShade. La sección **Ajustes de shaders** explica qué contiene el menú.

## Actualizar desde un CoreFX anterior

1. Para conservar los ajustes del menú, copia antes `plugins\CoreFX\Presets\CoreFX.ini` a un lugar seguro.
2. Quita la versión anterior como en **Desinstalar CoreFX** más abajo, tanto de las carpetas de FiveM como de la carpeta raíz de GTA V.
3. Copia el paquete nuevo como en **Instalar CoreFX**. Copiar encima de los archivos antiguos puede dejar algunos que la versión nueva ya no usa.
4. Vuelve a poner `CoreFX.ini` en `plugins\CoreFX\Presets`. Los ajustes que añada la versión nueva empiezan con sus valores por defecto.

## Comprobar que funciona

1. Al iniciar el juego, ReShade muestra un pequeño banner en la parte superior de la pantalla.
2. **Page Up** abre el overlay de ReShade con la ventana **CoreFX Addon** dentro.
3. Una vez en el mundo del juego, no queda ningún aviso naranja *CoreFX:* en pantalla. Si queda alguno, la sección **Solución de problemas** lo explica.
4. Upscaling > Anti-Aliasing: la línea **Running now** dice qué está dibujando el fotograma. Con FXRT activado, la pestaña Ray Tracing no muestra ningún aviso de FXRT.
5. Con HDR activado, la pestaña HDR dice **HDR is ACTIVE**.
6. En FiveM, compruébalo en un servidor que sepas que funciona sin su propio recurso de clima: los archivos de clima de un servidor pueden reemplazar los de CoreFX.

## Desinstalar CoreFX

1. Borra `aa_corefxPack.rpf` y `ao_corefxRoads.rpf` de la carpeta `mods` de tu directorio FiveM Application Data.
2. Borra los archivos que copiaste en la carpeta `plugins` de FiveM: `dxgi.dll`, `CoreFX.addon64`, `ReShade.ini` y las carpetas `CoreFX` y `reshade-shaders`.
3. Borra también `CoreFX.addon64`, `ReShade.ini` y las carpetas `CoreFX` y `reshade-shaders` de tu carpeta raíz de GTA V, salvo que también uses CoreFX Singleplayer ahí.
4. Reinicia FiveM.

## Solución de problemas

- **Error "ReShade Blocked"**
   - Si FiveM se cierra o bloquea ReShade (versión 5 o superior), pulsa **F8** en el menú principal de FiveM para ver el registro.
   - Busca un mensaje de error que empiece por `script:reshade Blocked load of ReShade version 5 or higher...` seguido de un ID concreto.
   - Abre `CitizenFX.ini` en tu carpeta FiveM Application Data.
   - Añade la siguiente sección al final del archivo, sustituyendo `ID:XXXXXX` por el ID exacto de tu registro:

```
[Addons]
ReShade5=ID:XXXXXX acknowledged that ReShade 5.x has a bug that will lead to game crashes
```
