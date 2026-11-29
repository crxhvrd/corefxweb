---
title: Configurações dos shaders
layout: steps
---

### O menu CoreFX Addon

Cada efeito do CoreFX é ligado e ajustado num só lugar: a janela **CoreFX Addon** dentro do overlay do ReShade. As configurações são salvas automaticamente em `CoreFX\Presets\CoreFX.ini` e valem na hora, exceto onde indicado. O menu é em inglês, então os nomes de abas e configurações abaixo ficam como você vai vê-los no jogo.
- **Page Up**: abre ou fecha o overlay do ReShade. O CoreFX Addon é uma das janelas dentro dele.
- **Page Down**: liga ou desliga os efeitos do ReShade.
- `Numpad *`: mostra ou esconde o contador de FPS. `Numpad -`: tira um print (salvo ao lado do executável do jogo).
- As abas ficam na lateral da janela, com uma caixa de busca acima e, embaixo, o **Reset all** e os links para o Discord e esta documentação. Um ponto numa aba quer dizer que algo nela está diferente do padrão. O menu pega as cores do seu tema do ReShade.

## Legacy: o que tem no menu

Vale para o Legacy Singleplayer e o Legacy FiveM. O menu tem dez abas.
- **Ray Tracing**: Ray Tracing **Vanilla** ou **FXRT**, um botão para cada parte do FXRT e o Performance Mode. Veja **FXRT** abaixo.
- **Upscaling**: Anti-Aliasing, Frame Generation e Latency (Low Latency, Frame Rate Cap) (veja **Anti-aliasing e upscaling** e **Geração de quadros** abaixo).
- **Reflections**: Screen-Space Reflections e Wet Surfaces (superfícies molhadas).
- **Vehicles & Peds**: Vehicle Paint RGB Fixes (a pintura sai na cor que você escolheu no seletor RGB, em vez da versão bem mais clara do jogo), gotas de chuva nos veículos, flocos metálicos, casca de laranja, Wheel Motion Blur e Vehicle Lights: um controle geral do brilho das partes luminosas mais controles por tipo para faróis, lanternas, setas, luzes de freio, luzes de ré, farol alto, letreiros e sirenes. Também gotas de chuva nas pessoas e nas armas.
- **Lighting**: coronas; mudança de cor dos postes com intensidade e cor do poste e dos fachos/neblina, três faixas de cor configuráveis e Streetlight Specular (o rastro que um poste deixa no asfalto, mais nítido e brilhante quando está molhado); Detail Shadows e Sun Contact Shadows.
- **Sky**: Volumetric Clouds com o seu Performance Mode (renderização de nuvens mais leve), Cloud Pack e Cloud Variation; Godrays e Lightning & Bolts.
- **World**: Texture Detail, e Volumetric Smoke com as suas configurações de forma e luz.
- **Camera**: Motion Blur com um controle de intensidade; Lens Flares (reflexos fantasmas de lente e um halo); Screen Raindrops e um estilo desfocado para elas.
- **HDR**: veja abaixo.
- **Options**: esconder os avisos na tela; Video Memory, com Fit Texture Budget to VRAM (veja **Desempenho e memória de vídeo** abaixo).

## Enhanced: o que tem no menu

As mesmas abas, menos Upscaling: nove. Estas são as diferenças em relação ao Legacy.
- **Ray Tracing**: Ray Tracing **Vanilla** ou **FXPT**, o Denoiser de cada um, o Performance Mode e o Ray Reconstruction Model. Veja **FXPT** abaixo.
- **Reflections**: Screen-Space Reflections, que funcionam enquanto os reflexos com ray tracing do jogo estão desligados. Aqui não tem Wet Surfaces.
- **Lighting**: como no Legacy. Aqui o Streetlight Specular precisa do FXPT.
- **Camera**: Motion Blur Strength, que multiplica o motion blur do próprio jogo (0 desliga), e os lens flares e as gotas na tela como no Legacy. O anti-aliasing e o upscaling continuam nas configurações gráficas do jogo.
- **Sky**, **World**, **Vehicles & Peds** e **HDR**: como no Legacy.
- **Options**: esconder os avisos na tela, e o medidor de Video Memory. O Enhanced não tem configuração de orçamento de texturas: o jogo calcula sozinho a partir da sua placa.

## FXPT (Enhanced)

