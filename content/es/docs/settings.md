---
title: Ajustes de shaders
layout: steps
---

### El menú CoreFX Addon

Cada efecto de CoreFX se activa y se ajusta desde un solo lugar: la ventana **CoreFX Addon** dentro del overlay de ReShade. Los ajustes se guardan automáticamente en `CoreFX\Presets\CoreFX.ini` y se aplican al momento, salvo donde se indique. El menú está en inglés, así que los nombres de pestañas y ajustes de abajo se quedan tal como los verás en el juego.
- **Page Up**: abre o cierra el overlay de ReShade. El CoreFX Addon es una de las ventanas que hay dentro.
- **Page Down**: activa o desactiva los efectos de ReShade.
- `Numpad *`: muestra u oculta el contador de FPS. `Numpad -`: hace una captura de pantalla (se guarda junto al ejecutable del juego).
- Las pestañas van por el lateral de la ventana, con un buscador encima y, debajo, **Reset all** y los enlaces al Discord y a esta documentación. Un punto en una pestaña significa que algo en ella es distinto de su valor por defecto. El menú toma los colores de tu tema de ReShade.

## Legacy: qué hay en el menú

Se aplica a Legacy Singleplayer y Legacy FiveM. El menú tiene diez pestañas.
- **Ray Tracing**: Ray Tracing **Vanilla** o **FXRT**, un interruptor para cada parte de FXRT y Performance Mode. Consulta **FXRT** más abajo.
- **Upscaling**: Anti-Aliasing, Frame Generation y Latency (Low Latency, Frame Rate Cap) (consulta **Antialiasing y escalado** y **Generación de fotogramas** más abajo).
- **Reflections**: Screen-Space Reflections y Wet Surfaces (superficies mojadas).
- **Vehicles & Peds**: Vehicle Paint RGB Fixes (la pintura sale del color que elegiste en el selector RGB, en lugar de la versión mucho más clara del juego), gotas de lluvia en vehículos, destellos metálicos, piel de naranja, Wheel Motion Blur y Vehicle Lights: un control general del brillo de las partes luminosas más controles por tipo para faros, luces traseras, intermitentes, luces de freno, de marcha atrás, largas, letreros y sirenas. También gotas de lluvia en personas y armas.
- **Lighting**: coronas; cambio de color de las farolas con intensidad y color de la farola y de los haces/la niebla, tres bandas de color configurables y Streetlight Specular (la estela que deja una farola en la calzada, más nítida y brillante cuando está mojada); Detail Shadows y Sun Contact Shadows.
- **Sky**: Volumetric Clouds con su Performance Mode (renderizado de nubes más ligero), Cloud Pack y Cloud Variation; Godrays y Lightning & Bolts.
- **World**: Texture Detail, y Volumetric Smoke con sus ajustes de forma y luz.
- **Camera**: Motion Blur con un control de intensidad; Lens Flares (reflejos fantasma y un halo); Screen Raindrops y un estilo desenfocado para ellas.
- **HDR**: consulta más abajo.
- **Options**: ocultar los avisos en pantalla; Video Memory, con Fit Texture Budget to VRAM (consulta **Rendimiento y memoria de vídeo** más abajo).

## Enhanced: qué hay en el menú

Las mismas pestañas excepto Upscaling: nueve. Estas son las diferencias con Legacy.
- **Ray Tracing**: Ray Tracing **Vanilla** o **FXPT**, el Denoiser de cada uno, Performance Mode y el Ray Reconstruction Model. Consulta **FXPT** más abajo.
- **Reflections**: Screen-Space Reflections, que funcionan mientras los reflejos por trazado de rayos del juego están desactivados. Aquí no hay Wet Surfaces.
- **Lighting**: como en Legacy. Aquí Streetlight Specular necesita FXPT.
- **Camera**: Motion Blur Strength, que multiplica el desenfoque de movimiento propio del juego (0 lo desactiva), y los lens flares y las gotas en pantalla como en Legacy. El antialiasing y el escalado siguen en los ajustes gráficos del juego.
- **Sky**, **World**, **Vehicles & Peds** y **HDR**: como en Legacy.
- **Options**: ocultar los avisos en pantalla, y el medidor de Video Memory. Enhanced no tiene ajuste de presupuesto de texturas: el juego lo calcula por sí mismo según tu tarjeta.

## FXPT (Enhanced)

