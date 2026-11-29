---
title: Perguntas frequentes
layout: faq
---

As que mais aparecem no nosso Discord. Algo quebrado? Tente primeiro a [Solução de problemas](/docs/troubleshooting).

## Não gosto do borrão ao mexer a câmera (motion blur). Como desligo?

Nas versões Legacy, abra o menu do ReShade com Page Up, vá para a janela CoreFX Addon e desligue Camera > Motion Blur (ao lado também tem um controle Blur Intensity). Nas versões Enhanced, baixe o Motion Blur Strength nas configurações gráficas do GTA 5, ou coloque Camera > Motion Blur Strength em 0 na janela CoreFX Addon.

## Posso usar outros mods com o CoreFX?

Dá, mas nem todos os mods são compatíveis. Mods que mudam muito o visual do jogo (como outros mods gráficos ou de clima) podem entrar em conflito com o CoreFX. Mods que substituem texturas costumam ser mais seguros de combinar.

## O CoreFX é compatível com o Singleplayer e com plataformas multiplayer como o FiveM?

Sim. Mas os passos de instalação são diferentes em cada plataforma: veja a seção Instalação para as instruções detalhadas.

## Onde encontro atualizações e suporte?

No nosso Discord: o link fica no topo de todas as páginas. As atualizações saem lá primeiro, e também no Dev Blog deste site.

## No Rockstar Editor, os meus clipes gravados ficam com a tela borrada ao mexer. Por quê?

É o motion blur do jogo. Nas versões Legacy, desligue no menu CoreFX Addon, em Camera > Motion Blur. Nas versões Enhanced, desligue o motion blur nas configurações gráficas do GTA 5. Importante: você precisa gravar clipes novos depois de desligar; os clipes gravados antes vão continuar borrados. Se você passa muito tempo no editor, o Rockstar Editor+ (com link como opcional no instalador) adiciona uma câmera por splines, tremor de câmera e remove vários dos limites do editor.

## O CoreFX roda em servidores de FiveM com Pure Mode ligado?

O Pure Mode restringe modificações personalizadas no cliente. Por enquanto, o CoreFX não tem permissão para rodar com o Pure Mode obrigatório.

## Como abro o menu de shaders do CoreFX?

Aperte Page Up no jogo para abrir o overlay do ReShade e procure dentro dele a janela CoreFX Addon: é lá que ficam todas as configurações do CoreFX. Page Down liga e desliga os efeitos do ReShade. É igual em todas as versões.

## O CoreFX suporta HDR?

Sim, no Legacy e no Enhanced. Ligue o "Use HDR" do Windows para a sua tela, abra o menu CoreFX Addon, vá para a aba HDR e coloque o HDR Mode em On (por padrão está em Off). Vale a partir da próxima vez que você abrir o jogo, porque a swapchain precisa ser trocada antes de o jogo criar o dispositivo dele. Com o HDR ativo, as configurações de tone mapping e color grading da mesma aba passam a valer. No Enhanced, o HDR do jogo precisa estar desligado, o DLSS ligado, e o DLSS Frame Generation não pode ser usado ao mesmo tempo.

## Vejo uma mensagem laranja "CoreFX: shaders not running" na tela. O que significa?

O CoreFX está carregado, mas o jogo não está desenhando com os shaders dele. No menu principal ou numa tela de carregamento isso é normal. Se continuar enquanto você joga no Legacy, confira se o Shader Quality está em High ou Very High e o Stereo 3D desligado, e reinicie o jogo. Se isso estiver certo, ou se você estiver no Enhanced, o mais provável é que uma atualização do jogo tenha mudado os shaders dele, então atualize o CoreFX para a versão feita para o seu jogo. Se quiser que suma de vez, o menu CoreFX Addon tem um botão "Hide on-screen warnings" em Options.

## O que são FXPT e FXRT?

O FXPT é o path tracing próprio do CoreFX para o GTA V Enhanced: reflexos com path tracing, iluminação global, e postes e superfícies luminosas que iluminam a cena. O FXRT é o ray tracing por hardware do CoreFX para o GTA V Legacy, DXR num dispositivo Direct3D 12 rodando ao lado do renderizador DirectX 11 do jogo: sombras do sol, oclusão de ambiente, iluminação global, sombras dos postes e reflexos com ray tracing, cada um com o seu próprio botão. Os dois são escolhidos na aba Ray Tracing da janela CoreFX Addon, e os dois vêm desligados por padrão. Veja Configurações dos shaders para saber o que cada um precisa.

O FXPT segue a mesma receita do path tracing RT: Overdrive de Cyberpunk 2077, construído sobre a pesquisa e a tecnologia da NVIDIA, como a nossa própria implementação dentro do renderizador do GTA V. Ele não tem afiliação com a CD Projekt Red ou a NVIDIA.

## Como uso DLSS, FSR ou XeSS no Legacy?

Abra a aba Upscaling da janela CoreFX Addon e coloque o Anti-Aliasing em DLSS, FSR ou XeSS. Com o Frame Scaling do jogo em 1.000 eles fazem anti-aliasing no tamanho total; abaixo disso, fazem upscaling. Desligue o TXAA e o FXAA do jogo, e desligue o MSAA para fazer upscaling. A linha Running now desse cartão mostra o que realmente está desenhando o quadro.

## O Legacy tem geração de quadros?

Sim: AMD FSR, Intel XeSS ou NVIDIA DLSS (série RTX 40 e mais novas), em Upscaling > Frame Generation na janela CoreFX Addon. Coloque o Screen Type do jogo em Windowed Borderless. O Low Latency (NVIDIA Reflex ou AMD Anti-Lag 2) e o Frame Rate Cap ficam no cartão Latency da mesma aba, com ou sem geração de quadros. No Enhanced, a geração de quadros fica nas configurações gráficas do próprio jogo.

## Algo está errado. Por onde começo?

A seção Solução de problemas desta documentação é organizada pelo que você vê, e explica cada aviso na tela do CoreFX. Se isso não resolver, pergunte no nosso Discord com o seu ReShade.log.

## Posso mudar as nuvens?

Sim. O CloudBuilder vem com o CoreFX, na pasta CoreFX\CloudBuilder. Faça as suas próprias nuvens lá, instale no jogo com um clique e escolha em Sky > Volumetric Clouds > Cloud Pack na janela CoreFX Addon.
