---
title: Legacy Singleplayer
layout: steps
---

## Requisitos

1. Baixe e instale o [**ScriptHookV e Asi Loader**](https://www.dev-c.com/gtav/scripthookv/) compatível com o GTA V Legacy (use o `dinput8.dll`). Para carregar a pasta mods, instale o [**RageOpenV.asi**](https://www.gta5-mods.com/scripts/rageopenv) (recomendado) ou, como alternativa antiga, o **OpenIV.asi** pelo [app OpenIV](https://openiv.com/) (OpenIV > ASI Manager).
2. Adicione `-noBattlEye` aos parâmetros do launcher do jogo.
3. **Importante:** primeiro remova qualquer arquivo antigo de ENBSeries ou ReShade da pasta raiz do GTA V. Eles podem se chamar `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi` ou `ReShade.asi`. O CoreFX instala a sua própria versão do ReShade, e duas cópias vão entrar em conflito.

## Instalando o CoreFX {open}

1. Extraia o pacote baixado.
2. Abra a pasta `CoreFX` e rode o `Install.bat`. O **CoreFX Package Installer** abre com o CoreFX já carregado.
3. Clique em **Install**. Abre uma janela de seleção onde você escolhe o que instalar. O **mod base** e os **shaders do CoreFX** (ReShade mais o **CoreFX Addon**) sempre vão junto.
4. Marque os complementos opcionais que quiser:
   - **Classic Roads**: asfalto clássico e mais limpo.
   - **Sun Lens Flare**: escolha **Star**, **Wide** ou nenhum, com prévias de antes e depois.
   - **Simple Camera** e **Rockstar Editor+**: esses **não são instalados** pelo pacote. Eles são atualizados com muito mais frequência que o próprio CoreFX, então marcá-los só abre a página oficial de download deles quando a instalação termina. Os dois precisam do ScriptHookV.
5. Se for pedido, selecione a pasta do GTA 5 Legacy. O mod base e os seus opcionais são instalados na pasta `mods`; o ReShade, o `CoreFX.addon64` e a pasta `CoreFX` vão ao lado do executável do jogo.

> [!WARNING] É muito importante estar com o DirectX 11 ligado e PostFX e Shader Quality em Ultra nas configurações do jogo, para evitar bugs visuais e ativar os novos recursos dos shaders. Isso também corrige as noites escuras demais em alguns climas, por causa de como o CoreFX interage com os shaders.

6. Abra o GTA V e coloque o brilho do jogo em torno de 40-50 %.
7. No jogo, aperte **Page Up** para abrir o menu do ReShade e abra a janela **CoreFX Addon**: é lá que ficam todas as configurações do CoreFX. Aperte **Page Down** para ligar ou desligar os efeitos do ReShade. A seção **Configurações dos shaders** explica o que tem no menu.
8. Se nada acontecer ao apertar **Page Up**, renomeie o `d3d12.dll` na pasta do jogo para `dxgi.dll` e abra o jogo de novo.

## Atualizando de um CoreFX anterior

1. Para manter as configurações do menu, antes copie o `CoreFX\Presets\CoreFX.ini` da pasta do GTA V Legacy para um lugar seguro.
2. Remova a versão antiga: rode o `Uninstall.bat` e escolha **Revert to Backup** para o CoreFX, como em **Desinstalando o CoreFX** abaixo.
3. Instale o pacote novo como em **Instalando o CoreFX**.
4. Coloque o `CoreFX.ini` de volta em `CoreFX\Presets`. As configurações que a versão nova adicionar começam nos valores padrão.
5. Depois, confira de novo as configurações gráficas do jogo: uma atualização do jogo pode resetá-las.

## Confira se está funcionando

1. Quando o jogo abre, o ReShade mostra um pequeno banner no topo da tela.
2. **Page Up** abre o overlay do ReShade com a janela **CoreFX Addon** dentro.
3. Quando você estiver no mundo do jogo, nenhum aviso laranja *CoreFX:* fica na tela. Se algum ficar, a seção **Solução de problemas** explica.
4. Upscaling > Anti-Aliasing: a linha **Running now** diz o que está desenhando o quadro. Com o FXRT ligado, a aba Ray Tracing não mostra nenhum aviso do FXRT.
5. Com o HDR ligado, a aba HDR diz **HDR is ACTIVE**.

## Desinstalando o CoreFX

1. Rode o `Uninstall.bat` na pasta `CoreFX`. O instalador abre direto em **Manage Mods**: selecione **CoreFX** e escolha **Revert to Backup** (ou **Reset to Vanilla**). Isso remove o mod base, os shaders e os opcionais que você instalou.
