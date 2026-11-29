---
title: Solución de problemas
layout: steps
---

Busca abajo lo que ves. Cuando algo va mal, CoreFX normalmente lo dice él mismo: un aviso naranja en pantalla o una línea en su menú. Esos mensajes aparecen en inglés, y en esta página están citados palabra por palabra para que puedas encontrarlos.

¿Sigues atascado? Pregunta en nuestro [Discord](https://discord.gg/jK4SRmBqYt) y lleva lo que indica **Pedir ayuda** al final.

## Comprueba esto primero {open}

1. **Shader Quality** y **Post FX** están al máximo en los ajustes gráficos del juego (en Legacy, Shader Quality en High o Very High, y Stereo 3D desactivado). Con ajustes más bajos el juego usa shaders que CoreFX no reemplaza.
2. Solo está instalado el ReShade de CoreFX. Quita cualquier otro archivo de ReShade o ENBSeries: `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi`, `ReShade.asi` que no vinieran con CoreFX.
3. Tu CoreFX es el hecho para tu versión del juego. Una actualización del juego puede cambiar sus shaders, y entonces CoreFX necesita su propia actualización.
4. No hay ningún otro mod gráfico, de clima o de escalado instalado junto a CoreFX.
5. Tu controlador gráfico está actualizado.

## Page Up no hace nada / no aparece el overlay de ReShade

- Al iniciar el juego, ReShade muestra un pequeño banner en la parte superior de la pantalla. Sin banner, ReShade no cargó: comprueba que su archivo está junto a `GTA5.exe` (en FiveM, en la carpeta `plugins` como `dxgi.dll`).
- **Legacy Singleplayer:** cambia el nombre de `d3d12.dll` en la carpeta del juego a `dxgi.dll` y vuelve a iniciar el juego.
- Puede que otra herramienta esté usando Page Up. Los ajustes del propio overlay de ReShade te permiten cambiar la tecla.

## El juego se ve como el original, o se ve mal

- **"CoreFX: shaders not running"**: normal en el menú principal y en las pantallas de carga. Si sigue mientras juegas, revisa los ajustes gráficos de **Comprueba esto primero** y reinicia el juego. Si eso está bien, lo más probable es que una actualización del juego haya cambiado sus shaders: actualiza CoreFX.
- **"CoreFX: its weather files are not loaded"**: los climas del juego no son los de CoreFX, así que el cielo, las nubes, la luz y los colores se ven mal. En singleplayer, vuelve a instalar CoreFX después de cualquier otro mod que cambie los archivos de clima. En FiveM los climas vienen del servidor: un servidor sin el recurso de CoreFX, o con otro recurso de clima, muestra esto.
- **"CoreFX: this weather is not CoreFX's"**: los climas de CoreFX están cargados, pero otro mod o recurso de FiveM reemplaza algunos, y este es uno de ellos. Puede verse mal hasta que cambie el clima.
- **"CoreFX: can't read the game's camera"** (Legacy): otro mod cambia cómo renderiza el juego, casi siempre otro mod de escalado. TAA, DLSS, FSR, XeSS, FXRT, las nubes, el humo y el desenfoque de movimiento quedan desactivados hasta que lo quites y reinicies.
- Noches muy oscuras en algunos climas: los mismos ajustes gráficos lo arreglan, y CoreFX está ajustado para un brillo del juego en torno al 40-50 %.

## La imagen se ve borrosa o suave

- **Legacy:** desactiva MSAA, TXAA y FXAA del juego y deja que el Anti-Aliasing de CoreFX haga el trabajo. MSAA encima de TAA, DLSS, FSR o XeSS vuelve borrosa toda la imagen en algunos PC; CoreFX muestra un aviso breve cuando ve los dos juntos.
- Sube el **Sharpness** bajo Anti-Aliasing, o prueba otro **Preset** de DLSS.
- Si el Frame Scaling del juego está por debajo de 1.000, la imagen se está escalando. La nitidez de las texturas para un Frame Scaling nuevo solo se aplica después de reiniciar.
- ¿No te gusta el desenfoque de movimiento? Camera > Motion Blur en el menú (en Enhanced, Motion Blur Strength a 0 o el ajuste propio del juego).

## Tasa de fotogramas baja, o cae y se queda baja

- Cada ajuste del menú muestra su coste: Free, Low, Medium, High, Extreme, o Saves para los que hacen el juego más rápido. Empieza por los High y Extreme: Ray Tracing (FXRT, FXPT), Volumetric Clouds y Volumetric Smoke.
- Activa **Performance Mode** en la pestaña Ray Tracing y **Performance Mode** en Sky > Volumetric Clouds.
- **Options > Video Memory** muestra cuánta memoria de vídeo usa el juego. Si dice que el juego se pasa de su presupuesto, la tasa de fotogramas se resiente hasta que se libere memoria: baja los ajustes de texturas o desactiva funciones.
- **Legacy:** deja **Fit Texture Budget to VRAM** activado (por defecto). Impide que las texturas del juego y CoreFX juntos desborden la tarjeta, que es lo que hace que la tasa de fotogramas caiga y no se recupere. En una tarjeta de 4 GB significa que el control Extended Texture Budget de FiveM no tiene efecto.
- **Low Latency** cuesta fotogramas en este juego: alrededor de un sexto menos a cambio de alrededor de un tercio menos de retraso. Déjalo desactivado si te importa más la tasa de fotogramas.
- En Legacy, DLSS, FSR o XeSS con Frame Scaling por debajo de 1.000 renderizan más pequeño y normalmente suben la tasa de fotogramas. La generación de fotogramas funciona mejor a partir de unos 60 fps.

## DLSS, FSR o XeSS no arranca (Legacy)

La línea **Running now** bajo Anti-Aliasing dice qué dibujó realmente el último fotograma. Si el método que elegiste no puede funcionar, dice por qué y TAA toma el relevo.
- **DLSS** necesita una tarjeta NVIDIA RTX y un controlador reciente.
- **FSR** necesita Windows 11 y una tarjeta con Direct3D 12.
- **XeSS** necesita lo mismo, más el [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) 14.40 o posterior (x64).
- Conserva la carpeta `CoreFX\Libraries` que instala el paquete: ahí están los archivos de DLSS, FSR y XeSS.

## La generación de fotogramas no arranca (Legacy)

- Pon el **Screen Type** del juego en **Windowed Borderless**. La pantalla completa exclusiva no funciona con ella.
- Si el menú dice que la swap chain **could not be made**, desactiva las **Optimizaciones para juegos en ventana** de Windows 11 (Configuración de Windows > Sistema > Pantalla > Gráficos > Configuración de gráficos avanzada, o solo para GTA5.exe en la lista de aplicaciones de ahí) y reinicia el juego.
- La generación de fotogramas de **NVIDIA DLSS** necesita una tarjeta de la serie RTX 40 o posterior y un controlador reciente. AMD FSR e Intel XeSS funcionan en cualquier tarjeta reciente.
- La generación de fotogramas de **Intel XeSS** no funciona mientras RivaTuner Statistics Server (RTSS, también parte de MSI Afterburner) está en ejecución: su overlay cierra el juego por culpa de ella. Cierra RTSS, o usa la generación de fotogramas de AMD FSR, que sí funciona con él.
- Se pausa mientras el menú está abierto, y necesita el ReShade que viene con CoreFX (consulta el siguiente punto).

## "CoreFX: this is not CoreFX's ReShade"

CoreFX está funcionando dentro de un ReShade que no es el suyo, normalmente uno instalado a mano o por otro mod. Algunas partes de CoreFX necesitan su propia versión: sus efectos de ReShade no cargan y, en Legacy, la generación de fotogramas no funciona. Vuelve a instalar CoreFX, o vuelve a poner los archivos de ReShade que instala, y quita el otro ReShade.

## FXRT, FXPT o un denoiser no arranca

- **"CoreFX: FXRT could not start"** (Legacy): el aviso dice por qué. FXRT necesita trazado de rayos por hardware (NVIDIA RTX, o Radeon RX 6000 y posteriores) y un controlador actualizado. Mientras tanto se usa la iluminación propia del juego; pon Ray Tracing en Vanilla para quitar el aviso.
- **"CoreFX: turn off Reflection MSAA for ray-traced Reflections"** (Legacy): los Reflections de FXRT están activados, y también el Reflection MSAA del juego. Con él activado no pueden usar el mapa de reflejos del juego, así que gran parte de lo que muestran se vuelve gris, casi en blanco y negro. Desactiva Reflection MSAA en Settings > Graphics del juego: solo suaviza el mapa de reflejos propio del juego, que FXRT reemplaza.
- **FXPT** (Enhanced) necesita el trazado de rayos activado y todas las opciones de trazado de rayos de los ajustes gráficos del juego al máximo. Con ajustes más bajos, partes de él funcionan como las del juego.
- **Ray Reconstruction** necesita una tarjeta RTX y DLSS seleccionado en los ajustes gráficos del juego. **FSR Ray Regeneration** necesita una tarjeta Radeon RX 9000 con Windows 11. Si alguno no puede arrancar, NRD hace el denoising hasta que se reinicie el juego, y el menú lo indica.
- **"CoreFX: ray tracing is partly running on the game's own shaders"** (Enhanced): FXPT está activado, pero tu tarjeta gráfica o tu ajuste de trazado de rayos del juego usa algunos shaders de los que CoreFX aún no tiene versión. Esas partes funcionan como las del juego. Pon Ray Tracing en Vanilla para quitarlo.

## El HDR no se activa, o la imagen se congela

- Activa «Use HDR» de Windows en la pantalla donde está el juego, pon **HDR Mode** en **On** en la pestaña HDR y **reinicia el juego**. La pestaña dice si el HDR está activo en esta sesión.
- **Enhanced:** el HDR del juego debe estar desactivado y DLSS activado.
- **"CoreFX: DLSS Frame Generation conflicts with HDR"** (Enhanced): con los dos activados, la imagen deja de actualizarse. Instala el [DLSS fix addon](https://github.com/clshortfuse/renodx/releases/download/snapshot/renodx-dlssfix.addon64) de RenoDX junto al ejecutable del juego, o desactiva uno de los dos.

## FiveM

- **"CoreFX: the Singleplayer edition does not run in FiveM"**: el addon de Legacy Singleplayer está en tu carpeta `plugins` de FiveM. Ahí se queda desactivado. Instala en su lugar el paquete Legacy FiveM.
- **"ReShade Blocked"**: pulsa **F8** en el menú principal de FiveM y busca la línea que empieza por `script:reshade Blocked load of ReShade version 5 or higher`, con un ID detrás. Abre `CitizenFX.ini` en tu carpeta FiveM Application Data y añade esto, con tu ID en lugar de `ID:XXXXXX`:

```
[Addons]
ReShade5=ID:XXXXXX acknowledged that ReShade 5.x has a bug that will lead to game crashes
```

- Los servidores con **Pure Mode** obligatorio no permiten CoreFX.
- Las versiones antiguas de CoreFX ponían shaders en `FiveM.app\citizen\common\shaders\win32_40_final`. Quítalos antes de instalar esta.

## El juego se cierra

- Primero quita todo lo demás: otros archivos de ReShade o ENB, otros mods gráficos o de escalado, mods ASI que quizá no estén actualizados para tu versión del juego (ScriptHookV y los trainers dejan de funcionar tras las actualizaciones del juego). Luego vuelve a añadirlos de uno en uno.
- Legacy con la generación de fotogramas de Intel XeSS: cierra el overlay de RTSS / MSI Afterburner (consulta **La generación de fotogramas no arranca**).
- Desactiva las funciones High y Extreme para ver si alguna es la causa, y luego vuelve a activarlas.
- En FiveM, guarda el informe de error que FiveM ofrece guardar y envíanoslo con los registros de abajo.

## Ajustes: restablecer, menú vacío, archivos dañados

- **Reset all** bajo las pestañas del menú devuelve todos los ajustes a sus valores por defecto. Tus ajustes se guardan en `CoreFX\Presets\CoreFX.ini`; borrar ese archivo hace lo mismo.
- **"CoreFX: settings not loaded - no UI settings"** o **"CoreFX: the add-on's shader pack is missing or damaged."**: `CoreFX.addon64` está dañado o incompleto. Vuelve a instalar CoreFX desde el paquete que descargaste de nosotros.
- **Hide on-screen warnings** (Options) silencia los avisos, pero vale la pena arreglar antes lo que señalan.

## Pedir ayuda

Pregunta en nuestro [Discord](https://discord.gg/jK4SRmBqYt) e incluye:
- Qué juego (Legacy o Enhanced), qué paquete (Singleplayer o FiveM) y la versión de CoreFX.
- Tu tarjeta gráfica, y si usas Windows 10 u 11.
- El `ReShade.log` de la sesión que falló: junto a `GTA5.exe` en singleplayer, en la carpeta `plugins` de FiveM para FiveM. Se reescribe en cada inicio, así que cópialo antes de volver a abrir el juego.
- Una captura de cualquier aviso naranja y de la línea del menú que mencione el problema.
- Lo que ya probaste de esta página.