O FXPT é o path tracing próprio do CoreFX. Coloque **Ray Tracing** em **FXPT** na aba Ray Tracing. O FXPT precisa de todas as opções de ray tracing das configurações gráficas do jogo no máximo: ray tracing ligado, sombras, reflexos, oclusão de ambiente e iluminação global com ray tracing na qualidade mais alta, e reflexos em resolução total, segundo rebatimento e sombras de personagens ligados. É com isso que ele foi feito e testado; em configurações mais baixas, partes dele rodam como o ray tracing do próprio jogo. **Vanilla**, o padrão, mantém o ray tracing do próprio jogo. O FXPT é para uma NVIDIA GeForce RTX 5070 Ti ou AMD Radeon RX 9070 XT, ou melhor.
- Os reflexos usam path tracing com dois rebatimentos.
- A iluminação global substitui a luz ambiente pré-calculada do jogo, com luz que continua rebatendo.
- Os postes perto da câmera projetam sombras suaves com ray tracing, e letreiros de neon, janelas acesas e faróis de veículos iluminam o que está em volta.
- O **Performance Mode** deixa tudo mais leve com uma pequena perda de detalhe. Nada é desligado.

O **Denoiser** escolhe o que limpa a luz traçada, no FXPT e no Vanilla. No Vanilla os raios continuam sendo os do jogo, e o **Game's own** mantém também os denoisers dele.
- **NRD**: qualquer placa.
- **Ray Reconstruction**: placas RTX. Precisa do DLSS selecionado nas configurações gráficas do jogo.
- **FSR Ray Regeneration**: placas Radeon RX 9000 no Windows 11.

Se o Ray Reconstruction ou o Ray Regeneration não conseguirem iniciar, o NRD faz o denoising até o jogo ser reiniciado.

## FXRT (Legacy)

O FXRT é ray tracing por hardware de verdade (DXR) para o Legacy, contra a geometria real da cena em vez do que está na tela. Ele roda num dispositivo Direct3D 12 ao lado do renderizador DirectX 11 do jogo. Coloque **Ray Tracing** em **FXRT** na aba Ray Tracing. **Vanilla**, o padrão, mantém as sombras e a iluminação do próprio jogo.
- Cada parte tem o seu próprio botão logo abaixo, todos ligados por padrão: **Sun Shadows** (as do sol e da lua, no lugar dos mapas de sombra do jogo), **Ambient Occlusion**, **Global Illumination** (luz rebatida de paredes e chão iluminados), **Lamp Shadows** (postes e as outras luzes que projetam sombra) e **Reflections** em superfícies brilhantes como carros, ruas molhadas e pisos encerados. Desligar uma parte devolve a versão do próprio jogo.
- Carros, pessoas, árvores e objetos cujas texturas os reflexos ainda não têm aparecem pretos neles, não como formas fantasmas do mapa de reflexos do jogo.
- Os reflexos precisam do Global Illumination ligado e do Reflection MSAA do jogo desligado. Em ambientes internos, a oclusão de ambiente e a luz ambiente do próprio jogo continuam.
- O **Performance Mode** deixa o FXRT mais leve com uma pequena perda de detalhe: a iluminação global é traçada em metade dos pixels a cada quadro, os raios são mais curtos e só as luzes que o jogo fez projetar sombra projetam sombras com ray tracing, o que economiza mais à noite. Vale na hora.
- O NRD faz o denoising.
- Precisa de ray tracing por hardware: NVIDIA RTX ou Radeon RX 6000 e mais novas, com um driver atualizado.

## Anti-aliasing e upscaling (Legacy)

O **Anti-Aliasing** na aba Upscaling escolhe uma de cinco opções. Cada uma guarda as próprias configurações, que só aparecem enquanto ela está escolhida.
- **Off**.
- **TAA**: o próprio do CoreFX, em qualquer placa, com controles de Strength e Sharpness.
- **DLSS**: placas NVIDIA RTX e um driver recente. O **Preset** escolhe a rede: K é o padrão e o mais leve dos modernos; L e M são mais novos e mais nítidos e usam mais memória de vídeo.
- **FSR**: AMD FSR 3.1, em qualquer placa com Direct3D 12, no Windows 11.
- **XeSS**: Intel XeSS Super Resolution. Precisa do mesmo que o FSR mais o Microsoft Visual C++ Redistributable 14.40 ou mais novo, e roda melhor em placas Intel Arc.

Com o **Frame Scaling** do jogo em 1.000 (em Advanced Graphics), DLSS, FSR e XeSS fazem anti-aliasing no tamanho total: DLAA, FSR Native AA e XeSS Native AA. Abaixo disso o jogo renderiza menor e eles fazem upscaling para a sua tela. A nitidez das texturas para um Frame Scaling novo vale depois de reiniciar.

Desligue o TXAA e o FXAA do jogo. O upscaling também precisa do MSAA desligado.

