---
title: Legacy Singleplayer
layout: steps
---

## Requisitos

1. Descarga e instala [**ScriptHookV y Asi Loader**](https://www.dev-c.com/gtav/scripthookv/) compatibles con GTA V Legacy (usa `dinput8.dll`). Para cargar la carpeta mods, instala [**RageOpenV.asi**](https://www.gta5-mods.com/scripts/rageopenv) (recomendado) o, como alternativa antigua, **OpenIV.asi** desde la [aplicación OpenIV](https://openiv.com/) (OpenIV > ASI Manager).
2. Añade `-noBattlEye` a los parámetros del launcher del juego.
3. **Importante:** primero quita cualquier archivo antiguo de ENBSeries o ReShade de la carpeta raíz de GTA V. Pueden llamarse `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi` o `ReShade.asi`. CoreFX instala su propia versión de ReShade y dos copias entrarán en conflicto.

## Instalar CoreFX {open}

1. Extrae el paquete descargado.
2. Abre la carpeta `CoreFX` y ejecuta `Install.bat`. Se abre el **CoreFX Package Installer** con CoreFX ya cargado.
3. Haz clic en **Install**. Se abre una ventana de selección donde eliges qué instalar. El **mod base** y los **shaders de CoreFX** (ReShade más el **CoreFX Addon**) siempre se incluyen.
4. Marca los complementos opcionales que quieras:
   - **Classic Roads**: superficies de asfalto clásicas y más limpias.
   - **Sun Lens Flare**: elige **Star**, **Wide** o ninguno, con vistas previas de antes y después.
   - **Simple Camera** y **Rockstar Editor+**: el paquete **no los instala**. Se actualizan mucho más a menudo que CoreFX, así que marcarlos solo abre su página oficial de descarga al terminar la instalación. Los dos necesitan ScriptHookV.
5. Si se te pide, selecciona la carpeta de GTA 5 Legacy. El mod base y tus opcionales se instalan en la carpeta `mods`; ReShade, `CoreFX.addon64` y la carpeta `CoreFX` van junto al ejecutable del juego.

> [!WARNING] Es muy importante tener DirectX 11 activado y PostFX y Shader Quality en Ultra en los ajustes del juego, para evitar fallos visuales y activar las nuevas funciones de los shaders. Esto también arregla las noches demasiado oscuras en algunos climas, por cómo interactúa CoreFX con los shaders.

6. Inicia GTA V y pon el brillo del juego en torno al 40-50 %.
7. En el juego, pulsa **Page Up** para abrir el menú de ReShade y abre la ventana **CoreFX Addon**: ahí están todos los ajustes de CoreFX. Pulsa **Page Down** para activar o desactivar los efectos de ReShade. La sección **Ajustes de shaders** explica qué contiene el menú.
8. Si no pasa nada al pulsar **Page Up**, cambia el nombre de `d3d12.dll` en la carpeta del juego a `dxgi.dll` y vuelve a iniciar el juego.

## Actualizar desde un CoreFX anterior

1. Para conservar los ajustes del menú, copia antes `CoreFX\Presets\CoreFX.ini` de tu carpeta de GTA V Legacy a un lugar seguro.
2. Quita la versión anterior: ejecuta `Uninstall.bat` y elige **Revert to Backup** para CoreFX, como en **Desinstalar CoreFX** más abajo.
3. Instala el paquete nuevo como en **Instalar CoreFX**.
4. Vuelve a poner `CoreFX.ini` en `CoreFX\Presets`. Los ajustes que añada la versión nueva empiezan con sus valores por defecto.
5. Después revisa otra vez los ajustes gráficos del juego: una actualización del juego puede restablecerlos.

## Comprobar que funciona

1. Al iniciar el juego, ReShade muestra un pequeño banner en la parte superior de la pantalla.
2. **Page Up** abre el overlay de ReShade con la ventana **CoreFX Addon** dentro.
3. Una vez en el mundo del juego, no queda ningún aviso naranja *CoreFX:* en pantalla. Si queda alguno, la sección **Solución de problemas** lo explica.
4. Upscaling > Anti-Aliasing: la línea **Running now** dice qué está dibujando el fotograma. Con FXRT activado, la pestaña Ray Tracing no muestra ningún aviso de FXRT.
5. Con HDR activado, la pestaña HDR dice **HDR is ACTIVE**.

## Desinstalar CoreFX

1. Ejecuta `Uninstall.bat` en la carpeta `CoreFX`. El instalador se abre directamente en **Manage Mods**: selecciona **CoreFX** y elige **Revert to Backup** (o **Reset to Vanilla**). Esto quita el mod base, los shaders y los opcionales que hayas instalado.