FXPT es el trazado de rutas propio de CoreFX. Pon **Ray Tracing** en **FXPT** en la pestaña Ray Tracing. FXPT necesita todas las opciones de trazado de rayos de los ajustes gráficos del juego al máximo: trazado de rayos activado, sombras, reflejos, oclusión ambiental e iluminación global por trazado de rayos en su calidad más alta, y reflejos a resolución completa, segundo rebote y sombras de personajes activados. Es con lo que está hecho y probado; con ajustes más bajos, partes de él funcionan como el trazado de rayos propio del juego. **Vanilla**, el valor por defecto, mantiene el trazado de rayos propio del juego. FXPT está pensado para una NVIDIA GeForce RTX 5070 Ti o AMD Radeon RX 9070 XT, o superior.
- Los reflejos son por trazado de rutas con dos rebotes.
- La iluminación global reemplaza la luz ambiental precalculada del juego, con luz que sigue rebotando.
- Las farolas cerca de la cámara proyectan sombras suaves por trazado de rayos, y los letreros de neón, las ventanas iluminadas y los faros de los vehículos iluminan lo que tienen alrededor.
- **Performance Mode** lo hace más ligero a cambio de un poco de detalle. No se desactiva nada.

**Denoiser** elige qué limpia la luz trazada, en FXPT y en Vanilla. En Vanilla los rayos siguen siendo los del juego, y **Game's own** mantiene también sus denoisers.
- **NRD**: cualquier tarjeta.
- **Ray Reconstruction**: tarjetas RTX. Necesita DLSS seleccionado en los ajustes gráficos del juego.
- **FSR Ray Regeneration**: tarjetas Radeon RX 9000 con Windows 11.

Si Ray Reconstruction o Ray Regeneration no pueden arrancar, NRD hace el denoising hasta que se reinicie el juego.

## FXRT (Legacy)

FXRT es trazado de rayos por hardware real (DXR) para Legacy, contra la geometría real de la escena y no contra lo que hay en pantalla. Funciona en un dispositivo Direct3D 12 junto al renderizador DirectX 11 del juego. Pon **Ray Tracing** en **FXRT** en la pestaña Ray Tracing. **Vanilla**, el valor por defecto, mantiene las sombras y la iluminación propias del juego.
- Cada parte tiene su propio interruptor debajo, todos activados por defecto: **Sun Shadows** (las del sol y la luna, en lugar de los mapas de sombras del juego), **Ambient Occlusion**, **Global Illumination** (luz rebotada de paredes y suelo iluminados), **Lamp Shadows** (farolas y las demás luces que proyectan sombras) y **Reflections** en superficies brillantes como coches, calles mojadas y suelos pulidos. Desactivar una parte te devuelve la versión propia del juego.
- Los coches, las personas, los árboles y los objetos cuyas texturas aún no tienen los reflejos aparecen negros en ellos, no como formas fantasmales del mapa de reflejos del juego.
- Los reflejos necesitan Global Illumination activado y el Reflection MSAA del juego desactivado. En interiores se mantienen la oclusión ambiental y la luz ambiental propias del juego.
- **Performance Mode** hace FXRT más ligero a cambio de un poco de detalle: la iluminación global se traza en la mitad de los píxeles cada fotograma, los rayos son más cortos y solo las luces que el juego hizo proyectar sombras proyectan sombras por trazado de rayos, lo que ahorra más de noche. Se aplica al momento.
- NRD hace el denoising.
- Necesita trazado de rayos por hardware: NVIDIA RTX o Radeon RX 6000 y posteriores, con un controlador actualizado.

## Antialiasing y escalado (Legacy)

**Anti-Aliasing** en la pestaña Upscaling elige una de cinco opciones. Cada una guarda sus propios ajustes, que solo se muestran mientras está elegida.
- **Off**.
- **TAA**: el propio de CoreFX, en cualquier tarjeta, con controles de Strength y Sharpness.
- **DLSS**: tarjetas NVIDIA RTX y un controlador reciente. **Preset** elige la red: K es la predeterminada y la más ligera de las modernas; L y M son más nuevas y nítidas y usan más memoria de vídeo.
- **FSR**: AMD FSR 3.1, en cualquier tarjeta con Direct3D 12, con Windows 11.
- **XeSS**: Intel XeSS Super Resolution. Necesita lo mismo que FSR más el Microsoft Visual C++ Redistributable 14.40 o posterior, y funciona mejor en tarjetas Intel Arc.

Con el **Frame Scaling** del juego en 1.000 (en Advanced Graphics), DLSS, FSR y XeSS suavizan a tamaño completo: DLAA, FSR Native AA y XeSS Native AA. Por debajo, el juego renderiza más pequeño y ellos escalan a tu pantalla. La nitidez de las texturas para un Frame Scaling nuevo se aplica después de reiniciar.

Desactiva TXAA y FXAA del juego. El escalado también necesita MSAA desactivado.