A linha **Running now** embaixo do Anti-Aliasing mostra o que realmente desenhou o último quadro: o modo, como DLSS Quality ou FSR Native AA, e os tamanhos. Se o DLSS, o FSR ou o XeSS não puderem rodar, ela avisa e mostra TAA.

## Geração de quadros e baixa latência (Legacy)

O **Frame Generation** na aba Upscaling cria um quadro entre cada dois que o jogo renderiza, então chegam à tela mais ou menos o dobro. Funciona com todas as opções de anti-aliasing.
- **AMD FSR**: qualquer placa recente. Deixa o HUD fora dos quadros gerados (não no HDR).
- **Intel XeSS**: qualquer placa recente, com a redução de latência XeLL da Intel, que liga junto.
- **NVIDIA DLSS**: série RTX 40 e mais novas. Numa RTX 50, o **Frames Shown** vai até 4x.

A geração de quadros precisa do **Screen Type** do jogo em **Windowed Borderless**, adiciona um pouco de input lag e pausa enquanto o menu está aberto. Funciona melhor a partir de uns 60 fps.

O cartão **Latency**, ao lado, funciona com ou sem geração de quadros, com qualquer anti-aliasing:
- O **Low Latency** (Off, On, On + Boost) liga o NVIDIA Reflex ou o AMD Anti-Lag 2, para os quadros não ficarem na fila. O GTA V já mantém poucos quadros na fila, então nos nossos testes o lag quase não mudou, e ele não custa quadros. O On + Boost mantém uma placa NVIDIA no clock máximo. Enquanto a geração de quadros está rodando, ela mesma mantém a latência baixa.
- O **Frame Rate Cap** (desligado por padrão; 120 fps ao ligar) limita o jogo à taxa de quadros definida em **Cap**. Coloque um pouco abaixo do que a sua placa alcança: assim ela nunca fica no máximo, os quadros não esperam por ela e o input lag cai (nos nossos testes, cerca de um quarto a menos com um limite de 40 fps onde o jogo fazia 44). Com geração de quadros, ele limita os quadros do próprio jogo; o dobro é exibido.

## Desempenho e memória de vídeo

- Cada recurso tem uma etiqueta de **custo de desempenho**: **Free**, **Low**, **Medium**, **High** ou **Extreme**, e **Saves** para as configurações que deixam o jogo mais rápido, como os modos de desempenho. Passe o mouse sobre uma configuração para ver o custo na dica.
- **Options > Video Memory** mostra a memória de vídeo que o jogo está usando agora, do total que o Windows dá para ele, atualizada a cada segundo. Se passar do limite, o Windows tira memória e a taxa de quadros sofre.
- O **Fit Texture Budget to VRAM** (Legacy, ligado por padrão) mantém o orçamento de texturas do jogo dentro do que a sua placa aguenta junto com o CoreFX. Sem ele, uma placa com pouca memória de vídeo pode transbordar, e a taxa de quadros pode cair e ficar baixa. Numa placa de 4 GB isso quer dizer que o Extended Texture Budget do FiveM não tem efeito, e as texturas podem carregar mais tarde ou parecer mais suaves. Placas com bastante memória de vídeo não são afetadas de nenhum jeito.

## Nuvens e CloudBuilder

**Sky > Volumetric Clouds** guarda as configurações das nuvens. O **Cloud Pack** escolhe um conjunto de nuvens: **CoreFX** é o que vem junto, e os packs que você instalar aparecem ali. O **Cloud Variation** deixa cada clima com as próprias nuvens (**By weather**) ou força um setup em todos os climas.

O **CloudBuilder** é o nosso app para fazer nuvens, e vem com o CoreFX. Abra o `CloudBuilder.exe` na pasta `CoreFX\CloudBuilder` ao lado do jogo, ou em `plugins\CoreFX\CloudBuilder` no FiveM. Ele precisa do Windows 10 ou 11 e de uma placa de vídeo DirectX 12.
- Um **design** é um tipo de nuvem. Ele é pré-calculado (bake) para o jogo, então mudar um exige um novo bake.
- Um **setup** é um visual feito a partir de um design: quanto do céu ele cobre, em que altura fica, a forma e a luz.
- Cada clima tem um **mix** de setups e escolhe um ao acaso quando começa.
- Tudo isso junto é um **pack**. Aperte **Install pack in game** e depois escolha-o em Cloud Pack. Com o jogo aberto, os setups alterados aparecem na hora.

## Volumetric Smoke

