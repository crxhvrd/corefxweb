---
title: Funciones
layout: cards
---

Lo que hace CoreFX en cada juego. Casi todo se activa y se ajusta en el menú **CoreFX Addon** (Page Up en el juego); cada tarjeta dice dónde. El menú está en inglés, así que los nombres de pestañas y ajustes se quedan tal como los verás en el juego. La sección **Ajustes de shaders** recorre el menú en detalle, y **Requisitos** indica lo que cada función necesita de tu PC.

## Clima y cielo

### Clima y timecycles {legacy, enhanced}

CoreFX reemplaza los archivos de clima del juego, así que cada clima y cada hora tienen su propia luz, color y niebla. Están hechos junto con los shaders de CoreFX, y los dos están pensados para funcionar en pareja.

### Cielo físicamente basado {legacy, enhanced}

El cielo se calcula a partir de cómo se dispersa la luz del sol en el aire, con un brillo suave alrededor del sol y noches limpias y oscuras.

### Nubes volumétricas {legacy, enhanced}

Nubes 3D de verdad, calculadas por raymarching como volúmenes en lugar de pintadas sobre un cielo plano. La luz del sol atraviesa cada nube, así que los bordes brillan y los lados en sombra se apagan. Proyectan sombras sobre el suelo, dejan pasar rayos de luz por los huecos, se iluminan con los relámpagos y aparecen en los reflejos. Cada clima tiene sus propios diseños, y **Performance Mode** las hace más ligeras.

@where Sky > Volumetric Clouds

### CloudBuilder {legacy, enhanced}

Nuestra propia aplicación para diseñar nubes, incluida con CoreFX. Crea diseños y configuraciones de nubes, elige qué clima usa cada una, previsualízalas a cualquier hora del día e instala un pack en el juego con un clic. Si el juego está abierto, muestra al momento las configuraciones cambiadas.

@where CoreFX\CloudBuilder\CloudBuilder.exe, luego Sky > Volumetric Clouds > Cloud Pack

## Trazado de rayos

### Trazado de rutas FXPT {enhanced}

El trazado de rutas propio de CoreFX. La iluminación global reemplaza la luz ambiental precalculada del juego por luz trazada que sigue rebotando, así que los edificios recogen el brillo de las calles que los rodean. Las farolas cerca de la cámara proyectan sus propias sombras suaves por trazado de rayos, y los letreros de neón, las ventanas iluminadas y los faros de los coches iluminan las paredes y las calles a su alrededor. Los reflejos son por trazado de rutas con dos rebotes. El denoising lo hace NRD en cualquier tarjeta, DLSS Ray Reconstruction en tarjetas RTX o FSR Ray Regeneration en tarjetas Radeon RX 9000. **Performance Mode** lo hace más ligero. FXPT está pensado para una RTX 5070 Ti o RX 9070 XT, o superior, con todas las opciones de trazado de rayos del juego al máximo.

Sigue la misma receta que el trazado de rutas RT: Overdrive de Cyberpunk 2077 (ReSTIR, una caché de radiancia, reflejos por trazado de rutas, sobre la investigación y la tecnología de NVIDIA), como nuestra propia implementación dentro del renderizador de GTA V. Sin afiliación con CD Projekt Red ni con NVIDIA.

@where Ray Tracing > Ray Tracing: FXPT

### Denoisers para el trazado de rayos propio del juego {enhanced}

No necesitas FXPT para un trazado de rayos más limpio. Con Ray Tracing en Vanilla los rayos siguen siendo los del juego, pero NRD, DLSS Ray Reconstruction o FSR Ray Regeneration pueden sustituir a sus denoisers, así que los reflejos conservan su forma en lugar de desdibujarse.

@where Ray Tracing > Denoiser

### Trazado de rayos FXRT {legacy}

Trazado de rayos por hardware real para un juego que nunca lo tuvo, lanzado contra la geometría real de la escena y no contra lo que hay en pantalla. Usa DXR (DirectX Raytracing), la misma API que los juegos de PC con trazado de rayos, en un dispositivo Direct3D 12 que CoreFX ejecuta junto al renderizador DirectX 11 del juego. Las sombras del sol, la oclusión ambiental, la iluminación global, las sombras de las farolas y los reflejos en superficies brillantes se trazan por separado y cada uno tiene su propio interruptor. NRD hace el denoising, y **Performance Mode** lo hace más ligero a cambio de un poco de detalle. FXRT necesita una tarjeta con trazado de rayos por hardware: NVIDIA RTX, o Radeon RX 6000 y posteriores.

@where Ray Tracing > Ray Tracing: FXRT

## Antialiasing, escalado y tasa de fotogramas

### TAA, DLSS, FSR y XeSS {legacy}

Antialiasing moderno para Legacy: nuestro propio TAA en cualquier tarjeta, NVIDIA DLSS, AMD FSR 3.1 e Intel XeSS. A resolución completa, DLSS, FSR y XeSS suavizan la imagen (DLAA, FSR Native AA, XeSS Native AA); con el Frame Scaling del juego por debajo de 1.000, escalan. La vegetación y otros detalles finos dejan de romperse en píxeles dentados. En Enhanced, el antialiasing y el escalado siguen en los ajustes propios del juego.

