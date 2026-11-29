---
title: Enhanced Singleplayer
layout: steps
---

## Requisitos

1. Baixe e instale o [**ScriptHookV e Asi Loader**](https://www.dev-c.com/gtav/scripthookv/) compatível com o GTA V Enhanced (use o `xinput1_4.dll`). Para carregar a pasta mods, instale o [**RageOpenV.asi**](https://www.gta5-mods.com/scripts/rageopenv) (recomendado) ou, como alternativa antiga, o [**OpenRPF.asi**](https://www.gta5-mods.com/tools/openrpf-openiv-asi-for-gta-v-enhanced).
2. Adicione **-noBattlEye** aos parâmetros do launcher do jogo.

## Instalando o CoreFX {open}

1. Extraia o pacote baixado.
2. **Importante:** antes de instalar, remova qualquer arquivo antigo de ENBSeries ou ReShade da pasta do GTA V Enhanced para evitar problemas de compatibilidade. Eles podem se chamar `d3d11.dll`, `d3d12.dll`, `dxgi.dll`, `dxgi.asi` ou `ReShade.asi`.
3. Abra a pasta `CoreFX` e rode o `Install.bat`. O **CoreFX Package Installer** abre com o CoreFX já carregado.
4. Clique em **Install**. Abre uma janela de seleção onde você escolhe o que instalar. O **mod base** e os **shaders do CoreFX** (ReShade mais o **CoreFX Addon**) sempre vão junto.
5. Marque os complementos opcionais que quiser:
   - **Classic Roads**: asfalto clássico e mais limpo.
   - **Sun Lens Flare**: escolha **Star**, **Wide** ou nenhum, com prévias de antes e depois.
   - **Simple Camera** e **Rockstar Editor+**: esses **não são instalados** pelo pacote. Eles são atualizados com muito mais frequência que o próprio CoreFX, então marcá-los só abre a página oficial de download deles quando a instalação termina. Os dois precisam do ScriptHookV.
6. Se for pedido, selecione a pasta do GTA 5 Enhanced. O mod base e os seus opcionais são instalados na pasta `mods`; o ReShade, o `CoreFX.addon64` e a pasta `CoreFX` vão ao lado do executável do jogo.

> [!WARNING] **Muito importante:** você **PRECISA** colocar **Shader Quality** e **Post FX** em **Ultra** nas configurações gráficas do jogo. Isso é necessário para carregar os shaders personalizados do CoreFX.

7. Coloque o brilho do jogo em torno de 40-50 %.
8. No jogo, aperte **Page Up** para abrir o menu do ReShade e abra a janela **CoreFX Addon**. Ela tem uma interface completa para ligar e ajustar cada efeito, como ray tracing, nuvens, veículos e oclusão de ambiente; a seção **Configurações dos shaders** tem a lista completa.
9. Aperte **Page Down** para ligar ou desligar os shaders do ReShade.
10. **Opcional, HDR:** na aba **HDR** do menu, coloque **HDR Mode** em **On** (por padrão está em **Off**), confira se o "Use HDR" do Windows está ligado e reinicie o jogo. O Enhanced também precisa do HDR do jogo **desligado** e do **DLSS ligado**, e não funciona junto com o **DLSS Frame Generation**. Os detalhes estão em **Requisitos > HDR**.

## Atualizando de um CoreFX anterior

1. Para manter as configurações do menu, antes copie o `CoreFX\Presets\CoreFX.ini` da pasta do GTA V Enhanced para um lugar seguro.
2. Remova a versão antiga: rode o `Uninstall.bat` e escolha **Revert to Backup** para o CoreFX, como em **Desinstalando o CoreFX** abaixo.
3. Instale o pacote novo como em **Instalando o CoreFX**.
4. Coloque o `CoreFX.ini` de volta em `CoreFX\Presets`. As configurações que a versão nova adicionar começam nos valores padrão.
5. Depois, confira de novo as configurações gráficas do jogo: uma atualização do jogo pode resetá-las.

## Confira se está funcionando

1. Quando o jogo abre, o ReShade mostra um pequeno banner no topo da tela.
2. **Page Up** abre o overlay do ReShade com a janela **CoreFX Addon** dentro.
3. Quando você estiver no mundo do jogo, nenhum aviso laranja *CoreFX:* fica na tela. Se algum ficar, a seção **Solução de problemas** explica.
4. Com o HDR ligado, a aba HDR diz **HDR is ACTIVE**.

## Desinstalando o CoreFX

1. Rode o `Uninstall.bat` na pasta `CoreFX`. O instalador abre direto em **Manage Mods**: selecione **CoreFX** e escolha **Revert to Backup** (ou **Reset to Vanilla**). Isso remove o mod base, os shaders e os opcionais que você instalou.