La línea **Running now** bajo Anti-Aliasing muestra qué dibujó realmente el último fotograma: el modo, como DLSS Quality o FSR Native AA, y sus tamaños. Si DLSS, FSR o XeSS no pueden funcionar, lo dice y nombra TAA.

## Generación de fotogramas y baja latencia (Legacy)

**Frame Generation** en la pestaña Upscaling crea un fotograma entre cada dos que renderiza el juego, así que llegan a la pantalla aproximadamente el doble. Funciona con todas las opciones de antialiasing.
- **AMD FSR**: cualquier tarjeta reciente. Deja el HUD fuera de los fotogramas generados (no en HDR).
- **Intel XeSS**: cualquier tarjeta reciente, con la reducción de latencia XeLL de Intel, que se activa con él.
- **NVIDIA DLSS**: serie RTX 40 y posteriores. En una RTX 50, **Frames Shown** llega hasta 4x.

La generación de fotogramas necesita el **Screen Type** del juego en **Windowed Borderless**, añade algo de retraso de entrada y se pausa mientras el menú está abierto. Funciona mejor a partir de unos 60 fps.

La tarjeta **Latency**, al lado, funciona con o sin generación de fotogramas y con cualquier antialiasing:
- **Low Latency** (Off, On, On + Boost) activa NVIDIA Reflex o AMD Anti-Lag 2, para que los fotogramas no se acumulen en cola. GTA V ya mantiene pocos fotogramas en cola, así que en nuestras pruebas apenas cambió el retraso, y no cuesta fotogramas. On + Boost mantiene una tarjeta NVIDIA a frecuencias máximas. Mientras funciona la generación de fotogramas, ella misma mantiene baja la latencia.
- **Frame Rate Cap** (desactivado por defecto; 120 fps al activarlo) limita el juego a la tasa de fotogramas fijada en **Cap**. Ponlo un poco por debajo de lo que alcanza tu tarjeta: así nunca va al máximo, los fotogramas no la esperan y el retraso de entrada baja (en nuestras pruebas, alrededor de una cuarta parte con un límite de 40 fps donde el juego daba 44). Con generación de fotogramas limita los fotogramas propios del juego; se muestran el doble.

## Rendimiento y memoria de vídeo

- Cada función lleva una etiqueta de **coste de rendimiento**: **Free**, **Low**, **Medium**, **High** o **Extreme**, y **Saves** para los ajustes que hacen el juego más rápido, como los modos de rendimiento. Pasa el ratón sobre un ajuste para ver su coste en la descripción emergente.
- **Options > Video Memory** muestra la memoria de vídeo que usa el juego ahora mismo, sobre la que Windows le da, actualizada cada segundo. Si se pasa, Windows saca memoria y la tasa de fotogramas se resiente.
- **Fit Texture Budget to VRAM** (Legacy, activado por defecto) mantiene el presupuesto de texturas del juego dentro de lo que tu tarjeta puede guardar junto con CoreFX. Sin él, una tarjeta con poca memoria de vídeo puede desbordarse y la tasa de fotogramas puede caer y quedarse baja. En una tarjeta de 4 GB significa que el Extended Texture Budget de FiveM no tiene efecto, y las texturas pueden cargar más tarde o verse más suaves. A las tarjetas con mucha memoria de vídeo no les afecta en ningún caso.

## Nubes y CloudBuilder

**Sky > Volumetric Clouds** contiene los ajustes de las nubes. **Cloud Pack** elige un conjunto de nubes: **CoreFX** es el que viene incluido, y los packs que instales aparecen ahí. **Cloud Variation** deja a cada clima con sus propias nubes (**By weather**) o fuerza una configuración en todos los climas.

**CloudBuilder** es nuestra aplicación para crear nubes, y viene con CoreFX. Abre `CloudBuilder.exe` desde la carpeta `CoreFX\CloudBuilder` junto al juego, o `plugins\CoreFX\CloudBuilder` en FiveM. Necesita Windows 10 u 11 y una tarjeta gráfica DirectX 12.
- Un **diseño** (design) es un tipo de nube. Se precalcula para el juego, así que cambiar uno requiere volver a precalcularlo.
- Una **configuración** (setup) es un aspecto concreto hecho a partir de un diseño: cuánto cielo cubre, a qué altura está, su forma y su luz.
- Cada clima tiene una **mezcla** (mix) de configuraciones y elige una al azar cuando empieza.
- Todo eso junto es un **pack**. Pulsa **Install pack in game** y luego elígelo en Cloud Pack. Si el juego está abierto, muestra al momento las configuraciones cambiadas.

## Volumetric Smoke

