---
title: Requisitos
layout: sections
---

Antes de instalar y usar CoreFX, asegúrate de que tu sistema cumple estos requisitos.

> [!WARNING] No se recomienda combinar CoreFX con otros mods gráficos: puede romper el juego. Ten en cuenta que ENBSeries ya no tiene soporte ni de su desarrollador ni de CoreFX. Al usar CoreFX aceptas automáticamente estas reglas.

## Requisitos de hardware para Legacy

- Mínimo: NVIDIA GeForce RTX 2060 Super o AMD Radeon RX 5700
- Recomendado: NVIDIA GeForce RTX 3070 o AMD Radeon RX 6700 XT
- FXRT (trazado de rayos): una tarjeta gráfica con trazado de rayos por hardware, NVIDIA RTX o AMD Radeon RX 6000 y posteriores, y un controlador actualizado.
- DLSS: una tarjeta NVIDIA RTX. FSR y XeSS: Windows 11 y una tarjeta con Direct3D 12. DLSS Frame Generation: serie RTX 40 o posterior.

## Requisitos de hardware para Enhanced

- Mínimo con trazado de rayos: NVIDIA GeForce RTX 3060 o AMD Radeon RX 6600 XT
- Recomendado con trazado de rayos: NVIDIA GeForce RTX 4060 Ti o AMD Radeon RX 7700 XT
- FXPT (trazado de rutas): NVIDIA GeForce RTX 5070 Ti o AMD Radeon RX 9070 XT, o superior, con todas las opciones de trazado de rayos de los ajustes gráficos del juego al máximo.

## HDR (opcional, Legacy y Enhanced)

- Una pantalla compatible con HDR con «Use HDR» activado en la configuración de pantalla de Windows. CoreFX cambia el juego a una swapchain HDR10 (PQ / BT.2020).
- El HDR se activa en el menú **CoreFX Addon** (pestaña **HDR** > **HDR Mode**), no en el juego. Por defecto está en **Off**: ponlo en **On**. **Cambiarlo requiere reiniciar el juego.**
- **Solo Enhanced:** el HDR del juego debe estar **desactivado** y **DLSS activado**. CoreFX HDR y **DLSS Frame Generation** no pueden funcionar a la vez: Frame Generation presenta sus propios fotogramas sin pasar por la conversión HDR, y la imagen deja de actualizarse. Desactiva uno de los dos, o instala el [DLSS fix addon](https://github.com/clshortfuse/renodx/releases/download/snapshot/renodx-dlssfix.addon64) de RenoDX junto al ejecutable del juego.

## Software

- Juego base: una copia legítima de Grand Theft Auto V.
- **RageOpenV.asi (recomendado, Legacy y Enhanced Singleplayer):** un sustituto moderno de OpenIV.asi y OpenRPF.asi. Necesario para cargar mods desde la carpeta `mods`. (Descarga en [GTA5-Mods](https://www.gta5-mods.com/scripts/rageopenv))
- OpenIV.asi (Legacy Singleplayer, alternativa antigua): carga mods desde la carpeta `mods`. Viene con la [aplicación OpenIV](https://openiv.com/) y se puede instalar desde OpenIV > ASI Manager. Sustituido por RageOpenV.asi.
- OpenRPF.asi (Enhanced Singleplayer, alternativa antigua): carga mods desde la carpeta `mods`. (Descarga en [GTA5-Mods](https://www.gta5-mods.com/tools/openrpf-openiv-asi-for-gta-v-enhanced)). Sustituido por RageOpenV.asi.
- ScriptHookV y Asi Loader (Legacy y Enhanced Singleplayer): necesarios para que los scripts carguen bien. (Descarga en [dev-c.com](https://www.dev-c.com/gtav/scripthookv/)). El ASI Loader de Legacy es `dinput8.dll`; el de Enhanced es `xinput1_4.dll`.
- **CoreFX Package Installer:** viene incluido en los dos archivos Singleplayer y lo abre `Install.bat` por ti; no tienes que descargarlo ni ejecutarlo aparte. Instala el paquete `.oivs` directamente, sin necesidad de la aplicación OpenIV. (Página del proyecto: [GTA5-Mods](https://www.gta5-mods.com/tools/oiv-package-installer))
- **Nota para Legacy FiveM:** ese paquete no tiene instalador. Se copia a mano; consulta la guía de instalación de Legacy FiveM.

## Ajustes del juego necesarios

- **Shader Quality** y **Post FX** deben estar en **Ultra (máximo)** en los ajustes gráficos del juego. Es necesario para que carguen los shaders de CoreFX: con ajustes más bajos el juego usa otras variantes de shaders que CoreFX no reemplaza, y el mod se verá mal.
- Si los shaders de CoreFX no se están dibujando, aparece un aviso en pantalla: *"CoreFX: shaders not running"*. En el menú principal o en una pantalla de carga es normal. Si sigue mientras juegas, consulta **Ajustes de shaders > Avisos en pantalla**.
- **Solo Legacy:** Shader Quality tiene que estar en High o Very High, y Stereo 3D desactivado.

## Opcional

- FiveM (multijugador): CoreFX es compatible con plataformas multijugador.
- Microsoft Visual C++ Redistributable 14.40 o posterior (x64): necesario para Intel XeSS en Legacy. La mayoría de los PC ya lo tienen. (Descarga en [Microsoft](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist))
- Controladores gráficos: mantén actualizados los controladores de tu GPU.

## Licencia

- Cada archivo de CoreFX incluye `LICENSE.md` (la licencia de usuario final de CoreFX, versión 2.1) y `THIRD-PARTY-NOTICES.md`. Instalar o usar CoreFX significa aceptar esos términos; vale la pena leerlos antes de empezar. Los dos están en este sitio, en inglés: la [licencia](/license) y los [avisos de terceros](/third-party-notices).
- CoreFX se distribuye solo a través de la página de CoreFX en Patreon y de los enlaces publicados en [corefx.me](https://corefx.me). Las copias de cualquier otro sitio no tienen licencia para ti.