O Volumetric Smoke transforma os sprites chapados de fumaça do jogo perto da câmera num volume real: ela ondula, sobe, se move com o vento, contorna o carro e é iluminada através do seu próprio volume. Fica na aba World e vem **desligado por padrão**. Só consome tempo de GPU enquanto há fumaça.
- **Smoke Source**: **Burnouts Only** pega a fumaça dos pneus em burnouts, arrancadas com patinagem e derrapagens. **All Smoke** também pega escapamento, sinalizadores, granadas de fumaça, explosões, incêndios, poeira e respingos.
- Cartões **Volumetric Smoke** e **Volumetric Smoke Light**: quanto tempo ela dura, como se move e como recebe a luz.

## HDR

O CoreFX pode mudar o jogo para uma swapchain HDR10 (PQ / BT.2020) tanto no Legacy quanto no Enhanced. A aba HDR é onde você liga e ajusta.
1. Ligue o "Use HDR" do Windows na tela em que o jogo roda e depois coloque **HDR Mode**, no topo da aba HDR, em **On**. Por padrão está em **Off**.
2. **Reinicie o jogo.** A swapchain precisa ser preparada antes de o jogo criar o dispositivo dele, então a mudança só vale na próxima vez que você abrir o jogo. O menu diz se o HDR está ativo agora.
3. **Só no Enhanced:** o HDR do jogo precisa estar desligado e o DLSS ligado. O DLSS Frame Generation não pode ser usado ao mesmo tempo; veja **Requisitos > HDR**.

Embaixo do HDR Mode ficam dois painéis, que passam a valer quando o HDR está ativo:
- **HDR Tone Mapping**: escolha do tone mapper, brilho de pico, brilho do jogo e da interface (nits), correção de gama, corte de branco, compressão e resposta dos cones.
- **HDR Color Grading**: intensidade do grading da cena, exposição, realces, sombras, contraste, saturação e granulação de filme.

Enquanto o HDR está inativo, essas configurações não têm efeito e o CoreFX roda como o addon SDR padrão. A swapchain HDR e os tone mappers vêm do [RenoDX, do ShortFuse](https://github.com/clshortfuse/renodx).

## Avisos na tela

Os avisos aparecem no jogo em inglês; aqui estão como são, com a explicação.
- **"CoreFX: shaders not running"**: o CoreFX está carregado, mas o jogo não está desenhando com os shaders dele, então a maioria dos efeitos está desligada. No menu principal ou numa tela de carregamento isso é normal. Se continuar enquanto você joga no Legacy, confira se o Shader Quality está em High ou Very High e o Stereo 3D desligado, e reinicie o jogo. Se isso estiver certo, ou se você estiver no Enhanced, o mais provável é que uma atualização do jogo tenha mudado os shaders dele: atualize o CoreFX para a versão feita para o seu jogo.
- **"CoreFX: settings not loaded - no UI settings"**: o addon não conseguiu ler as configurações que leva dentro, então todos os shaders estão nos padrões internos e o menu está vazio. O arquivo do addon está danificado: reinstale o CoreFX.
- **"CoreFX: FXRT could not start"** (só Legacy): o Ray Tracing está em FXRT, mas ele não conseguiu rodar neste PC, então a iluminação do próprio jogo está sendo usada. O aviso diz o motivo. O FXRT precisa de ray tracing por hardware e de um driver atualizado. Coloque o Ray Tracing em Vanilla para tirar o aviso.
- **"CoreFX: DLSS Frame Generation conflicts with HDR"** (só Enhanced): o CoreFX HDR e o DLSS Frame Generation estão ligados juntos, então a imagem para de atualizar. Instale o [DLSS fix addon](https://github.com/clshortfuse/renodx/releases/download/snapshot/renodx-dlssfix.addon64) do RenoDX ao lado do executável do jogo, ou desligue um dos dois: o Frame Generation nas configurações gráficas do jogo, ou o HDR Mode no CoreFX Addon (e reinicie).
- **"CoreFX: ray tracing is partly running on the game's own shaders"** (só Enhanced): o FXPT está ligado, mas o CoreFX não tem versão de alguns shaders que o jogo está usando, numa placa de vídeo ou configuração de ray tracing do jogo que ele ainda não suporta. Essas partes rodam como as do jogo. Coloque o Ray Tracing em Vanilla para tirar o aviso.

O CoreFX tem mais alguns avisos: outro ReShade, arquivos de clima que não são do CoreFX, uma câmera que ele não consegue ler, o MSAA do jogo junto com o anti-aliasing dele, o Reflection MSAA do jogo com os Reflections do FXRT, e o addon Singleplayer no FiveM. A **Solução de problemas** passa por cada um deles.

O **Hide on-screen warnings** na aba **Options** silencia os avisos de vez, mas vale a pena corrigir a causa antes. Ele não muda nada em como o CoreFX renderiza. O aviso de configurações não pode ser escondido, porque esse botão fica nas configurações que não carregaram.