Volumetric Smoke convierte los sprites planos de humo del juego cerca de la cámara en un volumen real: se ondula, sube, se mueve con el viento, rodea el coche y se ilumina a través de su propio volumen. Está en la pestaña World y viene **desactivado por defecto**. Solo consume tiempo de GPU mientras hay humo.
- **Smoke Source**: **Burnouts Only** toma el humo de neumáticos de los derrapes, los acelerones en parado y los patinazos. **All Smoke** también toma los escapes, las bengalas, las granadas de humo, las explosiones, los incendios, el polvo y las salpicaduras.
- Tarjetas **Volumetric Smoke** y **Volumetric Smoke Light**: cuánto dura, cómo se mueve y cómo recibe la luz.

## HDR

CoreFX puede cambiar el juego a una swapchain HDR10 (PQ / BT.2020) tanto en Legacy como en Enhanced. La pestaña HDR es donde se activa y se gradúa.
1. Activa «Use HDR» de Windows en la pantalla donde corre el juego y luego pon **HDR Mode**, arriba en la pestaña HDR, en **On**. Por defecto está en **Off**.
2. **Reinicia el juego.** La swapchain tiene que prepararse antes de que el juego cree su dispositivo, así que el cambio solo tiene efecto en el siguiente inicio. El menú te dice si el HDR está activo ahora.
3. **Solo Enhanced:** el HDR del juego debe estar desactivado y DLSS activado. DLSS Frame Generation no se puede usar a la vez; consulta **Requisitos > HDR**.

Debajo de HDR Mode hay dos paneles, que tienen efecto una vez que el HDR está activo:
- **HDR Tone Mapping**: elección del mapeador de tonos, brillo máximo, brillo del juego y de la interfaz (nits), corrección de gamma, recorte de blancos, compresión y respuesta de conos.
- **HDR Color Grading**: intensidad de la gradación de escena, exposición, altas luces, sombras, contraste, saturación y grano de película.

Mientras el HDR está inactivo, estos ajustes no tienen efecto y CoreFX funciona como el addon SDR estándar. La swapchain HDR y los mapeadores de tonos vienen de [RenoDX de ShortFuse](https://github.com/clshortfuse/renodx).

## Avisos en pantalla

Los avisos aparecen en el juego en inglés; aquí están tal cual, con su explicación.
- **"CoreFX: shaders not running"**: CoreFX está cargado, pero el juego no está dibujando con sus shaders, así que la mayoría de sus efectos están desactivados. En el menú principal o en una pantalla de carga es normal. Si sigue mientras juegas en Legacy, comprueba que Shader Quality está en High o Very High y Stereo 3D desactivado, y reinicia el juego. Si eso está bien, o estás en Enhanced, lo más probable es que una actualización del juego haya cambiado sus shaders: actualiza CoreFX a la versión hecha para tu juego.
- **"CoreFX: settings not loaded - no UI settings"**: el addon no pudo leer los ajustes que lleva dentro, así que todos los shaders están en sus valores internos por defecto y el menú está vacío. El archivo del addon está dañado: reinstala CoreFX.
- **"CoreFX: FXRT could not start"** (solo Legacy): Ray Tracing está en FXRT, pero no pudo funcionar en este PC, así que se usa la iluminación propia del juego. El aviso dice por qué. FXRT necesita trazado de rayos por hardware y un controlador actualizado. Pon Ray Tracing en Vanilla para quitarlo.
- **"CoreFX: DLSS Frame Generation conflicts with HDR"** (solo Enhanced): CoreFX HDR y DLSS Frame Generation están activados a la vez, así que la imagen deja de actualizarse. Instala el [DLSS fix addon](https://github.com/clshortfuse/renodx/releases/download/snapshot/renodx-dlssfix.addon64) de RenoDX junto al ejecutable del juego, o desactiva uno de los dos: Frame Generation en los ajustes gráficos del juego, o HDR Mode en el CoreFX Addon (y reinicia).
- **"CoreFX: ray tracing is partly running on the game's own shaders"** (solo Enhanced): FXPT está activado, pero CoreFX no tiene versión de algunos shaders que usa el juego, con una tarjeta gráfica o un ajuste de trazado de rayos del juego que aún no soporta. Esas partes funcionan como las del juego. Pon Ray Tracing en Vanilla para quitarlo.

CoreFX tiene algunos avisos más: otro ReShade, archivos de clima que no son de CoreFX, una cámara que no puede leer, el MSAA del juego junto con su antialiasing, el Reflection MSAA del juego con los Reflections de FXRT, y el addon Singleplayer en FiveM. **Solución de problemas** los repasa uno por uno.

**Hide on-screen warnings** en la pestaña **Options** los silencia para siempre, aunque vale la pena arreglar antes la causa. No cambia nada de cómo renderiza CoreFX. El aviso de ajustes no se puede ocultar, porque ese interruptor está en los ajustes que no se cargaron.
