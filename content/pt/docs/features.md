---
title: Recursos
layout: cards
---

O que o CoreFX faz em cada jogo. Quase tudo é ligado e ajustado no menu **CoreFX Addon** (Page Up no jogo); cada cartão diz onde. O menu é em inglês, então os nomes de abas e configurações ficam como você vai vê-los no jogo. A seção **Configurações dos shaders** percorre o menu em detalhe, e **Requisitos** lista o que cada recurso precisa do seu PC.

## Clima e céu

### Clima e timecycles {legacy, enhanced}

O CoreFX substitui os arquivos de clima do jogo, então cada clima e cada hora têm a sua própria luz, cor e neblina. Eles são feitos junto com os shaders do CoreFX, e os dois foram pensados para funcionar em par.

### Céu fisicamente baseado {legacy, enhanced}

O céu é calculado a partir de como a luz do sol se espalha pelo ar, com um brilho suave em volta do sol e noites limpas e escuras.

### Nuvens volumétricas {legacy, enhanced}

Nuvens 3D de verdade, calculadas por raymarching como volumes em vez de pintadas num céu plano. A luz do sol atravessa cada nuvem, então as bordas brilham e os lados na sombra se apagam. Elas projetam sombras no chão, deixam passar raios de luz pelas brechas, se iluminam com os relâmpagos e aparecem nos reflexos. Cada clima tem os seus próprios designs, e o **Performance Mode** deixa elas mais leves.

@where Sky > Volumetric Clouds

### CloudBuilder {legacy, enhanced}

Nosso próprio app para desenhar nuvens, incluído no CoreFX. Crie designs e setups de nuvens, escolha qual clima usa o quê, veja a prévia em qualquer hora do dia e instale um pack no jogo com um clique. Com o jogo aberto, os setups alterados aparecem na hora.

@where CoreFX\CloudBuilder\CloudBuilder.exe, depois Sky > Volumetric Clouds > Cloud Pack

## Ray tracing

### Path tracing FXPT {enhanced}

O path tracing próprio do CoreFX. A iluminação global substitui a luz ambiente pré-calculada do jogo por luz traçada que continua rebatendo, então os prédios recebem o brilho das ruas em volta. Os postes perto da câmera projetam as próprias sombras suaves com ray tracing, e letreiros de neon, janelas acesas e faróis de carros iluminam as paredes e as ruas ao redor. Os reflexos usam path tracing com dois rebatimentos. O denoising é feito pelo NRD em qualquer placa, pelo DLSS Ray Reconstruction em placas RTX ou pelo FSR Ray Regeneration em placas Radeon RX 9000. O **Performance Mode** deixa tudo mais leve. O FXPT é para uma RTX 5070 Ti ou RX 9070 XT, ou melhor, com todas as opções de ray tracing do jogo no máximo.

Ele segue a mesma receita do path tracing RT: Overdrive de Cyberpunk 2077 (ReSTIR, um cache de radiância, reflexos com path tracing, sobre a pesquisa e a tecnologia da NVIDIA), como a nossa própria implementação dentro do renderizador do GTA V. Sem afiliação com a CD Projekt Red ou a NVIDIA.

@where Ray Tracing > Ray Tracing: FXPT

### Denoisers para o ray tracing do próprio jogo {enhanced}

Você não precisa do FXPT para ter um ray tracing mais limpo. Com o Ray Tracing em Vanilla os raios continuam sendo os do jogo, mas o NRD, o DLSS Ray Reconstruction ou o FSR Ray Regeneration podem substituir os denoisers dele, então os reflexos mantêm a forma em vez de virar borrão.

@where Ray Tracing > Denoiser

### Ray tracing FXRT {legacy}

Ray tracing por hardware de verdade para um jogo que nunca teve isso, lançado contra a geometria real da cena em vez do que está na tela. Ele usa DXR (DirectX Raytracing), a mesma API dos jogos de PC com ray tracing, num dispositivo Direct3D 12 que o CoreFX roda ao lado do renderizador DirectX 11 do jogo. As sombras do sol, a oclusão de ambiente, a iluminação global, as sombras dos postes e os reflexos em superfícies brilhantes são traçados separadamente, e cada um tem o seu próprio botão. O NRD faz o denoising, e o **Performance Mode** deixa tudo mais leve com uma pequena perda de detalhe. O FXRT precisa de uma placa com ray tracing por hardware: NVIDIA RTX, ou Radeon RX 6000 e mais novas.

@where Ray Tracing > Ray Tracing: FXRT

## Anti-aliasing, upscaling e taxa de quadros

### TAA, DLSS, FSR e XeSS {legacy}

Anti-aliasing moderno para o Legacy: o nosso próprio TAA em qualquer placa, NVIDIA DLSS, AMD FSR 3.1 e Intel XeSS. Em resolução total, DLSS, FSR e XeSS suavizam a imagem (DLAA, FSR Native AA, XeSS Native AA); com o Frame Scaling do jogo abaixo de 1.000, eles fazem upscaling. A vegetação e outros detalhes finos param de se quebrar em pixels serrilhados. No Enhanced, o anti-aliasing e o upscaling continuam nas configurações do próprio jogo.

