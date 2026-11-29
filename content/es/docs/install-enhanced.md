---
title: Enhanced Singleplayer
layout: steps
---

## Requisitos

1. Descarga e instala [**ScriptHookV y Asi Loader**](https://www.dev-c.com/gtav/scripthookv/) compatibles con GTA V Enhanced (usa `xinput1_4.dll`). Para cargar la carpeta mods, instala [**RageOpenV.asi**](https://www.gta5-mods.com/scripts/rageopenv) (recomendado) o, como alternativa antigua, [**OpenRPF.asi**](https://www.gta5-mods.com/tools/openrpf-openiv-asi-for-gta-v-enhanced).
2. Añade **-noBattlEye** a los parámetros del launcher del juego.

## Instalar CoreFX {open}

1. Extrae el paquete descargado.
2. **Importante:** antes de instalar, quita cualquier archivo antiguo de ENBSeries o ReShade de la carpeta de GTA V Enhanced para evitar problemas de compatibilidad. Pueden llamarse `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi` o `ReShade.asi`.
3. Abre la carpeta `CoreFX` y ejecuta `Install.bat`. Se abre el **CoreFX Package Installer** con CoreFX ya cargado.
4. Haz clic en **Install**. Se abre una ventana de selección donde eliges qué instalar. El **mod base** y los **shaders de CoreFX** (ReShade más el **CoreFX Addon**) siempre se incluyen.
5. Marca los complementos opcionales que quieras:
   - **Classic Roads**: superficies de asfalto clásicas y más limpias.
   - **Sun Lens Flare**: elige **Star**, **Wide** o ninguno, con vistas previas de antes y después.
   - **Simple Camera** y **Rockstar Editor+**: el paquete **no los instala**. Se actualizan mucho más a menudo que CoreFX, así que marcarlos solo abre su página oficial de descarga al terminar la instalación. Los dos necesitan ScriptHookV.
6. Si se te pide, selecciona la carpeta de GTA 5 Enhanced. El mod base y tus opcionales se instalan en la carpeta `mods`; ReShade, `CoreFX.addon64` y la carpeta `CoreFX` van junto al ejecutable del juego.

> [!WARNING] **Muy importante:** **TIENES QUE** poner **Shader Quality** y **Post FX** en **Ultra** en los ajustes gráficos del juego. Es necesario para que carguen los shaders personalizados de CoreFX.

7. Pon el brillo del juego en torno al 40-50 %.
8. En el juego, pulsa **Page Up** para abrir el menú de ReShade y abre la ventana **CoreFX Addon**. Tiene una interfaz completa para activar y ajustar cada efecto, como el trazado de rayos, las nubes, los vehículos y la oclusión ambiental; la sección **Ajustes de shaders** tiene la lista completa.
9. Pulsa **Page Down** para activar o desactivar los shaders de ReShade.
10. **Opcional, HDR:** en la pestaña **HDR** del menú, pon **HDR Mode** en **On** (por defecto está en **Off**), asegúrate de que «Use HDR» de Windows está activado y reinicia el juego. Enhanced también necesita el HDR del juego **desactivado** y **DLSS activado**, y no puede funcionar junto con **DLSS Frame Generation**. Los detalles están en **Requisitos > HDR**.

## Actualizar desde un CoreFX anterior

1. Para conservar los ajustes del menú, copia antes `CoreFX\Presets\CoreFX.ini` de tu carpeta de GTA V Enhanced a un lugar seguro.
2. Quita la versión anterior: ejecuta `Uninstall.bat` y elige **Revert to Backup** para CoreFX, como en **Desinstalar CoreFX** más abajo.
3. Instala el paquete nuevo como en **Instalar CoreFX**.
4. Vuelve a poner `CoreFX.ini` en `CoreFX\Presets`. Los ajustes que añada la versión nueva empiezan con sus valores por defecto.
5. Después revisa otra vez los ajustes gráficos del juego: una actualización del juego puede restablecerlos.

## Comprobar que funciona

1. Al iniciar el juego, ReShade muestra un pequeño banner en la parte superior de la pantalla.
2. **Page Up** abre el overlay de ReShade con la ventana **CoreFX Addon** dentro.
3. Una vez en el mundo del juego, no queda ningún aviso naranja *CoreFX:* en pantalla. Si queda alguno, la sección **Solución de problemas** lo explica.
4. Con HDR activado, la pestaña HDR dice **HDR is ACTIVE**.

## Desinstalar CoreFX

1. Ejecuta `Uninstall.bat` en la carpeta `CoreFX`. El instalador se abre directamente en **Manage Mods**: selecciona **CoreFX** y elige **Revert to Backup** (o **Reset to Vanilla**). Esto quita el mod base, los shaders y los opcionales que hayas instalado.