@where Upscaling > Anti-Aliasing

### Generación de fotogramas y baja latencia {legacy}

Un fotograma generado entre cada dos que renderiza el juego: AMD FSR, Intel XeSS con XeLL o NVIDIA DLSS en la serie RTX 40 y posteriores (hasta cuatro fotogramas mostrados por cada renderizado en RTX 50). **Low Latency** activa NVIDIA Reflex o AMD Anti-Lag 2, y **Frame Rate Cap** mantiene el juego en la tasa de fotogramas que elijas: un poco por debajo de lo que alcanza tu tarjeta, reduce el retraso de entrada. Ambos están en la tarjeta Latency y funcionan con o sin generación de fotogramas. En Enhanced, la generación de fotogramas es un ajuste propio del juego.

@where Upscaling > Frame Generation

## Efectos

### Humo volumétrico {legacy, enhanced}

Una simulación en tiempo real reemplaza los sprites planos de humo del juego cerca de la cámara. El humo se ondula, sube, se mueve con el viento, rodea el coche y se ilumina a través de su propio volumen, y los derrapes dejan humo que se acumula alrededor del coche. **All Smoke** también se encarga de los escapes, las bengalas, las granadas de humo, las explosiones, los incendios, el polvo y las salpicaduras. Solo consume tiempo de GPU mientras hay humo, y está desactivado por defecto.

@where World > Volumetric Smoke

### Reflejos en espacio de pantalla {legacy, enhanced}

El agua, los charcos, los vehículos y cualquier otra superficie reflectante reflejan lo que de verdad hay en pantalla, no solo el mapa de reflejos borroso del juego: nítidos en superficies brillantes, más suaves en las rugosas. En Enhanced funcionan mientras los reflejos por trazado de rayos del juego están desactivados. Legacy añade **Wet Surfaces**: calles más oscuras y brillantes bajo la lluvia.

@where Reflections

### Desenfoque de movimiento {legacy, enhanced}

Un desenfoque dedicado a las ruedas sigue el giro de cada una, así que a velocidad se ve como un disco girando en lugar de una llanta congelada. En Legacy, los coches y las personas se desenfocan con su propio movimiento, no solo con el de la cámara. En Enhanced el desenfoque funciona a resolución completa.

@where Camera > Motion Blur, Vehicles & Peds > Wheel Motion Blur

### Sombras de contacto {legacy, enhanced}

**Detail Shadows** añade las pequeñas sombras que el mapa de sombras del juego no capta, bajo los coches y donde los objetos tocan paredes y suelos. **Sun Contact Shadows** hace lo mismo para objetos pequeños y detalles de superficie a pleno sol.

@where Lighting > Contact Shadows

### Lente y cámara {legacy, enhanced}

Gotas de lluvia en la lente, como gotitas realistas o grandes discos desenfocados; reflejos fantasma de lente y un halo alrededor de las luces brillantes en el bloom; coronas procedurales alrededor de las farolas.

@where Camera > Screen Raindrops, Camera > Lens Flares, Lighting > Corona

### Detalle de carreteras {legacy, enhanced}

Las carreteras reciben detalle fino extra, relieve parallax, variación de brillo y un color más limpio. El opcional **Classic Roads** del instalador pone texturas de asfalto más limpias.

@where World > Texture Detail

## Vehículos y luces de la ciudad

### Pintura de vehículos {legacy, enhanced}

**Vehicle Paint RGB Fixes** hace que la pintura salga del color que elegiste, en lugar de la versión mucho más clara del juego. La pintura también recibe destellos metálicos y una sutil piel de naranja en el barniz, y la lluvia forma gotas sobre coches, personas y armas.

@where Vehicles & Peds

### Luces de vehículos {legacy, enhanced}

Un brillo general para cada parte luminosa de un coche, más un control propio para los faros, las luces traseras, los intermitentes, las luces de freno, las de marcha atrás, las largas, los letreros y las sirenas.

@where Vehicles & Peds > Vehicle Lights

### Farolas {legacy, enhanced}

Cambia el color de las farolas naranjas de sodio y de los haces de luz y la niebla que iluminan, con tres bandas de color para ajustar la mezcla por la ciudad. **Streetlight Specular** deja la estela de cada farola en la calzada, más nítida cuando está mojada (en Enhanced necesita FXPT).

@where Lighting > Streetlights

## Pantalla y menú

### HDR {legacy, enhanced}

CoreFX puede cambiar el juego a una salida HDR10 (PQ / BT.2020), con su propio mapeo de tonos y gradación de color. Está desactivado por defecto y necesita un reinicio después de activarlo.

@where HDR > HDR Mode

### El menú CoreFX Addon {legacy, enhanced}

Todos los ajustes están en una ventana dentro del overlay de ReShade, con pestañas, un buscador y los colores de tu tema de ReShade. Cada ajuste muestra su coste de rendimiento (Free, Low, Medium, High, Extreme, o Saves para los que hacen el juego más rápido), y **Options > Video Memory** muestra cuánta memoria de vídeo está usando el juego ahora mismo.

@where Page Up en el juego