@where Upscaling > Anti-Aliasing

### Geração de quadros e baixa latência {legacy}

Um quadro gerado entre cada dois que o jogo renderiza: AMD FSR, Intel XeSS com XeLL, ou NVIDIA DLSS na série RTX 40 e mais novas (até quatro quadros exibidos por quadro renderizado na RTX 50). O **Low Latency** liga o NVIDIA Reflex ou o AMD Anti-Lag 2, e o **Frame Rate Cap** segura o jogo na taxa de quadros que você escolher: um pouco abaixo do que a sua placa alcança, ele reduz o input lag. Os dois ficam no cartão Latency e funcionam com ou sem geração de quadros. No Enhanced, a geração de quadros é uma configuração do próprio jogo.

@where Upscaling > Frame Generation

## Efeitos

### Fumaça volumétrica {legacy, enhanced}

Uma simulação em tempo real substitui os sprites chapados de fumaça do jogo perto da câmera. A fumaça ondula, sobe, se move com o vento, contorna o carro e é iluminada através do seu próprio volume, e os burnouts deixam fumaça que se acumula em volta do carro. O **All Smoke** também assume o escapamento, os sinalizadores, as granadas de fumaça, as explosões, os incêndios, a poeira e os respingos. Só consome tempo de GPU enquanto há fumaça, e vem desligado por padrão.

@where World > Volumetric Smoke

### Reflexos em espaço de tela {legacy, enhanced}

A água, as poças, os veículos e qualquer outra superfície reflexiva refletem o que realmente está na tela, não só o mapa de reflexos borrado do jogo: nítidos em superfícies brilhantes, mais suaves nas ásperas. No Enhanced eles funcionam enquanto os reflexos com ray tracing do jogo estão desligados. O Legacy adiciona o **Wet Surfaces**: ruas mais escuras e brilhantes na chuva.

@where Reflections

### Motion blur {legacy, enhanced}

Um blur dedicado às rodas acompanha a rotação de cada uma, então em velocidade ela parece um disco girando em vez de uma roda congelada. No Legacy, carros e pessoas ficam borrados com o próprio movimento, não só com o da câmera. No Enhanced o blur roda em resolução total.

@where Camera > Motion Blur, Vehicles & Peds > Wheel Motion Blur

### Sombras de contato {legacy, enhanced}

O **Detail Shadows** adiciona as pequenas sombras que o mapa de sombras do jogo deixa passar, embaixo dos carros e onde os objetos encostam em paredes e pisos. O **Sun Contact Shadows** faz o mesmo para objetos pequenos e detalhes de superfície sob luz direta do sol.

@where Lighting > Contact Shadows

### Lente e câmera {legacy, enhanced}

Gotas de chuva na lente, como gotinhas realistas ou grandes discos desfocados; reflexos fantasmas de lente e um halo em volta das luzes fortes no bloom; coronas procedurais em volta dos postes.

@where Camera > Screen Raindrops, Camera > Lens Flares, Lighting > Corona

### Detalhe das ruas {legacy, enhanced}

As ruas ganham detalhe fino extra, relevo parallax, variação de brilho e uma cor mais limpa. O opcional **Classic Roads** do instalador coloca texturas de asfalto mais limpas.

@where World > Texture Detail

## Veículos e luzes da cidade

### Pintura dos veículos {legacy, enhanced}

O **Vehicle Paint RGB Fixes** faz a pintura sair na cor que você escolheu, em vez da versão bem mais clara do jogo. A pintura também ganha brilho de flocos metálicos e uma casca de laranja sutil no verniz, e a chuva forma gotas nos carros, nas pessoas e nas armas.

@where Vehicles & Peds

### Luzes dos veículos {legacy, enhanced}

Um brilho geral para cada parte luminosa de um carro, mais um controle próprio para faróis, lanternas, setas, luzes de freio, luzes de ré, farol alto, letreiros e sirenes.

@where Vehicles & Peds > Vehicle Lights

### Postes de rua {legacy, enhanced}

Mude a cor dos postes laranja de sódio e dos fachos de luz e da neblina que eles iluminam, com três faixas de cor para ajustar a mistura pela cidade. O **Streetlight Specular** deixa o rastro de cada poste no asfalto, mais nítido quando está molhado (no Enhanced ele precisa do FXPT).

@where Lighting > Streetlights

## Tela e menu

### HDR {legacy, enhanced}

O CoreFX pode mudar a saída do jogo para HDR10 (PQ / BT.2020), com o seu próprio tone mapping e color grading. Vem desligado por padrão e precisa reiniciar o jogo depois de ligar.

@where HDR > HDR Mode

### O menu CoreFX Addon {legacy, enhanced}

Todas as configurações ficam numa janela dentro do overlay do ReShade, com abas, uma caixa de busca e as cores do seu tema do ReShade. Cada configuração mostra o custo de desempenho (Free, Low, Medium, High, Extreme, ou Saves para as que deixam o jogo mais rápido), e **Options > Video Memory** mostra quanta memória de vídeo o jogo está usando agora.

@where Page Up no jogo
