---
title: Preguntas frecuentes
layout: faq
---

Las que más salen en nuestro Discord. ¿Algo no funciona? Prueba primero [Solución de problemas](/docs/troubleshooting).

## No me gusta el desenfoque al mover la cámara (motion blur). ¿Cómo lo desactivo?

En las versiones Legacy, abre el menú de ReShade con Page Up, ve a la ventana CoreFX Addon y desactiva Camera > Motion Blur (al lado también hay un control Blur Intensity). En las versiones Enhanced, baja Motion Blur Strength en los ajustes gráficos de GTA 5, o pon Camera > Motion Blur Strength a 0 en la ventana CoreFX Addon.

## ¿Puedo usar otros mods con CoreFX?

Se puede, pero no todos los mods son compatibles. Los mods que cambian mucho el aspecto del juego (como otros mods gráficos o de clima) pueden entrar en conflicto con CoreFX. Los mods que reemplazan texturas suelen ser más seguros de combinar.

## ¿CoreFX es compatible con Singleplayer y con plataformas multijugador como FiveM?

Sí. Pero los pasos de instalación son distintos en cada plataforma: consulta la sección Instalación para ver las instrucciones detalladas.

## ¿Dónde encuentro actualizaciones y soporte?

En nuestro Discord: el enlace está arriba en todas las páginas. Las actualizaciones se publican ahí primero, y también en el Dev Blog de este sitio.

## En Rockstar Editor, mis clips grabados se ven borrosos al moverse. ¿Por qué?

Es el desenfoque de movimiento del juego. En las versiones Legacy, desactívalo en el menú CoreFX Addon, en Camera > Motion Blur. En las versiones Enhanced, desactiva el desenfoque de movimiento en los ajustes gráficos de GTA 5. Importante: tienes que grabar clips nuevos después de desactivarlo; los clips grabados antes seguirán borrosos. Si pasas mucho tiempo en el editor, Rockstar Editor+ (enlazado como opcional en el instalador) añade una cámara por splines, vibración de cámara y quita varios de los límites del editor.

## ¿CoreFX funciona en servidores de FiveM con Pure Mode activado?

Pure Mode restringe las modificaciones personalizadas del cliente. Por ahora, CoreFX no tiene permiso para funcionar con Pure Mode obligatorio.

## ¿Cómo abro el menú de shaders de CoreFX?

Pulsa Page Up en el juego para abrir el overlay de ReShade y busca dentro la ventana CoreFX Addon: ahí están todos los ajustes de CoreFX. Page Down activa o desactiva los efectos de ReShade. Es igual en todas las versiones.

## ¿CoreFX es compatible con HDR?

Sí, en Legacy y en Enhanced. Activa «Use HDR» en Windows para tu pantalla, abre el menú CoreFX Addon, ve a la pestaña HDR y pon HDR Mode en On (por defecto está en Off). Tiene efecto en el siguiente inicio del juego, porque la swapchain tiene que cambiarse antes de que el juego cree su dispositivo. Una vez que el HDR está activo, los ajustes de mapeo de tonos y gradación de color de esa misma pestaña tienen efecto. En Enhanced, el HDR del juego debe estar desactivado, DLSS activado, y DLSS Frame Generation no se puede usar a la vez.

## Veo en pantalla un mensaje naranja "CoreFX: shaders not running". ¿Qué significa?

CoreFX está cargado, pero el juego no está dibujando con sus shaders. En el menú principal o en una pantalla de carga es normal. Si sigue mientras juegas en Legacy, comprueba que Shader Quality está en High o Very High y Stereo 3D desactivado, y reinicia el juego. Si eso está bien, o estás en Enhanced, lo más probable es que una actualización del juego haya cambiado sus shaders, así que actualiza CoreFX a la versión hecha para tu juego. Si quieres quitarlo para siempre, el menú CoreFX Addon tiene un interruptor "Hide on-screen warnings" en Options.

## ¿Qué son FXPT y FXRT?

FXPT es el trazado de rutas propio de CoreFX para GTA V Enhanced: reflejos por trazado de rutas, iluminación global, y farolas y superficies luminosas que iluminan la escena. FXRT es el trazado de rayos por hardware de CoreFX para GTA V Legacy, DXR en un dispositivo Direct3D 12 que funciona junto al renderizador DirectX 11 del juego: sombras del sol, oclusión ambiental, iluminación global, sombras de farolas y reflejos por trazado de rayos, cada uno con su propio interruptor. Los dos se eligen en la pestaña Ray Tracing de la ventana CoreFX Addon, y los dos están desactivados por defecto. Consulta Ajustes de shaders para ver qué necesita cada uno.

FXPT sigue la misma receta que el trazado de rutas RT: Overdrive de Cyberpunk 2077, construido sobre la investigación y la tecnología de NVIDIA, como nuestra propia implementación dentro del renderizador de GTA V. No tiene afiliación con CD Projekt Red ni con NVIDIA.

## ¿Cómo uso DLSS, FSR o XeSS en Legacy?

Abre la pestaña Upscaling de la ventana CoreFX Addon y pon Anti-Aliasing en DLSS, FSR o XeSS. Con el Frame Scaling del juego en 1.000 suavizan a tamaño completo; por debajo, escalan. Desactiva TXAA y FXAA del juego, y desactiva MSAA para escalar. La línea Running now de esa tarjeta muestra qué está dibujando realmente el fotograma.

## ¿Legacy tiene generación de fotogramas?

Sí: AMD FSR, Intel XeSS o NVIDIA DLSS (serie RTX 40 y posteriores), en Upscaling > Frame Generation en la ventana CoreFX Addon. Pon el Screen Type del juego en Windowed Borderless. Low Latency (NVIDIA Reflex o AMD Anti-Lag 2) y Frame Rate Cap están en la tarjeta Latency de la misma pestaña, con o sin generación de fotogramas. En Enhanced, la generación de fotogramas está en los ajustes gráficos propios del juego.

## Algo va mal. ¿Por dónde empiezo?

La sección Solución de problemas de esta documentación está ordenada por lo que ves, y explica cada aviso en pantalla de CoreFX. Si eso no lo arregla, pregunta en nuestro Discord con tu ReShade.log.

## ¿Puedo cambiar las nubes?

Sí. CloudBuilder viene con CoreFX, en la carpeta CoreFX\CloudBuilder. Crea ahí tus propias nubes, instálalas en el juego con un clic y elígelas en Sky > Volumetric Clouds > Cloud Pack en la ventana CoreFX Addon.
